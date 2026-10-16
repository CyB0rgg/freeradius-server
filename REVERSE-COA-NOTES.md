# Reverse CoA fixes for FreeRADIUS 3.2.x

I work on an OpenRoaming identity provider and needed reverse CoA working
from FreeRADIUS as the server: a NAS or a proxy opens the RadSec connection
to the server, and the server sends Disconnect-Request and CoA-Request back
down it. The code for that is in v3.2.x behind WITH_COA_TUNNEL. Built with
the flag and put behind a radsecproxy build that routes reverse CoA by
Operator-Name, with a hostapd build that accepts CoA on its own RadSec
connection (both unreleased, my own trees), the chain worked everywhere
except in the FreeRADIUS server itself. This branch is the result of
finding out why.

Base: v3.2.x at 8e5fe52a5e, 17 October (rebased to the tip on the day of
the push; the hash is in the first commit's parent). Do a clean build after the dictionary
change: an incremental build leaves objects compiled against the old
attribute numbers.

## What was wrong

1. The two internal attributes the tunnel routes on, Originating-Realm-Key
   and Proxy-To-Originating-Realm, share their numbers (1194 and 1195) with
   TOTP-Secret and TOTP-Key. TOTP-Key is octets. Lookups by number return the
   later definition, so the routing attribute set from policy is created as
   octets and never matches the key. Every reverse request is NAKed locally
   with Error-Cause 502. Present since the attributes were added in 2021.

2. On the inbound connection only CoA-ACK and CoA-NAK are accepted as
   replies. A Disconnect-ACK coming back is logged as "Invalid packet code
   41" and dropped, and the request times out. This one is upstream since
   17 October (8e5fe52a5e, "accept Disconnect-ACK / NAK, too"), so the
   branch no longer carries it; the Disconnect test below still covers it.

3. The per-listener count of IDs in use is decremented whenever a request
   leaves the proxy hash, but only incremented when a new outbound socket is
   opened. The reverse path never opens one, so the first reply trips the
   assert in developer builds. On release 3.2.8 the increment also has no
   NULL check, and the proxy segfaults on the first request proxied over a
   new TLS connection to a home server with recv_coa.

4. The coa { } subsection of a listener is parsed against the listener
   section instead of itself, so irt/mrt/mrc/mrd inside it are ignored.

5. Keys are never removed from the global key tree, and connections which are
   still open at exit still have entries in it. Shutdown asserts that the
   tree is empty (developer builds), and without the assert the free path
   locks a destroyed mutex and frees hash nodes twice.

6. The home server created for an inbound +coa connection has a response
   window of zero, so the server gives up on a reverse request at the first
   timer, about 0.4 s in my runs, instead of waiting for the NAS.

7. src/tests/radsec, the test suite for exactly this feature, cannot run
   from a clean checkout: two commands read and write the same file in one
   step, which empties the expectations and the server configs; two server
   configs are shipped as templates that nothing renders; the third is a
   tracked file that the cleanup deletes. Every test reported ok with no
   server running.

8. There was no Disconnect test. There is one now, and it sends a real
   Disconnect-Request down the tunnel and gets the ACK back on it. It fails
   without fix 2.

A request without Operator-Name is handled in policy in the example site
(Missing-Attribute, 402), not in C: the draft and RFC 8559 say 502 for a
request the server cannot route, and I left that alone.

The second half of the branch takes the feature from "works" to what the
draft and the OpenRoaming connection management text ask for.

9. After one unanswered request the home server made for an inbound
   connection was marked zombie, then dead on a microsecond race, and never
   revived, because it was zeroed apart from the fields in fix 6. Routing
   never looked at that state, but the log and the home_server triggers did.
   The zombie accounting is left out for those connections.

10. Protocol-Error from the NAS was dropped on the inbound connection and
    the request waited out mrd. It is accepted as a reply now.

11. A connection could hold one key, attached once, and a second one hit an
    assert. The draft requires many realms per connection. A connection now
    carries a list of keys, bounded by max_keys in the coa section; the
    same key is not added twice; a leading '-' on a key removes it, from
    policy or from a Status-Server, as the existing Status-Server code
    intended but never did, because it stored the sign in the key. The
    delete path also locked the key twice; that was unreachable before.

12. The draft wants a per-client flag on the server. clients.conf has
    reverse_coa = yes|no now, default yes.

13. When the first routing key did not match, the fallback walked every
    control attribute and returned "not proxied" even on a match. The
    routing keys are now tried in the order policy set them, so a policy
    can name the session first and the realm after it.

14. A known realm whose connections were all full got 502, which RFC 8559
    reserves for a realm the server cannot route. It gets 505 now.

15. A CoA the server originates over UDP had no Message-Authenticator and
    a NAS hardened against Blast RADIUS dropped it. It is signed now, and
    the test suite no longer turns that check off.

16. A CoA originated over TCP or TLS was sent again at every retransmit
    timer. Over a stream it is sent once; the timers still fail it at mrc
    or mrd.

17. A dynamic home server, for example one added from a NAPTR lookup,
    could not have a recv_coa section, and a home server which takes CoA
    could not be found by Home-Server-Name, which is the only way to reach
    a dynamic one. Both are allowed now, so reverse CoA from a dynamically
    discovered peer has somewhere to go.

18. After a failed TCP connection the next attempt waited a fixed
    connect_fail_interval, 300 seconds by default. It now backs off from
    one second, doubling with jitter, up to that interval, as
    radiusdtls-bis asks.

19. A radsec test which had passed once reported ok forever, because the
    verdict was read from a result directory that was never emptied. The
    suite's clean target hid this in full runs; a single test after a
    passing run would not fail.

## What the tests show

Developer build with CFLAGS += -DWITH_COA_TUNNEL in Make.inc, then

    make -C src/tests/radsec tests.radsec

At the base commit, with only the harness fix applied so the suite runs at
all: 0 of 8 pass. The proxy aborts on the counter in test 1, the home server
aborts in test 2, test 5 gets 502 from the dictionary collision and tests 6
and 8 fail on it as well.

With this branch: 8 of 8, in a full run and with fresh servers per test.
Fixes 1 to 5 also give 8 of 8 on release 3.2.10, and on 3.2.8 with the
upstream March 2026 reverse CoA fix backported and two patches rebased for
context.

Live, behind radsecproxy with hostapd as the NAS: a Disconnect originated at
the server arrives at the NAS and the Disconnect-ACK is matched at the server
5 ms later. With a NAS that stays silent, the server now waits the full mrd
(20 s in my configuration) before it answers with a NAK, where it gave up
after 0.4 s before fix 6; the connection stays up through it, and the next
Disconnect down the same connection is answered as usual.

For the second half, on the same bench: three keys on one connection all
route, a Status-Server with "-key" removes one and "+key" adds one, a
policy delete does the same, a cap of two refuses the third; a request for a
session follows its session key and falls back to the realm when that key
is gone; 300 Disconnects at a silent NAS put 256 on the wire and answer the
rest with 505 at once; Protocol-Error from the NAS is matched in a
millisecond where it timed out before; a killed TLS home server is retried
after 1, 3, 8, 17 and 35 seconds where it was retried once and then not for
five minutes; and the suite's own TLS home server, moved into the dynamic
directory with its recv_coa section, carries the tunnel CoA test which
refused to start before. Every commit was built on its own, and the suite
passes at the tip. The debug lines for every item above, before and after, are in
doc/reverse-coa-evidence.md in this branch.

## Configuration

raddb/sites-available/reverse-coa is a complete server-side example, and
doc/configuration/reverse_coa.md describes the options.

Two things to get right:

- The connection has to stay open or the route is lost until the next reply
  on a new connection. With lifetime = 0 the server turns idle_timeout = 0
  into 30 seconds, and the client's own idle_timeout (default 30) is applied
  as the minimum. Set a lifetime and idle_timeout = 0 on both the listener
  limit and the client limit.

- Set Proxy-To-Originating-Realm for every request you want routed. A policy
  that returns "ok" without setting it makes the server answer with an ACK
  for a request it never sent anywhere.

## Left alone

- Operator-Name namespaces other than 1 are not routed by rlm_realm's
  forward CoA path; the keys set by policy can be any string.
- The key table is per process. Several server instances need the session
  store to say which one holds the connection; the configuration document
  describes that.
- A dynamic home server made from DNS is not re-resolved when the TTL
  expires; policy has to run the lookup again, and a changed address
  replaces the old one.
- The Event-Timestamp window is checked in the example policy, not in C.
- A home server that originates a UDP CoA and gets no answer trips
  rad_assert(!request->in_proxy_hash) in developer builds (util.c). That one
  is a bug I have not looked at.

The second half changes behaviour in places (the back-off, no resend over a
stream, 505), which is why it is a separate run of commits after the fixes.
