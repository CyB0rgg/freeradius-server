# FreeRADIUS 3.2.x reverse CoA (WITH_COA_TUNNEL): evidence exports, 15-16 Oct 2026, tranche two included

Curated before/after debug lines per finding, for showing to people who will not read the packs. Every quoted line is copied from a log pack (or, where marked x3210, from the 3.2.10 run output on VM 7804) and carries its source and line number. Lines are cut at column 160; nothing else is changed. No secrets appear in any quoted line.

## Summary

Severity is our assessment. "Tip" = v3.2.x branch tip d60e1b69c4 (reports itself as 3.2.11). "3.2.10" = release_3_2_10 (9071ea041b). "3.2.8" = release_3_2_8 (032be31bb5) plus upstream 24627c69.

| # | Finding | Severity | Shown on | Patch | Status |
|---|---|---|---|---|---|
| 1 | Dictionary collision 1194/1195, routing attribute becomes octets, local 502 | Blocking | tip, 3.2.10, 3.2.8 | 0001 (3.2.8: for-3.2.8/0001-dictionary-328) | Fixed in lab, proven on all three |
| 2 | Disconnect-ACK/NAK dropped on the inbound tunnel | Blocking | tip (live bench) | upstream 8e5fe52a5e (17 Oct, Fixes #5970); our 0002 was the same two lines | Fixed upstream; control run 16 Oct: test 8 fails without it, passes with it (section 11) |
| 3 | num_ids_used assert (dev build); segfault on 3.2.8 | Blocking | tip, 3.2.10, 3.2.8 | 0003 (3.2.8: for-3.2.8/0003-...-328) | Fixed in lab, proven on all three |
| 4 | coa {} sub-block ignored | Low (config) | tip (parse test) | 0004 | Fixed at parse time only |
| 5 | 30 s idle close loses the routing key | Medium | tip | 0005 lab-only | Documentation route chosen |
| 6 | Shutdown assert; v1 fix double-freed | Medium | tip (hub) | 0006 | Fixed in lab, clean exit proven |
| 7 | src/tests/radsec could not fail | High (no coverage) | tip; suite identical on 3.2.10, 3.2.8 | 0008 | Fixed in lab |
| 8 | No Disconnect test | Test gap | tip, 3.2.10, 3.2.8 (patched) | 0009 | Added; fails without 0002 (section 11) |
| 9 | NAS-opened home server has response_window 0: the server gives up in 0.4 s | Medium | tip (hub) | 0007 | Fixed in lab; 20 s wait on a silent NAS proven, base vs patched |
| 10 | After a silent NAS the same home server is marked zombie, then dead on a microsecond race, and never revived | Low (log, stats, triggers) | tip (hub, with 0007) | candidate 0011, not in the series | Candidate proven in lab; whether to add it is open |
| 11 | Control runs: no-0002, idle_timeout 0 documentation route, 402 by policy, per-commit builds, suite on the assembled branch | n/a | tip | none | All as expected |
| 12 | util.c:568 assert | Observed | tip, 3.2.10 | none | Not fixed (section 23) |
| 13 | Protocol-Error dropped on the inbound connection | Low | tip (hub) | commit 12 | Fixed; before/after (section 13) |
| 14 | One key per connection; Status-Server realm add/delete never matched; delete path deadlocked | Medium (draft section 6 MUST) | tip (hub) | commits 13, 14 | Fixed; six-step bench (section 14) |
| 15 | No per-client capability flag | Low | n/a | commit 15 | Added, default yes (section 15) |
| 16 | Routing fallback walked every control attribute and never proxied on a match | Medium | tip (hub) | commit 16 | Fixed; ordered keys proven (section 16) |
| 17 | Busy connections answered 502 | Low | tip (hub) | commit 17 | 505 proven under 300 concurrent requests (section 17) |
| 18 | Originated UDP CoA without Message-Authenticator | Medium (Blast RADIUS) | tip (suite) | commit 18 | Fixed; suite passes without the harness workaround (section 18) |
| 19 | Originated CoA retransmitted over a stream | Low | by reading | commit 20 | Fixed; suite 8/8 |
| 20 | Dynamic home servers refused recv_coa; a +coa home server could not be found by name | Medium (ANP side) | tip (suite) | commits 21, 24 | Fixed; tunnel CoA through a dynamic home server (section 20) |
| 21 | Fixed 300 s block after a failed TCP connection | Medium (radiusdtls-bis 3.8.1) | tip (suite proxy) | commit 22 | Fixed; attempts at 0, 1, 3, 8, 17, 35 s (section 21) |
| 22 | A radsec test which passed once reported ok forever | High (test validity) | tip | commit 23 | Fixed; pass then fail now fails (section 22) |

Suite results in one line each (developer builds, -DWITH_COA_TUNNEL, harness 0008 + test 0009):
- tip: base 0/8, patched 8/8 (p4:1053-1060, p4:818-825).
- 3.2.10: base 0/8, patched 8/8 (x3210:572-579, x3210:231-238).
- 3.2.8: base 1/8 (proxy segfault), patched with the two 3.2.8 variants 8/8 (328:1340-1347, 328-p2:420-427).
- Assembled branch (the ten mail patches applied with git am on d60e1b69c4, built commit by commit): every commit builds with no warnings, suite 8/8 at the tip (ser:37-46, ser:53-60).
- Tranche two (commits 11-25 on top, 16 Oct): clean suite 8/8 after commit 19 (b24:50-57), per-commit builds of the whole branch and the suite at the tip in the series3 pack.

> **How to reproduce in 10 minutes**
>
> Measured on VM 7804 for 3.2.10: each developer build about 70 s (x3210:202, 210, 212, 220); patched suite 17 s, base suite 2 min because every test waits on a dead server (x3210:223, 227, 564, 568).
>
> ```
> ./configure --enable-developer
> echo 'CFLAGS += -DWITH_COA_TUNNEL' >> Make.inc
> make -j4
> git apply 0008-tests-radsec-harness.diff
> git apply 0009-tests-disconnect.diff
> make -C src/tests/radsec tests.radsec        # before: 0/8, proxy ASSERT process.c num_ids_used in test 1
> for p in 0001-dictionary 0002-tls_listen-disconnect-replies 0003-process-num_ids_used \
>          0004-listen-coa-subsection 0006-listen-coa-key-free; do git apply $p.diff; done
> make clean && make -j4                        # clean rebuild: 0001 regenerates attributes.h
> make -C src/tests/radsec clean.tests.radsec
> make -C src/tests/radsec tests.radsec        # after: 8/8, no ASSERT, no CAUGHT SIGNAL
> ```
>
> - The suite is not part of `make test`, and there is no top-level `tests.radsec` target: run it with `make -C src/tests/radsec` (4a4c-p2:489-490).
> - Do the clean rebuild after 0001. An incremental build left listen.o and tls_listen.o on the old attribute numbers on 3.2.8 (328-p2:12-17). That run gave a false 4/8.
> - For 3.2.8, apply upstream 24627c69 first, then for-3.2.8/0001-dictionary-328.diff and for-3.2.8/0003-process-num_ids_used-328.diff in place of 0001 and 0003.

## Sources and conventions

| Alias | File (handover/packs/ unless noted) |
|---|---|
| bench | freeradius_coa_tunnel_bench_2026-10-15.txt (first hub bench, R1-R6, unpatched tip) |
| fixes | freeradius_coa_tunnel_fixes_2026-10-15.txt (R2fix/R6fix, tip + 0001-0004) |
| r4 | freeradius_coa_tunnel_r4_2026-10-15.txt (idle close, key re-attach, idle_timeout 600) |
| 4a4c | freeradius_coa_tunnel_4a4c_suite_2026-10-15.txt (4A, 4C before, 4C v1) |
| 4a4c-p2 | freeradius_coa_tunnel_4a4c_suite_part2_2026-10-15.txt (4C v2, the dead suite) |
| p3 | freeradius_coa_tunnel_suite_part3_2026-10-15.txt (harness v1, base vs patched) |
| p4 | freeradius_coa_tunnel_suite_part4_2026-10-15.txt (harness v2 + Disconnect test, 0/8 vs 8/8) |
| 328 | freeradius_coa_tunnel_328_2026-10-15.txt (3.2.8 segfault) |
| 328-p2 | freeradius_coa_tunnel_328_part2_2026-10-15.txt (3.2.8 variants, 8/8) |
| x3210 | VM 7804 /root/coa-bench/s3210-20261015T200927Z/x.out (3.2.10 runs; read only, not in a pack) |
| p6 | freeradius_coa_tunnel_p6_2026-10-16.txt (0007 + 0010 live with hostapd, C1/C2, suite on a copy tree) |
| p6b | freeradius_coa_tunnel_p6b_402_in_c_2026-10-16.txt (402 in C, 0010, superseded by the policy route) |
| ctl | freeradius_coa_tunnel_no0002_idlectl_results_2026-10-16.txt (no-0002 control run and idle_timeout 0 hold, result summaries; full logs in ..._full_2026-10-16.txt) |
| pa | freeradius_coa_tunnel_pa_402policy_20261016T093651Z.txt (0010 dropped, 402 by policy, 502 for an unknown key, routed positive case) |
| c2 | freeradius_coa_tunnel_c2_silent_nas_20261016T094025Z.txt (silent NAS, 0007 in vs reversed, probe client on the default idle timeout) |
| c2b | freeradius_coa_tunnel_c2b_silent_nas_idle0_20261016T094536Z.txt (silent NAS, 0007 in, probe client idle_timeout 0, five requests) |
| c2c | freeradius_coa_tunnel_c2c_candidate_0011_20261016T095041Z.txt (same sequence with candidate 0011) |
| ser | freeradius_coa_tunnel_series_percommit_suite_2026-10-16.txt (git am of the ten mail patches, per-commit builds, suite) |
| b13 | freeradius_coa_tunnel_t2_b13_commits11-14_20261016T113349Z.txt (Protocol-Error before/after, many keys, Status-Server signs, policy delete, max_keys) |
| b16 | freeradius_coa_tunnel_t2_b16_commits15-18_20261016T115705Z.txt (ordered routing keys, 505 under load; run 1 of the same name carries the suite without the MA workaround) |
| b22 | freeradius_coa_tunnel_t2_b22_backoff_20261016T121443Z.txt (connection back-off before/after) |
| b24 | freeradius_coa_tunnel_t2_b24_harness_dynamic_suite_20261016T122034Z.txt (stale-ok harness fix, clean suite 8/8) |
| b26 | freeradius_coa_tunnel_t2_b26_dynamic_recv_coa_20261016T123221Z.txt (dynamic home server with recv_coa, before/after) |

- **Times.** All UTC. FreeRADIUS -fxx hub lines carry no time. Their time is given above each block, from the hub capture or the helper marks.
- **Hosts.** Hub = radius-coa-dev-01 (10.74.0.62:2083, TLS auth+acct+coa). Twin = radsecproxy-dev-in (fork) on 10.74.0.81, server block fr-coa. Lab edge = bench proxy on 10.74.0.60. NAS = hostapd on hostap-dev-01 (10.74.0.61).
- **Suite.** Three servers on 127.0.0.1: proxy (auth 12340, CoA 12341), home (TLS 12342, CoA 12343) and coa (12344). Lines prefixed fr-home:N, fr-proxy:N or fr-coa:N are line N of that server's log, as quoted by the pack. Their times are the VM clock, which is UTC and matches the run labels.
- **Patch versions.** The hub bench (fixes, r4) applied an earlier form of 0001. It renumbered the two attributes in place (fixes:8862-8863) and gives the same numbers as the current 0001, which moves them into numeric order (sha256 bbe2edd8, applied on 3.2.10, x3210:22). Part 4 on the tip used the first 0009, whose trigger is `TcpSessionKeyDisconnect`. The current 0009 renames it `TcpSessionKey-Disconnect` (sha256 1221f600, x3210:28).

## 1. Dictionary collision 1194/1195

**Defect.** Originating-Realm-Key / Proxy-To-Originating-Realm share 1194/1195 with TOTP-Secret / TOTP-Key (octets), and lookup by number returns the later definition, so the routing attribute is built as octets with no NUL.
listen_coa_find() never matches, and every reverse request is NAKed locally with Error-Cause 502 before anything is sent.

**Code (d60e1b69c4).** share/dictionary.freeradius.internal:307-311. **Fix.** 0001 moves the two attributes to 1190/1191. TOTP is unaffected.

**Shown on.** Tip (hub bench and suite), 3.2.10 (suite) and 3.2.8 (suite). The four dictionary lines are identical in release_3_2_0, 3_2_3, 3_2_8 and 3_2_10 (source only for 3.2.0 and 3.2.3).

```
bench:6935 | 307: ATTRIBUTE	Originating-Realm-Key			1194	string
bench:6936 | 308: ATTRIBUTE	Proxy-To-Originating-Realm		1195	string
bench:6937 | 309:
bench:6938 | 310: ATTRIBUTE	TOTP-Secret				1194	string # base32 encoded
bench:6939 | 311: ATTRIBUTE	TOTP-Key				1195	octets # raw key
x3210:45 | 307:ATTRIBUTE	Originating-Realm-Key			1194	string
x3210:46 | 308:ATTRIBUTE	Proxy-To-Originating-Realm		1195	string
x3210:47 | 310:ATTRIBUTE	TOTP-Secret				1194	string # base32 encoded
x3210:48 | 311:ATTRIBUTE	TOTP-Key				1195	octets # raw key
```

### Before

**Hub bench R2a on the unpatched tip.** Hub radius-coa-dev-01, virtual server coa-originate. The injector's Disconnect arrives on UDP 3799 at 15:23:17.679875 and the NAK leaves at 15:23:17.680392. Nothing goes down the tunnel.

```
bench:866 | 2026-10-15 15:23:17.679875 lo    In  IP (tos 0x0, ttl 64, id 20457, offset 0, flags [none], proto UDP (17), length 163)
bench:2311 | (10) Received Disconnect-Request Id 203 from 127.0.0.1:58662 to 127.0.0.1:3799 length 135
bench:2326 | (10)       update control {
bench:2327 | (10)         EXPAND %{Operator-Name}
bench:2328 | (10)            --> 4IRONWIFI:US
bench:2329 | (10)         &Proxy-To-Originating-Realm := 0x3449524f4e574946493a5553
bench:2334 | (10) There was no response configured: sending Disconnect-NAK
bench:2335 | (10) Sent Disconnect-NAK Id 203 from 127.0.0.1:3799 to 127.0.0.1:58662 length 26
bench:2336 | (10)   Error-Cause = Proxy-Request-Not-Routable
bench:887 | 2026-10-15 15:23:17.680392 lo    In  IP (tos 0x0, ttl 64, id 20458, offset 0, flags [none], proto UDP (17), length 54)
bench:889 | 	Disconnect-NAK (42), id: 0xcb, Authenticator: 9d7bbeba14e4365981d0f0858791f453
bench:890 | 	  Error-Cause Attribute (101), length: 6, Value: Error cause 502: Request Not Routable (Proxy)
bench:1688 | (0) -: Expected Disconnect-ACK got Disconnect-NAK
bench:1698 | Received Disconnect-NAK Id 203 from 127.0.0.1:3799 to 127.0.0.1:58662 length 26
bench:1699 | 	Error-Cause = Proxy-Request-Not-Routable
```

**Suite test 5 (singletunnel_proxy-coa) on base trees.** The same octets value comes from the project's own test policy, `&Proxy-To-Originating-Realm := &Called-Station-Id`. Tip base, home server, 19:15:05:

```
p4:954 | ##### base-p4 isolated 5.singletunnel_proxy-coa: CoA-NAK   (preceding 1.basic-auth: failed)
p4:962 |     Received CoA-NAK Id 32 from 127.0.0.1:12343 to 127.0.0.1:41233 length 26
p4:972 |     fr-home:1722:Thu Oct 15 19:15:05 2026 : Debug: (1)         &Proxy-To-Originating-Realm := &Called-Station-Id -> 0x6b657930
p4:973 |     fr-home:1727:Thu Oct 15 19:15:05 2026 : Debug: (1) There was no response configured: sending CoA-NAK
p4:974 |     fr-home:1728:Thu Oct 15 19:15:05 2026 : Debug: (1) Sent CoA-NAK Id 32 from 127.0.0.1:12343 to 127.0.0.1:41233 length 26
p4:975 |     fr-home:1729:Thu Oct 15 19:15:05 2026 : Debug: (1)   Error-Cause = Proxy-Request-Not-Routable
```

3.2.10 base, home server, 20:16:00:

```
x3210:796 | ##### 3210-base isolated 5.singletunnel_proxy-coa: CoA-NAK   (preceding 1.basic-auth: failed)
x3210:804 |     Received CoA-NAK Id 191 from 127.0.0.1:12343 to 127.0.0.1:45415 length 26
x3210:814 |     fr-home:1728:Thu Oct 15 20:16:00 2026 : Debug: (1)         &Proxy-To-Originating-Realm := &Called-Station-Id -> 0x6b657930
x3210:815 |     fr-home:1733:Thu Oct 15 20:16:00 2026 : Debug: (1) There was no response configured: sending CoA-NAK
x3210:816 |     fr-home:1734:Thu Oct 15 20:16:00 2026 : Debug: (1) Sent CoA-NAK Id 191 from 127.0.0.1:12343 to 127.0.0.1:45415 length 26
x3210:817 |     fr-home:1735:Thu Oct 15 20:16:00 2026 : Debug: (1)   Error-Cause = Proxy-Request-Not-Routable
```

3.2.8 base, home server, 19:46:29. The value is octets here too. The test ends in "No reply", not a NAK, because the 3.2.8 proxy has already crashed (finding 3).

```
328:1550 |     fr-home:1623:Thu Oct 15 19:46:29 2026 : Debug: (0)         &Proxy-To-Originating-Realm := &Called-Station-Id -> 0x6b657930
```

### After

**Hub bench R2fix (tip + 0001-0004), stock policy, no hex workaround.** Injector request at 17:07:19.776388 (UDP capture). A 163-byte record goes out on the inbound connection at 17:07:19.777133 and a 72-byte reply comes back at 17:07:19.782138. The UDP Disconnect-ACK reaches the injector at 17:07:19.782724.

```
fixes:665 | 2026-10-15 17:07:19.776388 lo    In  IP (tos 0x0, ttl 64, id 43235, offset 0, flags [none], proto UDP (17), length 163)
fixes:1783 | (11)         &Proxy-To-Originating-Realm := 4IRONWIFI:US
fixes:1790 | (11) Proxying request to home server 10.74.0.81 port 34211 timeout 0.000000
fixes:1791 | (11) Sent Disconnect-Request Id 94 from 10.74.0.62:2083 to 10.74.0.81:34211 length 141
fixes:508 | 17:07:19.777133 eth0 Out IP 10.74.0.62.radsec > [P.], len 163
fixes:512 | 17:07:19.782138 eth0 In IP 10.74.0.81.34211 > [P.], len 72
fixes:1873 | (11) Received Disconnect-ACK Id 94 from 10.74.0.81:34211 to 10.74.0.62:2083 length 50
fixes:1152 | Received Disconnect-ACK Id 204 from 127.0.0.1:3799 to 127.0.0.1:57757 length 44
fixes:208 | 178:#define PW_ORIGINATING_REALM_KEY 1190
fixes:209 | 179:#define PW_PROXY_TO_ORIGINATING_REALM 1191
fixes:210 | 180:#define PW_TOTP_SECRET 1194
fixes:211 | 181:#define PW_TOTP_KEY 1195
```

**Suite test 5, patched.** Tip, home and proxy, 19:13:26:

```
p4:679 | ##### patched-p4 isolated 5.singletunnel_proxy-coa: ok   (preceding 1.basic-auth: ok)
p4:685 |     Received CoA-ACK Id 21 from 127.0.0.1:12343 to 127.0.0.1:33363 length 241
p4:697 |     fr-home:1681:Thu Oct 15 19:13:26 2026 : Debug: (1)         &Proxy-To-Originating-Realm := &Called-Station-Id -> 'key0'
p4:699 |     fr-home:1698:Thu Oct 15 19:13:26 2026 : Debug: (1) Sent CoA-Request Id 194 from 127.0.0.1:12342 to 127.0.0.1:41625 length 72
p4:700 |     fr-home:1759:Thu Oct 15 19:13:26 2026 : Debug: (1) Received CoA-ACK Id 194 from 127.0.0.1:41625 to 127.0.0.1:12342 length 219
```

3.2.10 patched, 20:12:35:

```
x3210:426 | ##### 3210-patched isolated 5.singletunnel_proxy-coa: ok   (preceding 1.basic-auth: ok)
x3210:432 |     Received CoA-ACK Id 197 from 127.0.0.1:12343 to 127.0.0.1:37733 length 241
x3210:444 |     fr-home:1684:Thu Oct 15 20:12:35 2026 : Debug: (1)         &Proxy-To-Originating-Realm := &Called-Station-Id -> 'key0'
x3210:446 |     fr-home:1701:Thu Oct 15 20:12:35 2026 : Debug: (1) Sent CoA-Request Id 205 from 127.0.0.1:12342 to 127.0.0.1:58417 length 71
x3210:447 |     fr-home:1761:Thu Oct 15 20:12:35 2026 : Debug: (1) Received CoA-ACK Id 205 from 127.0.0.1:58417 to 127.0.0.1:12342 length 218
```

3.2.8 with for-3.2.8/0001-dictionary-328.diff, 20:04:13:

```
328-p2:96 | 299:ATTRIBUTE	Originating-Realm-Key			1190	string
328-p2:97 | 300:ATTRIBUTE	Proxy-To-Originating-Realm		1191	string
328-p2:98 | 305:ATTRIBUTE	TOTP-Secret				1194	string # base32 encoded
328-p2:99 | 306:ATTRIBUTE	TOTP-Key				1195	octets # raw key
328-p2:622 | ##### 328-patched-v3c isolated 5.singletunnel_proxy-coa: ok   (preceding 1.basic-auth: ok)
328-p2:628 |     Received CoA-ACK Id 221 from 127.0.0.1:12343 to 127.0.0.1:38552 length 241
328-p2:640 |     fr-home:1640:Thu Oct 15 20:04:13 2026 : Debug: (1)         &Proxy-To-Originating-Realm := &Called-Station-Id -> 'key0'
328-p2:642 |     fr-home:1657:Thu Oct 15 20:04:13 2026 : Debug: (1) Sent CoA-Request Id 124 from 127.0.0.1:12342 to 127.0.0.1:39125 length 71
328-p2:644 |     fr-home:1719:Thu Oct 15 20:04:13 2026 : Debug: (1) Received CoA-ACK Id 124 from 127.0.0.1:39125 to 127.0.0.1:12342 length 218
```

## 2. Disconnect-ACK/NAK dropped on the inbound tunnel

**Defect.** On a send_coa listener tls_listen.c accepts only CoA-ACK / CoA-NAK as replies, so a Disconnect-ACK (41) or Disconnect-NAK (42) arriving on the tunnel is logged "Invalid packet code ... IGNORED".
The request then times out and the originator never gets an answer.

**Code (d60e1b69c4).** src/main/tls_listen.c:919-925 (the case list), with bad_packet at 942-949. **Fix.** 0002 adds PW_CODE_DISCONNECT_ACK and PW_CODE_DISCONNECT_NAK next to the CoA cases. Matching still runs through ID, Response Authenticator and reply2request[].

**Shown on.** Tip, live bench. On 3.2.10 and 3.2.8, test 8 passes with the full set applied. No run without 0002 has been done yet, so that proof is still open.

```
bench:6689 | 919: #ifdef WITH_COA_TUNNEL
bench:6690 | 920: 	case PW_CODE_COA_ACK:
bench:6691 | 921: 	case PW_CODE_COA_NAK:
bench:6692 | 922: 		if (!listener->send_coa) goto bad_packet;
bench:6693 | 923: 		is_reply = true;
bench:6694 | 924:                 break;
bench:6695 | 925: #endif
```

### Before

**Hub bench R2b on the unpatched tip.** The R2b value carries the NUL terminator as a workaround for finding 1, so the request routes. The hub proxies Disconnect-Request Id 59 down the twin's inbound connection on port 42317.

The hub capture shows the 163-byte request record leaving at 15:25:47.014653 and the 72-byte reply record (the 50-byte Disconnect-ACK) arriving at 15:25:47.017576, 2.9 ms later. The hub drops it and gives up at about 15:25:47.42, then sends a FIN when the assert in finding 3 kills it.

```
bench:2984 | (7)         &Proxy-To-Originating-Realm := 0x3449524f4e574946493a555300
bench:2991 | (7) Proxying request to home server 10.74.0.81 port 42317 timeout 0.000000
bench:2992 | (7) Sent Disconnect-Request Id 59 from 10.74.0.62:2083 to 10.74.0.81:42317 length 141
bench:650 | 15:25:47.014653 eth0 Out IP 10.74.0.62.radsec > [P.], len 163
bench:651 | 15:25:47.014940 eth0 In IP 10.74.0.81.42317 > [.], len 0
bench:652 | 15:25:47.017576 eth0 In IP 10.74.0.81.42317 > [P.], len 72
bench:3005 | (0) (TLS): Disconnect-ACK packet from host 10.74.0.81 port 42317, id=59, length=50
bench:3006 | (TLS) Invalid packet code 41 sent from client twin port 42317 : IGNORED
bench:3075 | (7) No proxy response, giving up on request and marking it done
bench:3077 | (7) ERROR: Failing proxied request for user "anonymous@coa.lab", due to lack of any response from home server 10.74.0.81 port 42317
bench:658 | 15:25:47.422418 eth0 Out IP 10.74.0.62.radsec > [F.], len 0
```

Downstream of the hub the path worked. Twin (fork) journal, 15:25:47:

```
bench:7720 | Thu Oct 15 15:25:47 2026: handle_reverse_coa_request: received Disconnect-Request (id 59) from server fr-coa
bench:7722 | Thu Oct 15 15:25:47 2026: send_coa_to_client: forwarding Disconnect-Request (id 59 -> 0) to client lab-edge
bench:7732 | Thu Oct 15 15:25:47 2026: forward_coa_response: Disconnect-ACK (id 0) from client lab-edge answers request id 59 from server fr-coa
```

NAS hostapd on hostap-dev-01 (epoch 1792077947 = 15:25:47Z; the pack prefixes each line with the hostapd log line number):

```
bench:11777 | 1651:1792077947.015815: RADIUS: Received DAS request (code=40 id=0) from 10.74.0.60:2083 over RADIUS/TLS
bench:11782 | 1672:1792077947.015914: RADIUS DAS: Found a matching session 02:00:00:00:01:00 - disconnecting
bench:11786 | 1749:1792077947.016570: RADIUS message: code=41 (Disconnect-ACK) identifier=0 length=50
bench:11787 | 1760:1792077947.016612: RADIUS: Sent DAS response (72 bytes of TLS data) to 10.74.0.60:2083
```

The originator (radclient on the hub, 40 s timeout) never got an answer. The request was injected at 15:25:46.98 and radclient returned at 15:26:27.06 (bench:1281-1282):

```
bench:2354 | Sent Disconnect-Request Id 37 from 0.0.0.0:42876 to 127.0.0.1:3799 length 135
bench:2363 | (0) No reply from server for ID 37 socket 3
```

The asymmetry is exact. R3 sent a CoA-Request down the same kind of connection at 15:27:47, and its CoA-NAK was accepted:

```
bench:3758 | (0) (TLS): CoA-NAK packet from host 10.74.0.81 port 39693, id=52, length=56
bench:3762 | (7) Received CoA-NAK Id 52 from 10.74.0.81:39693 to 10.74.0.62:2083 length 56
bench:3764 | (7)   Error-Cause = Missing-Attribute
```

R6 sent a burst of 10 Disconnects at 15:32:46. All ten Disconnect-NAKs were dropped (the last two shown):

```
bench:6211 | (0) (TLS): Disconnect-NAK packet from host 10.74.0.81 port 35727, id=38, length=56
bench:6212 | (TLS) Invalid packet code 42 sent from client twin port 35727 : IGNORED
bench:6213 | Waking up in 0.1 seconds.
bench:6214 | (0) (TLS) RADIUS/TLS - recv TLS 1.3 Handshake, Finished
bench:6215 | (0) (TLS): Disconnect-NAK packet from host 10.74.0.81 port 35727, id=16, length=56
bench:6216 | (TLS) Invalid packet code 42 sent from client twin port 35727 : IGNORED
```

### After

**Hub bench R2fix (tip + 0001-0004), 17:07:19.** The request leaves at 17:07:19.777133 and the reply arrives at 17:07:19.782138, 5.0 ms later. The reply is matched and relayed, and the injector gets the ACK.

```
fixes:1791 | (11) Sent Disconnect-Request Id 94 from 10.74.0.62:2083 to 10.74.0.81:34211 length 141
fixes:508 | 17:07:19.777133 eth0 Out IP 10.74.0.62.radsec > [P.], len 163
fixes:512 | 17:07:19.782138 eth0 In IP 10.74.0.81.34211 > [P.], len 72
fixes:1870 | (0) (TLS): Disconnect-ACK packet from host 10.74.0.81 port 34211, id=94, length=50
fixes:1873 | (11) Received Disconnect-ACK Id 94 from 10.74.0.81:34211 to 10.74.0.62:2083 length 50
fixes:1884 | (11) Sent Disconnect-ACK Id 204 from 127.0.0.1:3799 to 127.0.0.1:57757 length 44
fixes:686 | 2026-10-15 17:07:19.782724 lo    In  IP (tos 0x0, ttl 64, id 43242, offset 0, flags [none], proto UDP (17), length 72)
fixes:688 | 	Disconnect-ACK (41), id: 0xcc, Authenticator: 6957c30b0de4b2bfb5a2adf0a2f81432
fixes:1152 | Received Disconnect-ACK Id 204 from 127.0.0.1:3799 to 127.0.0.1:57757 length 44
```

R6fix at 17:08:42 sent ten parallel Disconnects. hostapd answered the first with an ACK and the other nine with NAKs (the session was already gone), and the hub matched all ten:

```
fixes:3891 | (28) Received Disconnect-ACK Id 255 from 10.74.0.81:44945 to 10.74.0.62:2083 length 50
fixes:3902 | (28) Sent Disconnect-ACK Id 129 from 127.0.0.1:3799 to 127.0.0.1:42333 length 44
fixes:3914 | (30) Received Disconnect-NAK Id 57 from 10.74.0.81:44945 to 10.74.0.62:2083 length 56
fixes:4760 | === counts in r6fix-20261015T170827Z.frlog
fixes:4761 |   'Invalid packet code': 0
fixes:4762 |   'IGNORED': 0
fixes:4763 |   'ASSERT': 0
fixes:4764 |   'num_ids': 0
fixes:4765 |   'No proxy response': 0
fixes:4766 |   'Received Disconnect-ACK': 1
fixes:4767 |   'Received Disconnect-NAK': 9
fixes:4768 |   'Sent Disconnect-Request Id': 10
fixes:4769 |   'Proxying request to home server': 10
fixes:4770 |   'Sent Disconnect-ACK': 1
fixes:4771 |   'Sent Disconnect-NAK': 9
```

Code after 0002:

```
fixes:8759 | 919: #ifdef WITH_COA_TUNNEL
fixes:8760 | 920: 	case PW_CODE_COA_ACK:
fixes:8761 | 921: 	case PW_CODE_COA_NAK:
fixes:8762 | 922: 	case PW_CODE_DISCONNECT_ACK:
fixes:8763 | 923: 	case PW_CODE_DISCONNECT_NAK:
fixes:8764 | 924: 		if (!listener->send_coa) goto bad_packet;
fixes:8765 | 925: 		is_reply = true;
fixes:8766 | 926:                 break;
```

## 3. num_ids_used assert (developer build) / segfault on 3.2.8

**Defect.** The reverse path takes its proxy ID on the existing inbound listener without num_ids_used++, but cleanup decrements it under rad_assert(num_ids_used > 0), so a developer build aborts on the first reverse request.
On 3.2.8 the increment has no NULL guard, and the suite proxy segfaults on its first proxied request of any kind.

**Code (d60e1b69c4).** src/main/process.c:2674-2676 (assert and decrement); the only increment is at process.c:2831-2833. 3.2.10: assert at process.c:2625 (x3210:34-36). 3.2.8: unguarded increment at process.c:2576. **Fix.** 0003 moves num_ids_used++ next to count++ after the hash insert (process.c:2869) and deletes the open-new-socket increment.

**Shown on.** Tip (hub bench and suite), 3.2.10 (suite) and 3.2.8 (suite, as a segfault).

```
bench:6792 | 2674: 		if (request->proxy_listener->send_coa) {
bench:6793 | 2675: 			rad_assert(request->proxy_listener->num_ids_used > 0);
bench:6794 | 2676: 			request->proxy_listener->num_ids_used--;
bench:6795 | 2677: 		}
bench:6836 | 2831: 		if (request->proxy_listener && request->proxy_listener->send_coa) {
bench:6837 | 2832: 			request->proxy_listener->num_ids_used++;
bench:6838 | 2833: 		}
```

### Before

**Hub bench on the unpatched tip.** R2b: the Disconnect gives up at about 15:25:47.42 and the hub FIN follows at 15:25:47.422418 (bench:658). R3: the CoA-NAK is accepted, then the same assert fires, with the hub FIN at 15:27:47.636591 (bench:697). R6: assert on the first cleanup, hub FIN at 15:32:46.350027 (bench:843).

```
bench:3075 | (7) No proxy response, giving up on request and marking it done
bench:3080 | ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
bench:3081 | CAUGHT SIGNAL: Aborted
bench:3762 | (7) Received CoA-NAK Id 52 from 10.74.0.81:39693 to 10.74.0.62:2083 length 56
bench:3767 | ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
bench:3768 | CAUGHT SIGNAL: Aborted
bench:6218 | (23) No proxy response, giving up on request and marking it done
bench:6223 | ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
bench:6224 | CAUGHT SIGNAL: Aborted
```

**Suite test 1 (basic-auth) on the tip base.** The proxy aborts at the first reply, so test 1 gets no reply and every later test fails. Harness v1, 19:00:58:

```
p3:161 | RADSEC-TEST 1.basic-auth.request.test... failed
p3:170 | Thu Oct 15 19:00:58 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
p3:171 | CAUGHT SIGNAL: Aborted
p3:199 | /root/fr-base/src/tests/radsec/fr-proxy.log:1399:Thu Oct 15 19:00:58 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used
p3:200 | /root/fr-base/src/tests/radsec/fr-proxy.log:1400:CAUGHT SIGNAL: Aborted
```

Harness v2 full run, 19:16:16:

```
p4:1053 | RADSEC-TEST 1.basic-auth.request.test... failed
p4:1062 | Thu Oct 15 19:16:16 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
p4:1070 | /root/fr-base/src/tests/radsec/fr-proxy.log:1409:Thu Oct 15 19:16:16 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used
p4:1074 |     (0) No reply from server for ID 158 socket 3
```

3.2.10 base, full run, 20:12:47 (process.c[2625] on this release):

```
x3210:572 | RADSEC-TEST 1.basic-auth.request.test... failed
x3210:582 | Thu Oct 15 20:12:47 2026 : Error: ASSERT FAILED src/main/process.c[2625]: request->proxy_listener->num_ids_used > 0
x3210:583 | CAUGHT SIGNAL: Aborted
x3210:611 | /root/fr-3210-base/src/tests/radsec/fr-proxy.log:1418:Thu Oct 15 20:12:47 2026 : Error: ASSERT FAILED src/main/process.c[2625]: request->proxy_listener->num_ids
x3210:612 | /root/fr-3210-base/src/tests/radsec/fr-proxy.log:1419:CAUGHT SIGNAL: Aborted
x3210:625 |     (0) No reply from server for ID 217 socket 3
```

3.2.8 base (with 24627c69), full run, 19:44:16. The proxy segfaults right after opening its TLS connection to the home server. Frames symbolised with addr2line:

```
328:1340 | RADSEC-TEST 1.basic-auth.request.test... failed
328:1341 | RADSEC-TEST 2.ipaddrudp-coa.request.test... failed
328:1342 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
328:1766 | Thu Oct 15 19:44:16 2026 : Debug: Opened new proxy socket 'proxy+coa from client (127.0.0.1, 12342) -> (127.0.0.1, 47493)'
328:1767 | CAUGHT SIGNAL: Segmentation fault
328:1778 |   0x449b51:
328:1779 |       insert_into_proxy_hash
328:1780 |       /root/fr-328-base/src/main/process.c:2576
328:1781 |   0x44cef5:
328:1782 |       request_proxy
328:1783 |       /root/fr-328-base/src/main/process.c:3843 (discriminator 1)
328:1784 |   0x447cf8:
328:1785 |       request_running
328:1786 |       /root/fr-328-base/src/main/process.c:1778
328:1787 |   0x442f29:
328:1788 |       request_handler_thread
328:1789 |       /root/fr-328-base/src/main/threads.c:943
328:1816 |   2576			if (request->proxy_listener->send_coa) request->proxy_listener->num_ids_used++;
```

### After

**R6fix (tip + 0001-0004), 17:08:42.** 11 reverse requests (R2fix 1, R6fix 10) completed and were cleaned up. radiusd 77726 was still running at the end of collection.

```
fixes:4736 | === counts over the whole hub log /root/coa-bench/logs/radiusd-fixes-hubfix-20261015T170526Z.log (4754 lines)
fixes:4737 |   'Invalid packet code': 0
fixes:4738 |   'IGNORED': 0
fixes:4739 |   'ASSERT': 0
fixes:4740 |   'CAUGHT SIGNAL': 0
fixes:4741 |   'num_ids': 0
fixes:4742 |   'No proxy response': 0
fixes:4743 |   'Received Disconnect-ACK': 2
fixes:4744 |   'Received Disconnect-NAK': 9
fixes:4745 |   'Sent Disconnect-Request': 11
fixes:4746 |   'Adding send CoA listener': 2
fixes:4747 |   'Reached idle timeout': 4
fixes:4775 |   77726 Thu Oct 15 17:05:27 2026       05:27 /usr/local/sbin/radiusd -d /usr/local/etc/raddb-coa -n radiusd-coa -fxx -l stdout
```

Suite, full runs, no ASSERT and no CAUGHT SIGNAL. Tip patched, 19:13:37:

```
p4:818 | RADSEC-TEST 1.basic-auth.request.test... ok
p4:819 | RADSEC-TEST 2.ipaddrudp-coa.request.test... ok
p4:820 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
p4:821 | RADSEC-TEST 4.homepooltls-coa.request.test... ok
p4:822 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
p4:823 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... ok
p4:824 | RADSEC-TEST 7.coareply-auth.request.test... ok
p4:825 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... ok
```

3.2.10 patched, 20:12:07-20:12:46:

```
x3210:231 | RADSEC-TEST 1.basic-auth.request.test... ok
x3210:232 | RADSEC-TEST 2.ipaddrudp-coa.request.test... ok
x3210:233 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
x3210:234 | RADSEC-TEST 4.homepooltls-coa.request.test... ok
x3210:235 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
x3210:236 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... ok
x3210:237 | RADSEC-TEST 7.coareply-auth.request.test... ok
x3210:238 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... ok
x3210:560 | --- ASSERT lines (unique)
x3210:561 | --- CAUGHT count: 0 logs
```

3.2.8 with for-3.2.8/0003-process-num_ids_used-328.diff, clean rebuild, 20:03:45. The next header follows directly, so no lines matched:

```
328-p2:93 | 2426:			rad_assert(request->proxy_listener->num_ids_used > 0);
328-p2:94 | 2427:			request->proxy_listener->num_ids_used--;
328-p2:95 | 2611:	if (request->proxy_listener->send_coa) request->proxy_listener->num_ids_used++;
328-p2:420 | RADSEC-TEST 1.basic-auth.request.test... ok
328-p2:421 | RADSEC-TEST 2.ipaddrudp-coa.request.test... ok
328-p2:422 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
328-p2:423 | RADSEC-TEST 4.homepooltls-coa.request.test... ok
328-p2:424 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
328-p2:425 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... ok
328-p2:426 | RADSEC-TEST 7.coareply-auth.request.test... ok
328-p2:427 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... ok
328-p2:772 | === ASSERT/CAUGHT/Invalid packet code across v3c runs
328-p2:773 | === hub after
```

## 4. coa {} sub-block ignored

**Defect.** listen_parse() finds the coa {} sub-section of a +coa listener but parses the enclosing listen section, so irt / mrt / mrc / mrd inside coa {} are silently ignored.
The defaults (irt 2, mrd 30) apply instead.

**Code (d60e1b69c4).** src/main/listen.c:4609-4611. **Fix.** 0004 changes it to cf_section_parse(coa, this, coa_config). This is proven at parse time only. The values feed the originate-CoA retransmit path, not the proxied reverse path, which still logs "timeout 0.000000".

**Shown on.** Tip only.

```
bench:6537 | 4609: 		coa = cf_section_sub_find(cs, "coa");
bench:6538 | 4610: 		if (coa) {
bench:6539 | 4611: 			rcode = cf_section_parse(cs, this, coa_config);
```

### Before

**Parse test on the unpatched tip** (radiusd -C on a throwaway copy of the hub config, 15:18:24). In test A, irt 3 and mrd 20 are placed inside coa {}, and the server prints the defaults:

```
bench:6959 | --- A
bench:6983 | 814:  	lifetime = 0
bench:6984 | 815:  	idle_timeout = 0
bench:6985 | 818: 	irt = 2
bench:6986 | 819: 	mrt = 16
bench:6987 | 820: 	mrc = 5
bench:6988 | 821: 	mrd = 30
```

In test B the same items are placed directly in listen {}, and the server prints them:

```
bench:6990 | --- B
bench:7013 | 813:  	max_connections = 16
bench:7014 | 814:  	lifetime = 0
bench:7015 | 815:  	idle_timeout = 0
bench:7016 | 818: 	irt = 3
bench:7017 | 819: 	mrt = 16
bench:7018 | 820: 	mrc = 5
bench:7019 | 821: 	mrd = 20
```

### After

**Tip + 0004, hub startup at 17:05:28.** The configured values inside coa {} are printed:

```
fixes:335 | 	# listen.c:4609-4611 finds this subsection but parses the listen section itself
fixes:336 | 	coa {
fixes:337 | 		irt = 3
fixes:338 | 		mrt = 16
fixes:339 | 		mrc = 5
fixes:340 | 		mrd = 20
fixes:341 | 	}
fixes:1091 |   coa {
fixes:1092 |   	irt = 3
fixes:1093 |   	mrt = 16
fixes:1094 |   	mrc = 5
fixes:1095 |   	mrd = 20
fixes:1096 |   }
```

For contrast, the same listen section before 0004:

```
fixes:1122 | === contrast: same listen section coa {} values in the earlier run radiusd-X-s1.log (before 0004)
fixes:1123 | 72: 	irt = 2
fixes:1124 | 73: 	mrt = 16
fixes:1125 | 74: 	mrc = 5
fixes:1126 | 75: 	mrd = 30
```

## 5. 30 s idle close loses the routing key

**Defect.** With lifetime = 0 the listener turns idle_timeout 0 into 30 and every client defaults to 30, so a keyed connection without traffic closes after about 30 s.
The peer reconnects at once but without the key, which is attached only by the next authentication on the new connection, so reverse requests in between get a local 502.

**Code (d60e1b69c4).** src/main/listen.c:2043-2044 (forced 30), src/main/client.c:523 (client default 30) and src/main/listen.c:1432-1436 (the smaller value wins). **Fix.** Documentation route, decided 15 Oct about 20:10 UTC. On the +coa listener use `limit { lifetime = <n> idle_timeout = 0 }`, and set `idle_timeout = 0` on the client. With lifetime > 0 the else-branch at 2043 is never reached and idle_timeout stays 0. That is from code reading; it was not run on the bench. Each lifetime close still leaves a keyless window until the next authentication passes over the new connection. 0005 (4A) stays lab-only.

**Shown on.** Tip only (unpatched, and tip + 0001-0004, which do not touch this path).

```
bench:6576 | 2032: 		if (sock->limit.lifetime) {
bench:6577 | 2033: 			if (sock->limit.lifetime < 5) {
bench:6578 | 2034: 				WARN("Setting lifetime to 5");
bench:6579 | 2035: 				sock->limit.lifetime = 5;
bench:6580 | 2036: 			}
bench:6581 | 2037:
bench:6582 | 2038: 			if (sock->limit.idle_timeout > sock->limit.lifetime) {
bench:6583 | 2039: 				WARN("Setting idle_timeout to 0");
bench:6584 | 2040: 				sock->limit.idle_timeout = 0;
bench:6585 | 2041: 			}
bench:6586 | 2042:
bench:6587 | 2043: 		} else if (!sock->limit.idle_timeout) {
bench:6588 | 2044: 			sock->limit.idle_timeout = 30;
bench:6589 | 2045: 		}
bench:6593 | 1432: 	if (client->limit.idle_timeout &&
bench:6594 | 1433: 	    ((sock->limit.idle_timeout == 0) ||
bench:6595 | 1434: 	     (client->limit.idle_timeout < sock->limit.idle_timeout))) {
bench:6596 | 1435: 		sock->limit.idle_timeout = client->limit.idle_timeout;
bench:6597 | 1436: 	}
bench:6602 | 523: 	{ "idle_timeout", FR_CONF_OFFSET(PW_TYPE_INTEGER, RADCLIENT, limit.idle_timeout), "30" },
```

### Before

**First hub bench R4 on the unpatched tip.** The key attached on connection 36233 at 15:29:23 (Accounting-Start 15:29:23.68). The hub closed the connection 29.83 s later, at 15:29:53.518807 (hub capture). The twin reconnected on 36229 without a key, and the Disconnect at 15:31:06.036 got a local 502:

```
bench:4419 | (5) Adding send CoA listener with key 4IRONWIFI:US
bench:743 | 15:29:53.518807 eth0 Out IP 10.74.0.62.radsec > [F.], len 0
bench:4557 | Reached idle timeout on socket auth+acct+coa from client (10.74.0.81, 36233) -> (*, 2083, virtual-server=coa-hub)
bench:4563 | Listening on auth+acct+coa from client (10.74.0.81, 36229) -> (*, 2083, virtual-server=coa-hub)
bench:8401 | Thu Oct 15 15:29:53 2026: closeh: connection to server fr-coa lost
bench:8402 | Thu Oct 15 15:29:53 2026: tlsconnect: reconnecting to fr-coa
bench:934 | 2026-10-15 15:31:06.035993 lo    In  IP (tos 0x0, ttl 64, id 19550, offset 0, flags [none], proto UDP (17), length 163)
bench:4690 | (9)         &Proxy-To-Originating-Realm := 0x3449524f4e574946493a555300
bench:4695 | (9) There was no response configured: sending Disconnect-NAK
bench:4696 | (9) Sent Disconnect-NAK Id 239 from 127.0.0.1:3799 to 127.0.0.1:36646 length 26
bench:4697 | (9)   Error-Cause = Proxy-Request-Not-Routable
bench:955 | 2026-10-15 15:31:06.036545 lo    In  IP (tos 0x0, ttl 64, id 19551, offset 0, flags [none], proto UDP (17), length 54)
bench:957 | 	Disconnect-NAK (42), id: 0xef, Authenticator: ba3d5d21eb3b63a05baf2e2888a94ef5
bench:958 | 	  Error-Cause Attribute (101), length: 6, Value: Error cause 502: Request Not Routable (Proxy)
```

**r4a on tip + 0001-0004 (idle unchanged), with a timestamped mirror of the hub log.** The key attached on 38545. Status-Server kept the connection up only while it arrived inside 30 s. The connection idled out 30.524 s after the last Status-Server, the twin reconnected on 45777 with no key line, and the old session's Disconnect then got a local 502:

```
r4:1190 | 534:17:42:49.131406 (101) Adding send CoA listener with key 4IRONWIFI:US
r4:1209 | 823:17:45:37.001696 (0) (TLS): Status-Server packet from host 10.74.0.81 port 38545, id=0, length=38
r4:1210 | 833:17:45:37.001779 (109) Sent Access-Accept Id 0 from 0.0.0.0:2083 to 10.74.0.81:38545 length 38
r4:1211 | 842:17:46:07.001690 (0) (TLS): Status-Server packet from host 10.74.0.81 port 38545, id=0, length=38
r4:1212 | 852:17:46:07.001767 (110) Sent Access-Accept Id 0 from 0.0.0.0:2083 to 10.74.0.81:38545 length 38
r4:1213 | 860:17:46:37.526085 Reached idle timeout on socket auth+acct+coa from client (10.74.0.81, 38545) -> (*, 2083, virtual-server=coa-hub)
r4:385 | 17:46:37.525877 eth0 Out IP 10.74.0.62.radsec > [F.], len 0
r4:3439 | 2026-10-15T17:46:37.526541+0000 radius-dr-test-v10 radsecproxy-or[887185]: Thu Oct 15 17:46:37 2026: closeh: connection to server fr-coa lost
r4:3440 | 2026-10-15T17:46:37.529336+0000 radius-dr-test-v10 radsecproxy-or[887185]: Thu Oct 15 17:46:37 2026: tlsconnect: reconnecting to fr-coa
r4:1214 | 866:17:46:37.528127 Listening on auth+acct+coa from client (10.74.0.81, 45777) -> (*, 2083, virtual-server=coa-hub)
r4:1215 | 934:17:46:40.703556 (111) Received Disconnect-Request Id 176 from 127.0.0.1:53855 to 127.0.0.1:3799 length 135
r4:1216 | 952:17:46:40.703731 (111)         &Proxy-To-Originating-Realm := 4IRONWIFI:US
r4:1217 | 957:17:46:40.703778 (111) There was no response configured: sending Disconnect-NAK
r4:1218 | 958:17:46:40.703787 (111) Sent Disconnect-NAK Id 176 from 127.0.0.1:3799 to 127.0.0.1:53855 length 26
r4:1219 | 959:17:46:40.703805 (111)   Error-Cause = Proxy-Request-Not-Routable
```

Status-Server cadence (25.5-30.0 s) racing the 30 s timer, from the mirror (the pack prints these summary lines cut short):

```
r4:2467 | 17:45:37.001696 38545 gap 29.000 Status-Server packet from host 1
r4:2468 | 17:46:07.001690 38545 gap 30.000 Status-Server packet from host 1
r4:2469 | 17:46:37.526085 38545 gap 30.524 Reached idle timeout on socket a
r4:2470 | 17:46:37.528127 OPEN 45777
r4:2471 | 17:47:04.001521 45777 gap 26.473 Status-Server packet from host 1
r4:2472 | 17:47:33.001417 45777 gap 29.000 Status-Server packet from host 1
r4:2473 | 17:48:03.513867 45777 gap 30.512 Reached idle timeout on socket a
r4:2474 | 17:48:03.515044 OPEN 44617
r4:2475 | 17:48:33.521200 44617 gap 30.006 Reached idle timeout on socket a
r4:2476 | 17:48:33.522305 OPEN 40751
```

### After

**r4b, configuration only: idle_timeout = 600 in the listener limit {} and in client twin.** Parsed values at startup:

```
r4:305 | 39:  limit {
r4:306 | 40:  	max_connections = 16
r4:307 | 41:  	lifetime = 0
r4:308 | 42:  	idle_timeout = 600
r4:309 | 43:  }
r4:310 | 45:  client twin {
r4:311 | 46:  	ipaddr = 10.74.0.81
r4:312 | 50:   limit {
r4:313 | 51:   	max_connections = 16
r4:314 | 52:   	lifetime = 0
r4:315 | 53:   	idle_timeout = 600
r4:316 | 54:   }
```

The key attached on 39299 at 18:08:37 and the station left at 18:08:45 (Accounting-Stop). The connection then held through a 90 s window with Status-Server only:

```
r4:2342 | 18:08:37.788328 (6) Adding send CoA listener with key 4IRONWIFI:US
r4:2270 | 1583:18:08:45.786587 (8)   Acct-Status-Type = Stop
r4:2271 | 1648:18:09:15.791431 (0) (TLS): Status-Server packet from host 10.74.0.81 port 39299, id=0, length=38
r4:2272 | 1658:18:09:15.791545 (9) Sent Access-Accept Id 0 from 0.0.0.0:2083 to 10.74.0.81:39299 length 38
r4:2273 | 1666:18:09:45.796761 (0) (TLS): Status-Server packet from host 10.74.0.81 port 39299, id=0, length=38
r4:2274 | 1676:18:09:45.796831 (10) Sent Access-Accept Id 0 from 0.0.0.0:2083 to 10.74.0.81:39299 length 38
r4:2275 | 1684:18:10:11.801148 (0) (TLS): Status-Server packet from host 10.74.0.81 port 39299, id=0, length=38
r4:2276 | 1694:18:10:11.801217 (11) Sent Access-Accept Id 0 from 0.0.0.0:2083 to 10.74.0.81:39299 length 38
r4:1105 | 2026-10-15T18:08:48.271984887Z ss:
r4:1106 | Recv-Q Send-Q Local Address:Port Peer Address:Port Process
r4:1107 | 0      0         10.74.0.62:2083   10.74.0.81:39299 users:(("radiusd",pid=83614,fd=11))
r4:1114 | 2026-10-15T18:10:18.319156948Z ss:
r4:1115 | Recv-Q Send-Q Local Address:Port Peer Address:Port Process
r4:1116 | 0      0         10.74.0.62:2083   10.74.0.81:39299 users:(("radiusd",pid=83614,fd=11))
r4:1118 | 2026-10-15T18:10:18.331336071Z after 90 s: 'Reached idle timeout' since stop mark = 0
```

The Disconnect 90 s after the last session packet was proxied down the same connection 39299. hostapd answered with a NAK because the station was gone, so routing worked and there was no local 502. The hub capture shows the request leaving at 18:10:18.406701 and the reply arriving at 18:10:18.409264. The mirror stamps these lines about 0.4 s later, on arrival at its tail.

```
r4:2278 | 1722:18:10:18.802671 (12)         &Proxy-To-Originating-Realm := 4IRONWIFI:US
r4:2279 | 1729:18:10:18.802711 (12) Proxying request to home server 10.74.0.81 port 39299 timeout 0.000000
r4:2280 | 1730:18:10:18.802717 (12) Sent Disconnect-Request Id 97 from 10.74.0.62:2083 to 10.74.0.81:39299 length 141
r4:2281 | 1747:18:10:18.802814 (12) Received Disconnect-NAK Id 97 from 10.74.0.81:39299 to 10.74.0.62:2083 length 56
r4:2282 | 1749:18:10:18.802826 (12)   Error-Cause = Session-Context-Not-Found
r4:722 | 18:10:18.406701 eth0 Out IP 10.74.0.62.radsec > [P.], len 163
r4:724 | 18:10:18.409264 eth0 In IP 10.74.0.81.39299 > [P.], len 78
```

At collection, 11 min after the last non-Status-Server packet, the connection was still up:

```
r4:2571 | === 600 s check (r4b): last non-Status-Server packet on the keyed connection and every idle close after it
r4:2572 | 1747:18:10:18.802814 (12) Received Disconnect-NAK Id 97 from 10.74.0.81:39299 to 10.74.0.62:2083 length 56
r4:2573 | now 2026-10-15T18:21:19.303412469Z; connection:
r4:2574 | Recv-Q Send-Q Local Address:Port Peer Address:Port
r4:2575 | 0      0         10.74.0.62:2083   10.74.0.81:39299
```

For the record, the lab-only 0005 (4A) run with idle_timeout = 0 on both the listener and the client: Status-Server gaps of 31-32 s, and no idle close. 0005 is not proposed upstream.

```
4a4c:478 | 887:18:38:18.524435 Listening on auth+acct+coa from client (10.74.0.81, 43469) -> (*, 2083, virtual-server=coa-hub)
4a4c:479 | 953:18:38:45.001772 (0) (TLS): Status-Server packet from host 10.74.0.81 port 43469, id=0, length=38
4a4c:480 | 972:18:39:17.001812 (0) (TLS): Status-Server packet from host 10.74.0.81 port 43469, id=0, length=38
4a4c:481 | 990:18:39:49.001780 (0) (TLS): Status-Server packet from host 10.74.0.81 port 43469, id=0, length=38
4a4c:482 | 1008:18:40:20.001411 (0) (TLS): Status-Server packet from host 10.74.0.81 port 43469, id=0, length=38
```

## 6. Shutdown assert, and the v1 double free

**Defect.** Key nodes are never removed from coa_tree, so listen_coa_free() asserts on a normal SIGTERM of any instance that ever attached a key.
The first lab fix (assert removed only) then double-freed, because entries of still-open connections touched the key from their destructors during teardown.

**Code (d60e1b69c4).** src/main/listen.c:5086 (rad_assert in listen_coa_free, 5080-5089). **Fix.** 0006 removes the assert, clears entry->coa_key for every entry in a walk before the hash is freed, and makes the entry destructor return early when the key is gone.

**Shown on.** Tip only (hub binary).

```
r4:3014 | 5080: void listen_coa_free(void)
r4:3015 | 5081: {
r4:3016 | 5082: 	/*
r4:3017 | 5083: 	 *	If we are freeing the tree, then all of the listeners
r4:3018 | 5084: 	 *	must have been freed first.
r4:3019 | 5085: 	 */
r4:3020 | 5086: 	rad_assert(rbtree_num_elements(coa_tree) == 0);
r4:3021 | 5087: 	rbtree_free(coa_tree);
```

### Before

**Unpatched shutdown path, tip + 0001-0004.** SIGTERM to pid 77726 at 18:07:58 (mirror):

```
r4:1319 | 3734:18:07:58.242159 ASSERT FAILED src/main/listen.c[5086]: rbtree_num_elements(coa_tree) == 0
r4:1320 | 3735:18:07:58.242198 CAUGHT SIGNAL: Aborted
```

SIGTERM to pid 83614 at 18:38:14.43 (key 4IRONWIFI:US attached), complete tail:

```
4a4c:127 | Signalled to terminate
4a4c:128 | Exiting normally
4a4c:144 | ASSERT FAILED src/main/listen.c[5086]: rbtree_num_elements(coa_tree) == 0
4a4c:145 | CAUGHT SIGNAL: Aborted
4a4c:146 | Backtrace of last 7 frames:
4a4c:147 | /usr/local/lib/libfreeradius-radius.so(fr_fault+0x11d)[0x7f559bdbddef]
4a4c:148 | /usr/local/lib/libfreeradius-server.so(rad_assert_fail+0x49)[0x7f559be267e9]
4a4c:149 | /usr/local/sbin/radiusd(listen_coa_free+0x35)[0x42aa1e]
4a4c:150 | /usr/local/sbin/radiusd(main+0xfa8)[0x43bdb6]
4a4c:151 | /lib64/libc.so.6(+0x2a610)[0x7f559b22a610]
4a4c:152 | /lib64/libc.so.6(__libc_start_main+0x80)[0x7f559b22a6c0]
4a4c:153 | /usr/local/sbin/radiusd(_start+0x25)[0x411865]
4a4c:164 | Oct 15 18:38:14 radius-coa-dev-01 systemd-coredump[87875]: Process 83614 (radiusd) of user 0 dumped core.
```

**v1 (0005 4C, assert removed only).** The key was attached by a local probe, and SIGTERM was sent at 18:40:53.90:

```
4a4c:297 | 2026-10-15T18:40:53.895926632Z pkill -x radiusd
4a4c:298 | /root/patches/s45-part1.sh: line 91: 88088 Aborted                 (core dumped) setsid nohup /usr/local/sbin/radiusd -d $C -n radiusd-coa -fxx -l stdout > $F1
4a4c:486 | 1159:18:40:53.902260 Signalled to terminate
4a4c:487 | 1160:18:40:53.902268 Exiting normally
4a4c:488 | 1176:18:40:53.907556 double free or corruption (fasttop)
4a4c:319 | double free or corruption (fasttop)
4a4c:691 |         Signal: 6 (ABRT)
4a4c:692 |      Timestamp: Thu 2026-10-15 18:40:53 UTC (1min 40s ago)
```

### After

**0006 (4C v2), pid 90356, 18:46:20.** One key was attached on a connection that then closed, and a second key on a connection held open across the shutdown (the twin connection was also open):

```
4a4c-p2:189 | probe: TLS up TLSv1.3 local port 53050 Operator-Name 4LOCALPROBE:YY
4a4c-p2:190 | probe: reply code 2 Access-Accept id 77 length 38
4a4c-p2:191 | probe: holding connection open 60 s
4a4c-p2:192 | 2026-10-15T18:46:20.438582111Z ss:
4a4c-p2:193 | Recv-Q Send-Q Local Address:Port Peer Address:Port Process
4a4c-p2:194 | 0      0         10.74.0.62:2083   10.74.0.81:45271 users:(("radiusd",pid=90356,fd=11))
4a4c-p2:195 | 0      0          127.0.0.1:2083    127.0.0.1:53050 users:(("radiusd",pid=90356,fd=13))
4a4c-p2:199 | 110:(0) Adding send CoA listener with key 4LOCALPROBE:ZZ
4a4c-p2:204 | 227:(1) Adding send CoA listener with key 4LOCALPROBE:YY
4a4c-p2:206 | 2026-10-15T18:46:20.453335177Z pkill -x radiusd (pid 90356)
4a4c-p2:210 | Signalled to terminate
4a4c-p2:211 | Exiting normally
4a4c-p2:227 | --- ASSERT|CAUGHT|double free|corruption|Exiting|abort in tail:
4a4c-p2:228 | 3:Exiting normally
4a4c-p2:229 | --- exit status file
4a4c-p2:230 | 2026-10-15T18:46:20.474305468Z radiusd exit status 0
4a4c-p2:236 | --- coredumpctl list --since -5min
4a4c-p2:237 | No coredumps found.
```

## 7. The test suite that could not fail

**Defect.** src/tests/radsec could not fail: two sed commands write to their own input file, emptying every expectation and config-home/main.conf, and none of the three servers started (eap: no Auth-Type EAP section).
Every test still printed ok on "No reply from server".

**Code (d60e1b69c4).** src/tests/radsec/runtest.sh:62 and src/tests/radsec/all.mk:88. **Fix.** 0008: runtest.sh reads the delay from the .reply and writes .reply.tmp from .reply in one sed. PID_SERVER renders main.conf.template into main.conf. config-home/main.conf becomes a template. The raddb target is made rerun-safe. The proxy CoA listener gets its own localhost client.

**Shown on.** Tip (before and after). src/tests/radsec is byte-identical on 3.2.10 (x3210:53-54) and 3.2.8 (328:53), and after 0008 it runs on both.

```
4a4c-p2:1194 | /root/fr-base/src/tests/radsec/all.mk:88:			$(TEST_PATH)/config-$(1)/main.conf > $(TEST_PATH)/config-$(1)/main.conf
4a4c-p2:1195 | /root/fr-base/src/tests/radsec/runtest.sh:62:sed '/delay/d' $TEST_NAME.reply.tmp > $TEST_NAME.reply.tmp
```

### Before

**As shipped, tip, 18:50:46-18:52:45.** There is no top-level target. All three servers fail to start, yet seven tests report ok:

```
4a4c-p2:489 | make: *** No rule to make target 'tests.radsec'.  Stop.
4a4c-p2:490 | --- top-level target missing; make -C src/tests/radsec tests.radsec
4a4c-p2:576 | Configuring radiusd coa ->  Starting coa server... failed
4a4c-p2:596 | Thu Oct 15 18:50:47 2026 : Error: /root/fr-base/src/tests/radsec/raddb//mods-enabled/eap[14]: Failed to find 'Auth-Type EAP' section.  Cannot authenticate users
4a4c-p2:598 | Configuring radiusd home ->  Starting home server... failed
4a4c-p2:642 | RADSEC-TEST 1.basic-auth.request.test... ok
4a4c-p2:643 | RADSEC-TEST 2.ipaddrudp-coa.request.test... ok
4a4c-p2:644 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
4a4c-p2:645 | RADSEC-TEST 4.homepooltls-coa.request.test... ok
4a4c-p2:646 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
4a4c-p2:647 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... ok
4a4c-p2:648 | RADSEC-TEST 7.coareply-auth.request.test... ok
```

Per test: the expectation file is 0 bytes, there is no reply, and the result is "succeded":

```
4a4c-p2:889 | -rw-r--r--.  1 root root    0 Oct 15 18:51 1.basic-auth.reply.tmp
4a4c-p2:897 | --- 1.basic-auth.reply.tmp (0 bytes):
4a4c-p2:914 | (0) No reply from server for ID 172 socket 3
4a4c-p2:916 | This test succeded!
4a4c-p2:1439 | === base 1.basic-auth.result: ok=This test succeded! reply.tmp=0 bytes
4a4c-p2:1440 | (0) No reply from server for ID 172 socket 3
4a4c-p2:1453 | === patched 1.basic-auth.result: ok=This test succeded! reply.tmp=0 bytes
4a4c-p2:1454 | (0) No reply from server for ID 182 socket 3
```

After one run the tracked config is gone:

```
4a4c-p2:1017 | === git status of suite dir
4a4c-p2:1018 |  D src/tests/radsec/config-home/main.conf
```

### After

**With 0008, the servers start and the suite can fail.** Tip base, harness v1, 19:00:57 (the defects of findings 3 and 9 now show):

```
p3:158 | Configuring radiusd coa ->  Starting coa server... ok
p3:159 | Configuring radiusd home ->  Starting home server... ok
p3:160 | Configuring radiusd proxy ->  Starting proxy server... ok
p3:161 | RADSEC-TEST 1.basic-auth.request.test... failed
p3:162 | RADSEC-TEST 2.ipaddrudp-coa.request.test... failed
p3:163 | RADSEC-TEST 3.homepooludp-coa.request.test... failed
p3:164 | RADSEC-TEST 4.homepooltls-coa.request.test... failed
p3:165 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... failed
p3:166 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... failed
p3:167 | RADSEC-TEST 7.coareply-auth.request.test... failed
p3:168 | FreeRADIUS terminated during test
p3:169 | GDB output was:
p3:170 | Thu Oct 15 19:00:58 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
p3:171 | CAUGHT SIGNAL: Aborted
```

Harness v2 + 0009, tip, full runs. Base, 19:16:16:

```
p4:1050 | Configuring radiusd coa ->  Starting coa server... ok
p4:1051 | Configuring radiusd home ->  Starting home server... ok
p4:1052 | Configuring radiusd proxy ->  Starting proxy server... ok
p4:1053 | RADSEC-TEST 1.basic-auth.request.test... failed
p4:1054 | RADSEC-TEST 2.ipaddrudp-coa.request.test... failed
p4:1055 | RADSEC-TEST 3.homepooludp-coa.request.test... failed
p4:1056 | RADSEC-TEST 4.homepooltls-coa.request.test... failed
p4:1057 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... failed
p4:1058 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... failed
p4:1059 | RADSEC-TEST 7.coareply-auth.request.test... failed
p4:1060 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... failed
p4:1062 | Thu Oct 15 19:16:16 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
p4:1065 | Thu Oct 15 19:16:32 2026 : Error: ASSERT FAILED src/main/util.c[568]: !request->in_proxy_hash
```

Patched (0001-0006), 19:13:37:

```
p4:815 | Configuring radiusd coa ->  Starting coa server... ok
p4:816 | Configuring radiusd home ->  Starting home server... ok
p4:817 | Configuring radiusd proxy ->  Starting proxy server... ok
p4:818 | RADSEC-TEST 1.basic-auth.request.test... ok
p4:819 | RADSEC-TEST 2.ipaddrudp-coa.request.test... ok
p4:820 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
p4:821 | RADSEC-TEST 4.homepooltls-coa.request.test... ok
p4:822 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
p4:823 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... ok
p4:824 | RADSEC-TEST 7.coareply-auth.request.test... ok
p4:825 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... ok
```

3.2.10 base and patched, full runs (20:12:46 and 20:12:07):

```
x3210:569 | Configuring radiusd coa ->  Starting coa server... ok
x3210:570 | Configuring radiusd home ->  Starting home server... ok
x3210:571 | Configuring radiusd proxy ->  Starting proxy server... ok
x3210:572 | RADSEC-TEST 1.basic-auth.request.test... failed
x3210:573 | RADSEC-TEST 2.ipaddrudp-coa.request.test... failed
x3210:574 | RADSEC-TEST 3.homepooludp-coa.request.test... failed
x3210:575 | RADSEC-TEST 4.homepooltls-coa.request.test... failed
x3210:576 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... failed
x3210:577 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... failed
x3210:578 | RADSEC-TEST 7.coareply-auth.request.test... failed
x3210:579 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... failed
x3210:228 | Configuring radiusd coa ->  Starting coa server... ok
x3210:229 | Configuring radiusd home ->  Starting home server... ok
x3210:230 | Configuring radiusd proxy ->  Starting proxy server... ok
x3210:231 | RADSEC-TEST 1.basic-auth.request.test... ok
x3210:232 | RADSEC-TEST 2.ipaddrudp-coa.request.test... ok
x3210:233 | RADSEC-TEST 3.homepooludp-coa.request.test... ok
x3210:234 | RADSEC-TEST 4.homepooltls-coa.request.test... ok
x3210:235 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
x3210:236 | RADSEC-TEST 6.singletunnel_originate-coa.request.test... ok
x3210:237 | RADSEC-TEST 7.coareply-auth.request.test... ok
x3210:238 | RADSEC-TEST 8.singletunnel_originate-disconnect.request.test... ok
```

## 8. The real Disconnect test (0009)

**Gap.** The suite had no Disconnect test, so finding 2 could not show in it.
0009 adds 8.singletunnel_originate-disconnect: home originates a Disconnect by key0 down the proxy's TLS connection, the proxy relays it to the coa server, and the expectation is the logged chain.

**Code.** New test files plus one case in config-home/main.conf.template. **Fix.** Test only; no server code changes.

**Shown on.** Tip, 3.2.10 and 3.2.8, patched, all ok. The base fails on all three, but for findings 1 and 3, not 2. The control run that would isolate 0002 (patched minus 0002, test 8 must fail) has not been run.

```
p4:555 |  					coa:Proxy-To-Originating-Realm := &Called-Station-Id
p4:556 |  				}
p4:557 |  			}
p4:558 | +			case "TcpSessionKeyDisconnect" {
p4:559 | +				update disconnect {
p4:560 | +					&Proxy-To-Originating-Realm := &Called-Station-Id
p4:561 | +				}
p4:562 | +			}
```

### Before

**Tip base, isolated test 8, 19:16:13.** The proxy is already dead from test 1, and the home server builds the realm as octets. The radclient Disconnect-ACK is the home server's local answer to the trigger request, not the tunnel chain, and the test fails on the missing chain:

```
p4:1023 | ##### base-p4 isolated 8.singletunnel_originate-disconnect: failed   (preceding 1.basic-auth: failed)
p4:1030 |     Received Disconnect-ACK Id 219 from 127.0.0.1:12343 to 127.0.0.1:51260 length 20
p4:1038 |     fr-home:1706:Thu Oct 15 19:16:13 2026 : Debug: (1) Received Disconnect-Request Id 219 from 127.0.0.1:51260 to 127.0.0.1:12343 length 51
p4:1039 |     fr-home:1714:Thu Oct 15 19:16:13 2026 : Debug: (1)       COA-Packet-Type := Disconnect-Request
p4:1040 |     fr-home:1734:Thu Oct 15 19:16:13 2026 : Debug: (1) Sent Disconnect-ACK Id 219 from 127.0.0.1:12343 to 127.0.0.1:51260 length 20
p4:1041 |     fr-home:1752:Thu Oct 15 19:16:13 2026 : Debug: (2)           &Proxy-To-Originating-Realm := &Called-Station-Id -> 0x6b657930
p4:1044 |     fr-proxy:1413:Thu Oct 15 19:15:58 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
p4:1045 |     fr-proxy:1414:CAUGHT SIGNAL: Aborted
```

3.2.10 base, 20:17:08:

```
x3210:865 | ##### 3210-base isolated 8.singletunnel_originate-disconnect: failed   (preceding 1.basic-auth: failed)
x3210:883 |     fr-home:1761:Thu Oct 15 20:17:09 2026 : Debug: (2)           &Proxy-To-Originating-Realm := &Called-Station-Id -> 0x6b657930
x3210:886 |     fr-proxy:1418:Thu Oct 15 20:16:53 2026 : Error: ASSERT FAILED src/main/process.c[2625]: request->proxy_listener->num_ids_used > 0
x3210:887 |     fr-proxy:1419:CAUGHT SIGNAL: Aborted
```

### After

**Tip patched, isolated test 8, 19:13:34-19:13:35.** The home server sends a Disconnect-Request down the tunnel (from its TLS port 12342 to the proxy's connection), the proxy relays it to the coa server, and the Disconnect-ACK comes back the same way:

```
p4:778 | ##### patched-p4 isolated 8.singletunnel_originate-disconnect: ok   (preceding 1.basic-auth: ok)
p4:783 |     Received Disconnect-ACK Id 64 from 127.0.0.1:12343 to 127.0.0.1:57674 length 20
p4:792 |     fr-home:1649:Thu Oct 15 19:13:34 2026 : Debug: (0) Adding send CoA listener with key key0
p4:796 |     fr-home:1715:Thu Oct 15 19:13:35 2026 : Debug: (2)           &Proxy-To-Originating-Realm := &Called-Station-Id -> 'key0'
p4:800 |     fr-home:1750:Thu Oct 15 19:13:35 2026 : Debug: (2) Sent Disconnect-Request Id 144 from 127.0.0.1:12342 to 127.0.0.1:59973 length 70
p4:803 |     fr-proxy:1432:Thu Oct 15 19:13:35 2026 : Debug: (1) Received Disconnect-Request Id 144 from 127.0.0.1:12342 to 127.0.0.1:59973 length 70
p4:806 |     fr-proxy:1457:Thu Oct 15 19:13:35 2026 : Debug: (1) Sent Disconnect-Request Id 242 from 0.0.0.0:0 to 127.0.0.1:12344 length 131
p4:786 |     fr-coa:948:Thu Oct 15 19:13:35 2026 : Debug: (0) Received Disconnect-Request Id 242 from 127.0.0.1:45652 to 127.0.0.1:12344 length 131
p4:787 |     fr-coa:974:Thu Oct 15 19:13:35 2026 : Debug: (0) Sent Disconnect-ACK Id 242 from 127.0.0.1:12344 to 127.0.0.1:45652 length 165
p4:807 |     fr-proxy:1468:Thu Oct 15 19:13:35 2026 : Debug: (1) Received Disconnect-ACK Id 242 from 127.0.0.1:12344 to 127.0.0.1:45652 length 165
p4:810 |     fr-proxy:1642:			61Thu Oct 15 19:13:35 2026 : Debug: (1) Sent Disconnect-ACK Id 144 from 127.0.0.1:59973 to 127.0.0.1:12342 length 224
p4:801 |     fr-home:1817:Thu Oct 15 19:13:35 2026 : Debug: (2) Received Disconnect-ACK Id 144 from 127.0.0.1:59973 to 127.0.0.1:12342 length 224
```

Recorded chain (detail_test, first patched pass, 19:12:51):

```
p4:449 | 	Packet-Type = Disconnect-ACK
p4:450 | 	User-Name = "TcpSessionKeyDisconnect"
p4:451 | 	Called-Station-Id = "key0"
p4:452 | 	Acct-Session-Id = "default:pre-proxy"
p4:453 | 	Acct-Session-Id = "coa_tls:recv-coa"
p4:454 | 	Acct-Session-Id = "proxy-originate-coa-relay:pre-proxy"
p4:455 | 	Acct-Session-Id = "coa:recv-coa"
p4:456 | 	Acct-Session-Id = "coa:send-coa"
p4:457 | 	Acct-Session-Id = "proxy-originate-coa-relay:post-proxy-disconnect-ack"
p4:458 | 	Acct-Session-Id = "coa_tls:send-coa"
p4:459 | 	Acct-Session-Id = "default:post-proxy-disconnect-ack"
```

3.2.10 patched, 20:12:43-20:12:44:

```
x3210:525 | ##### 3210-patched isolated 8.singletunnel_originate-disconnect: ok   (preceding 1.basic-auth: ok)
x3210:530 |     Received Disconnect-ACK Id 151 from 127.0.0.1:12343 to 127.0.0.1:60418 length 20
x3210:543 |     fr-home:1717:Thu Oct 15 20:12:44 2026 : Debug: (2)           &Proxy-To-Originating-Realm := &Called-Station-Id -> 'key0'
x3210:547 |     fr-home:1752:Thu Oct 15 20:12:44 2026 : Debug: (2) Sent Disconnect-Request Id 66 from 127.0.0.1:12342 to 127.0.0.1:49601 length 71
x3210:550 |     fr-proxy:1434:Thu Oct 15 20:12:44 2026 : Debug: (1) Received Disconnect-Request Id 66 from 127.0.0.1:12342 to 127.0.0.1:49601 length 71
x3210:553 |     fr-proxy:1459:Thu Oct 15 20:12:44 2026 : Debug: (1) Sent Disconnect-Request Id 31 from 0.0.0.0:53932 to 127.0.0.1:12344 length 130
x3210:554 |     fr-proxy:1471:Thu Oct 15 20:12:44 2026 : Debug: (1) Received Disconnect-ACK Id 31 from 127.0.0.1:12344 to 127.0.0.1:53932 length 162
x3210:557 |     fr-proxy:1646:		2c 12 Thu Oct 15 20:12:44 2026 : Debug: (1) Sent Disconnect-ACK Id 66 from 127.0.0.1:49601 to 127.0.0.1:12342 length 225
x3210:548 |     fr-home:1819:Thu Oct 15 20:12:44 2026 : Debug: (2) Received Disconnect-ACK Id 66 from 127.0.0.1:49601 to 127.0.0.1:12342 length 225
```

3.2.8 with the variants, 20:04:21-20:04:22:

```
328-p2:733 | ##### 328-patched-v3c isolated 8.singletunnel_originate-disconnect: ok   (preceding 1.basic-auth: ok)
328-p2:738 |     Received Disconnect-ACK Id 105 from 127.0.0.1:12343 to 127.0.0.1:36777 length 20
328-p2:751 |     fr-home:1676:Thu Oct 15 20:04:22 2026 : Debug: (2)           &Proxy-To-Originating-Realm := &Called-Station-Id -> 'key0'
328-p2:755 |     fr-home:1712:Thu Oct 15 20:04:22 2026 : Debug: (2) Sent Disconnect-Request Id 220 from 127.0.0.1:12342 to 127.0.0.1:43791 length 71
328-p2:759 |     fr-proxy:1376:Thu Oct 15 20:04:22 2026 : Debug: (1) Received Disconnect-Request Id 220 from 127.0.0.1:12342 to 127.0.0.1:43791 length 71
328-p2:762 |     fr-proxy:1401:Thu Oct 15 20:04:22 2026 : Debug: (1) Sent Disconnect-Request Id 21 from 0.0.0.0:32978 to 127.0.0.1:12344 length 131
328-p2:765 |     fr-proxy:1414:Thu Oct 15 20:04:22 2026 : Debug: (1) Received Disconnect-ACK Id 21 from 127.0.0.1:12344 to 127.0.0.1:32978 length 164
328-p2:768 |     fr-proxy:1588:		2Thu Oct 15 20:04:22 2026 : Debug: (1) Sent Disconnect-ACK Id 220 from 127.0.0.1:43791 to 127.0.0.1:12342 length 225
328-p2:757 |     fr-home:1780:Thu Oct 15 20:04:22 2026 : Debug: (2) Received Disconnect-ACK Id 220 from 127.0.0.1:43791 to 127.0.0.1:12342 length 225
```

## 9. The NAS-opened home server gives up after 0.4 s

**Defect.** dual_tcp_accept() creates a home server for every inbound +coa connection with talloc_zero and fills in the address, port, protocol, secret, the coa timers and the virtual server. response_window stays 0, so a reverse request is given up on at the first timer, before the NAS can answer.

**Code (d60e1b69c4).** src/main/listen.c:1533-1543. **Fix.** 0007 (mail patch 6) sets response_window.tv_sec = coa_mrd, the mrd from the coa {} subsection, which is already bounded to 5..60.

**Shown on.** Tip (hub binary), 0007 in and reversed in the same run, same probe NAS. The probe holds a keyed TLS connection and answers a Disconnect only when told to.

### Before

0007 reversed (c2:61), rebuilt, hub restarted. Two Disconnects the NAS does not answer, then one it answers:

```
c2:67 | ##### phase base 2026-10-16T09:41:26.497509735Z  listen.c has response_window line: 0
c2:72 | radclient rc=1 elapsed=0.37 s
c2:77 | (1) Proxying request to home server 127.0.0.1 port 59432 timeout 0.000000
c2:80 | Home server has been unresponsive for 0 seconds, which is less than zombie_period.  Might not be zombie.
c2:87 | radclient rc=1 elapsed=0.37 s
c2:92 | (2) Proxying request to home server 127.0.0.1 port 59432 timeout 0.000000
c2:95 | Marking home server 127.0.0.1 port 59432 as zombie (it has not responded in 0.000000 seconds).
c2:102 | radclient rc=0 elapsed=0.03 s
c2:106 | (4) Proxying request to home server 127.0.0.1 port 59432 timeout 0.000000
c2:109 | (4) Received Disconnect-ACK Id 71 from 127.0.0.1:59432 to 127.0.0.1:2083 length 20
```

The live run on 15 Oct shows the same zero window with hostapd behind radsecproxy (r4:2279, section 5). The NAK there came back in 2 ms, so the zero window was never hit by a real answer, only by a missing one.

### After

0007 in, probe client with idle_timeout = 0 as the documentation says (c2b:1-9). Five Disconnects: silent, silent, answered, silent, answered.

```
c2b:22 | radclient rc=1 elapsed=20.04 s
c2b:35 | radclient rc=1 elapsed=20.05 s
c2b:47 | radclient rc=0 elapsed=0.04 s
c2b:48 | Received Disconnect-ACK Id 85 from 127.0.0.1:3799 to 127.0.0.1:37542 length 20
c2b:54 | (5) Received Disconnect-ACK Id 137 from 127.0.0.1:56226 to 127.0.0.1:2083 length 20
c2b:58 | radclient rc=1 elapsed=20.05 s
c2b:71 | radclient rc=0 elapsed=0.04 s
c2b:78 | (9) Received Disconnect-ACK Id 126 from 127.0.0.1:56226 to 127.0.0.1:2083 length 20
c2b:91 | conn to probe before stop: 1
```

The hub log for the first one (c2, same binary):

```
c2:15 | (11) Proxying request to home server 127.0.0.1 port 54108 timeout 20.000000
c2:10 | radclient rc=1 elapsed=20.08 s
```

Live with hostapd on 16 Oct (p6 pack, 0007 + 0010 binary): the window is 20 s and the ACK arrives in 5 ms, so a NAS that answers is not slowed down.

```
p6:26 |     06:40:35.638341 "(8) Proxying request to home server 10.74.0.81 port 44221 timeout 20.000000"   <- 0007 (was "timeout 0.000000", F5)
p6:27 |     06:40:35.638400 "(8) Sent Disconnect-Request Id 37 from 10.74.0.62:2083 to 10.74.0.81:44221 length 141"
p6:29 |     06:40:35.643370 "(8) Received Disconnect-ACK Id 37 from 10.74.0.81:44221 ..." (5.0 ms), 06:40:35.643571 "Sent Disconnect-ACK Id 201" to radclient; rc=0.
```

## 10. Zombie and dead marking on a NAS-opened connection

**Observed.** Once the server waits (0007), a request the NAS does not answer runs the home server state machine on the zeroed home server from section 9. max_response_timeouts is 0, so the first timeout marks it zombie. zombie_period is 0, so "zombie period is over" is true whenever the current microsecond is past the half second that mark_home_server_zombie() writes into zombie_period_start, and the server is marked dead on that coin flip. ping_check is 0, which is HOME_PING_CHECK_INVALID, not NONE, so neither the ping path nor the revive timer is armed, and log_name is NULL, so the lines read "(null)". A home server marked dead this way stays dead.

Routing is not affected. The keyed connection is found through the key tree, not through the home server state, and the next request still goes down it. What is affected: the log, the state radmin reports, and the home_server.zombie and home_server.dead triggers, which fire for a NAS that was only slow.

**Code (d60e1b69c4).** src/main/process.c:5211-5219 (response_timeouts and the zombie call), 4811-4870 (mark_home_server_zombie), 4602-4647 (ping_home_server: dead once zombie_period has elapsed, revive timer only when ping_check is NONE), 4923-5013 (mark_home_server_dead), src/include/realms.h:42-46 (HOME_PING_CHECK_INVALID = 0). **Fix.** Candidate 0011 (candidate-0011-process-no-zombie-on-reverse-coa.diff, not in the series): leave the zombie accounting out when the proxy listener is a NAS-opened connection, tested with proxy_listener->send_coa, the same test the code uses to freeze such sockets at process.c:2477-2481. Whether it goes into the branch is open.

**Shown on.** Tip (hub binary) with 0007.

### Before

First run, probe client still on the default 30 s idle timeout. After the first silent request: zombie, then dead in the same second, the "PING" lines naming "(null)". The hub log is VM 7804 /root/coa-bench/logs/radiusd-pa-hub-20261016T093651Z.log, lines 1438-1441; the c2 pack grep kept two of them:

```
c2:15 | (11) Proxying request to home server 127.0.0.1 port 54108 timeout 20.000000
c2:19 | Marking home server 127.0.0.1 port 54108 as zombie (it has not responded in 20.000000 seconds).
c2:20 | Marking home server 127.0.0.1 port 54108 as dead.
c2:32 | (13) Proxying request to home server 127.0.0.1 port 54108 timeout 20.000000
```

The second request (c2:32) was still proxied down the connection of a home server marked dead. The rest of that run is the test rig, not the patch: the probe client had the default idle_timeout of 30 s, the hub closed the probe's socket 30 s after the probe's last packet (c2:35), and the third request found no socket (c2:43, c2:48). The c2b run fixed the rig (idle_timeout = 0 on the probe client, c2b:9), and then the same binary marked the home server zombie but not dead, and alive again on the next answer: the microsecond race.

```
c2:35 | Reached idle timeout on socket auth+acct+coa from client (127.0.0.1, 54108) -> (*, 2083, virtual-server=coa-hub)
c2:48 | Failed proxying to home_server (null) as we are unable to find a socket with a free ID
c2b:30 | Marking home server 127.0.0.1 port 56226 as zombie (it has not responded in 20.000000 seconds).
c2b:53 | (5) Marking home server 127.0.0.1 port 56226 alive
c2b:66 | Marking home server 127.0.0.1 port 56226 as zombie (it has not responded in 20.000000 seconds).
c2b:77 | (9) Marking home server 127.0.0.1 port 56226 alive
```

### After (candidate 0011)

Same five-request sequence, same probe client setting. No zombie, dead, alive or PING line in the whole hub log (the one match, c2c:105, is the "zombie_period = 40" line of the configuration dump). Timings unchanged.

```
c2c:23 | +		    && !request->proxy_listener->send_coa
c2c:39 | radclient rc=1 elapsed=20.04 s
c2c:51 | radclient rc=1 elapsed=20.05 s
c2c:63 | radclient rc=0 elapsed=0.04 s
c2c:69 | (4) Received Disconnect-ACK Id 40 from 127.0.0.1:57060 to 127.0.0.1:2083 length 20
c2c:73 | radclient rc=1 elapsed=20.05 s
c2c:85 | radclient rc=0 elapsed=0.04 s
c2c:91 | (7) Received Disconnect-ACK Id 3 from 127.0.0.1:57060 to 127.0.0.1:2083 length 20
c2c:104 | conn to probe before stop: 1
c2c:105 | zombie/dead/PING lines in whole hub log: 1
c2c:108 | 0011 reversed; tree:  4 files changed, 43 insertions(+), 18 deletions(-)
```

## 11. Control runs, 16 Oct

**No-0002 control (ctl).** The patched tree with only 0002 reversed: test 8 fails, the home server logs "Invalid packet code 41 ... IGNORED", and the chain has no post-proxy-disconnect-ack. 0002 restored: test 8 passes. The tree was byte-identical before and after. Test 8 is therefore a regression test for 0002.

```
ctl:4 | WITHOUT 0002  verdict: REGRESSION-PROVEN
ctl:5 |   1.basic-auth: ok   8 (Disconnect): failed
ctl:6 |   'Invalid packet code 41' lines: all logs 1, home 1
ctl:7 |   result lines with default:post-proxy-disconnect-ack: 0
ctl:10 |     fr-home:1812:Fri Oct 16 06:56:02 2026 : Debug: (TLS) Invalid packet code 41 sent from client localhost port 35735 : IGNORED
ctl:13 | WITH 0002 (positive control)  verdict: PASS
ctl:14 |   1.basic-auth: ok   8 (Disconnect): ok   'Invalid packet code 41': 0   chain has default:post-proxy-disconnect-ack: 1
ctl:17 | tree after run vs before: IDENTICAL
```

**Idle timeout, documentation route (ctl).** Listener limit lifetime = 86400 and idle_timeout = 0, client limit idle_timeout = 0, installed 0006 binary (the lab-only 0005 is not reached when lifetime is set). A keyed connection held silent for 150 s, no keepalive, stayed up, and a Disconnect for its key was routed down it afterwards.

```
ctl:21 | config under test: 2083 listener limit lifetime = 86400, idle_timeout = 0; client localprobe limit idle_timeout = 0; client twin unchanged
ctl:25 | key attach (4LOCALPROBE:ZZ): attached
ctl:26 | silent hold 150 s, probe port 59508: YES-150-s   ('Reached idle timeout' naming the probe port: 0)
ctl:27 |   samples with the probe connection ESTABLISHED: 6 of 6
ctl:28 | injection: route=ROUTED-to-probe-port-59508   probe socket received: Disconnect-Request-received   radclient: Received-Disconnect-ACK
```

**402 by policy, 0010 dropped (pa).** 0010 reversed from the hub tree (pa:2-4, MISSING_ATTRIBUTE count 0), rebuilt, and the recv-coa policy from the example site installed (pa:7-18). A Disconnect without Operator-Name is rejected by the policy with Error-Cause Missing-Attribute; an Operator-Name nobody attached gets the server's own 502; the documented policy routes a known key and the ACK comes back through.

```
pa:40 | Received Disconnect-NAK Id 200 from 127.0.0.1:3799 to 127.0.0.1:54618 length 26
pa:41 | 	Error-Cause = Missing-Attribute
pa:44 | (0)         &Error-Cause := Missing-Attribute
pa:59 | Received Disconnect-NAK Id 74 from 127.0.0.1:3799 to 127.0.0.1:48843 length 26
pa:60 | 	Error-Cause = Proxy-Request-Not-Routable
pa:82 | Received Disconnect-ACK Id 107 from 127.0.0.1:3799 to 127.0.0.1:48336 length 20
pa:86 | (3) Proxying request to home server 127.0.0.1 port 53692 timeout 20.000000
pa:88 | (3) Received Disconnect-ACK Id 149 from 127.0.0.1:53692 to 127.0.0.1:2083 length 20
```

The earlier form, 402 in C (0010), is in the p6b pack for the record. It was dropped because the draft and RFC 8559 give 502 for a request the server cannot route, and a server-side policy can say 402 without changing the forward CoA path.

**Assembled branch (ser).** The ten mail patches applied with git am on a fresh clone of d60e1b69c4, CFLAGS += -DWITH_COA_TUNNEL, make clean, then one build per commit with rebase --exec. Every commit builds, no warnings, no errors. The suite at the tip: 8/8, no ASSERT, no CAUGHT.

```
ser:37 | 37d0eb9 rc=0 warnings=0 errors=0 cc=185 22s  move Originating-Realm attributes off of 1194/1195
ser:38 | f374d71 rc=0 warnings=0 errors=0 cc=1 1s  accept Disconnect-ACK/NAK on reverse CoA connections
ser:39 | 6ca0322 rc=0 warnings=0 errors=0 cc=1 2s  move num_ids_used++ next to count++
ser:40 | cdf7e31 rc=0 warnings=0 errors=0 cc=1 1s  parse the coa subsection, not the listen section
ser:41 | d5eeffb rc=0 warnings=0 errors=0 cc=1 2s  free the reverse CoA key tree safely on exit
ser:42 | 444f37a rc=0 warnings=0 errors=0 cc=1 1s  wait for the NAS on reverse CoA connections
ser:43 | 277ea22 rc=0 warnings=0 errors=0 cc=0 1s  fix the radsec tests so that they actually run
ser:44 | 0e8fdff rc=0 warnings=0 errors=0 cc=0 0s  add a reverse CoA Disconnect test
ser:45 | ced8a55 rc=0 warnings=0 errors=0 cc=0 0s  document reverse CoA, and add an example site
ser:46 | 3beac79 rc=0 warnings=0 errors=0 cc=0 1s  notes and evidence for the reverse CoA fixes (not for merge)
ser:53 | ##### series-20261016T095508Z 1.basic-auth: ok
ser:60 | ##### series-20261016T095508Z 8.singletunnel_originate-disconnect: ok
```

The first pass of the same tree without the flag (ser:18-27) also built, which only says the patches compile with the tunnel code out as well.

## 13. Protocol-Error dropped on the inbound connection

**Defect.** dual_tls_recv() accepted CoA and Disconnect replies on a +coa connection (after commit 2) but not Protocol-Error (RFC 7930), which the NAS may answer with. The reply was logged as an invalid packet code and the request waited out mrd.

**Code (d60e1b69c4).** src/main/tls_listen.c:919-927. **Fix.** Commit 12 adds the case label.

**Shown on.** Tip (hub), the probe answering every Disconnect with Protocol-Error (Original-Packet-Code 40, Error-Cause 404).

```
b13:7 | radclient rc=1 elapsed=20.05 s
b13:15 | (TLS) Invalid packet code 52 sent from client localprobe port 32988 : IGNORED
b13:45 | radclient rc=1 elapsed=0.04 s
b13:53 | (1) Received Protocol-Error Id 20 from 127.0.0.1:60374 to 127.0.0.1:2083 length 51
b13:55 | (1) WARNING: Client localhost does not support Protocol-Error - rewriting to Disconnect-NAK
```

## 14. One key per connection

**Defect.** A connection held one key, attached once (`!listener->key`), and listen_coa_add() asserted on a second. The Status-Server realm update stored the leading '+' in the key and looked the '-' form up on delete, so neither matched anything. listen_coa_delete() held the key mutex while the hash delete freed the entry, whose destructor takes the same mutex: a deadlock, unreachable only because delete never matched. draft-ietf-radext-reverse-coa section 6 requires many realms per connection.

**Code (d60e1b69c4).** src/main/listen.c:5114-5185 (add), 5294-5310 (delete), 5313-5335 (Status-Server update); src/main/tls_listen.c:1065-1073. **Fix.** Commit 13: a key count per connection, idempotent add, `max_keys` in the coa section (default 4096, bounded 1..65536), signs stripped, the entry freed outside the mutex, the first key kept for `%{listen:Originating-Realm-Key}`. Commit 14: a leading '-' in Originating-Realm-Key deletes the key from policy.

**Shown on.** Tip (hub). One probe connection authenticating three times with three Operator-Names, then Disconnects by each key, Status-Server with a '-' and a '+' value, a policy delete, and a cap of 2.

```
b13:70 | (2) Adding send CoA listener with key 4MULTI:AA
b13:71 | (3) Adding send CoA listener with key 4MULTI:BB
b13:72 | (4) Adding send CoA listener with key 4MULTI:CC
b13:76 | Received Disconnect-ACK Id 222 from 127.0.0.1:3799 to 127.0.0.1:39329 length 20
b13:86 | Received Disconnect-ACK Id 194 from 127.0.0.1:3799 to 127.0.0.1:33867 length 20
b13:101 | 	Error-Cause = Proxy-Request-Not-Routable
b13:109 | Received Disconnect-ACK Id 68 from 127.0.0.1:3799 to 127.0.0.1:47486 length 20
b13:123 | Received Disconnect-ACK Id 32 from 127.0.0.1:3799 to 127.0.0.1:39215 length 20
b13:133 | (12) Deleting send CoA listener key 4MULTI:CC
b13:138 | 	Error-Cause = Proxy-Request-Not-Routable
b13:146 | Received Disconnect-ACK Id 225 from 127.0.0.1:3799 to 127.0.0.1:59542 length 20
b13:157 | Adding lines for AA in log: 1
b13:185 | 	Error-Cause = Proxy-Request-Not-Routable
b13:199 | Ignoring key 4CAP:CC from client localprobe: the connection already has 2 keys
b13:205 | 	Error-Cause = Proxy-Request-Not-Routable
b13:213 | Received Disconnect-ACK Id 168 from 127.0.0.1:3799 to 127.0.0.1:38614 length 20
```

In order: BB and AA route (76, 86); Status-Server "-4MULTI:BB" then BB gets 502 (101) while CC still routes (109); Status-Server "+4MULTI:DD" then DD routes (123); an Access-Request with Operator-Name "-4MULTI:CC" deletes CC (133) and CC gets 502 (138) while AA still routes (146); a second authentication with AA attaches nothing new (157); after the probe closes, AA gets 502 (185); with `max_keys = 2` the third key is refused (199), gets 502 (205), and the first still routes (213). The refusal is logged twice per authentication; not chased.

## 15. Per-client flag

**Gap.** draft section 4: "The server has a similar per-client flag." The listener type was the only switch.

**Fix.** Commit 15: `reverse_coa = yes|no` in the client block (clients.h, client.c), default yes; the key attach in tls_listen.c and the Status-Server update in listen.c are gated on it. Parsed values appear in the configuration dump of every client ("reverse_coa = yes"). Not benched beyond parsing: the gate is the same test on both paths.

## 16. The routing fallback that never proxied

**Defect.** When the first Proxy-To-Originating-Realm did not match, request_will_proxy() walked every control attribute, compared whatever each held as a string, and returned "not proxied" even when it found a connection. insert_into_proxy_hash() and request_coa_originate() looked at the first attribute only.

**Code (d60e1b69c4).** src/main/process.c:3936-3953, 2748-2769, 5328-5340. **Fix.** Commit 16: each site walks the routing attributes by number, in the order policy set them, and proceeds on the first match. Policy can name the session key first and the realm after it.

**Shown on.** Tip (hub), the originate policy setting `sid:<Acct-Session-Id>` first and Operator-Name second; the probe holds keys 4ORD:AA and sid:S1.

```
b16:24 | (2) Found reverse CoA connection for sid:S1
b16:32 | (3) Found reverse CoA connection for 4ORD:AA
b16:37 | (4) Deleting send CoA listener key sid:S1
b16:43 | (5) Found reverse CoA connection for 4ORD:AA
b16:50 | 	Error-Cause = Proxy-Request-Not-Routable
```

A request for session S1 follows the session key (24); one for S2, which has no key, falls back to the realm (32); after the session key is deleted, S1 falls back too (43); unknown realm and unknown session: 502 (50).

## 17. 505 when every connection is full

**Defect.** listen_coa_find() returned the same -1 for "no such key" and "key known, every connection has 256 requests in flight", and both became 502.

**Fix.** Commit 17: -2 for the second case; request_will_proxy() answers the NAK with Error-Cause Proxy-Processing-Error (505) itself when every key was busy.

**Shown on.** Tip (hub), 300 Disconnects fired at once for a probe which never answers.

```
b16:73 | after 4 s: busy lines 44, Error-Cause 505 sent 44, Disconnect-Requests sent down the tunnel 256
b16:74 | (264) WARNING: Every reverse CoA connection is busy
b16:75 | (264)   Error-Cause = Proxy-Processing-Error
b16:77 | radclient results: 44 x 505, 256 x 502, 0 x no reply, 0 x ACK
```

256 went down the connection and got 502 at mrd, as the NAS stayed silent; the other 44 got 505 at once.

## 18. Originated UDP CoA without Message-Authenticator

**Defect.** request_coa_originate() built the packet without Message-Authenticator. A client in Blast RADIUS auto mode, which the proxy's localhost client enters after the first Access-Request with one, then drops the CoA as insecure. The harness (commit 7) worked around it with `require_message_authenticator = no`.

**Fix.** Commit 18 adds the attribute before encoding and removes the workaround.

**Shown on.** Tip (suite): 8/8 with the workaround gone, the home server's UDP CoA carrying the attribute (b16 run 1, section D: "Sent CoA-Request Id 38 ... Message-Authenticator = 0x00").

## 19. Originated CoA retransmitted over a stream

**Defect.** coa_retransmit() sent the packet again at every timer regardless of transport; radiusdtls-bis section 3.8.2 says the stream carries it once.

**Fix.** Commit 20 returns before the resend when the home server is TCP; the first send is elsewhere (process.c:5606) and the timers still fail the request at mrc or mrd. Shown by the suite staying 8/8 (b24:50-57); no bench isolates the second send.

## 20. Dynamic home servers and CoA

**Defect.** A home server added at run time (NAPTR, radmin) was refused a recv_coa section ("Dynamic home_server ... cannot receive CoA requests"), and Home-Server-Name, the only way to reach a dynamic home server since they cannot be pooled, looked a home server up as auth, acct or auth+acct, never as one which also takes CoA.

**Code (d60e1b69c4).** src/main/realms.c:3845-3851, src/main/process.c:3919-3932. **Fix.** Commits 21 and 24.

**Shown on.** Tip (suite proxy), the suite's TLS home server moved into the dynamic directory as `tlsdyn` with its recv_coa section, the proxy routing with `Home-Server-Name := "tlsdyn"`, tests 1 and 5 in that order.

```
b26:35 | Configuring radiusd coa ->  Starting coa server... failed
b26:36 | Fri Oct 16 12:32:27 2026 : Error: Failed reading home_server from .../home_servers_dyn/tlsdyn - Dynamic home_server 'tlsdyn' cannot receive CoA requests
b26:12 | RADSEC-TEST 1.basic-auth.request.test... ok
b26:13 | RADSEC-TEST 5.singletunnel_proxy-coa.request.test... ok
b26:27 | 1450: (1) Received CoA-Request Id 22 from 127.0.0.1:12342 to 127.0.0.1:45183 length 72
b26:29 | 1765: (1) Sent CoA-Request Id 22 from 127.0.0.1:12342 to 127.0.0.1:45183 length 72
b26:30 | 1826: (1) Received CoA-ACK Id 22 from 127.0.0.1:45183 to 127.0.0.1:12342 length 219
b26:32 | Received CoA-ACK Id 66 from 127.0.0.1:12343 to 127.0.0.1:43322 length 241
```

Before (realms.c from the parent of commit 21): no server starts (35-36). After: the home server sends the CoA down the connection the proxy opened to it (29), the proxy receives it on that dynamic home server's connection (27), and the ACK comes back (30, 32). The earlier attempts of this test are in the b23 and b25 packs: a standalone home server file cannot use `${certdir}`, the dynamic directory is read by every server which shares proxy.conf, and test 5 needs test 1 first to open the connection.

## 21. Connection back-off

**Defect.** After a failed TCP or TLS connection, new connections to that home server were blocked for a fixed `connect_fail_interval`, 300 s by default and never less than 30. radiusdtls-bis section 3.8.1 requires an exponential back-off with a lower bound.

**Code (d60e1b69c4).** src/main/listen.c:4041-4056, src/main/realms.c:3184-3190. **Fix.** Commit 22: one second after the first failure, doubling with a quarter of jitter, capped at connect_fail_interval; a reply from the home server resets the count.

**Shown on.** Tip (suite proxy), its TLS home server killed, one Access-Request per second for 36 s. Seconds from the start of the loop:

```
b22:9 |    0s  Error: (TLS) Failed opening connection on proxy socket 'proxy (0.0.0.0, 0) -> home_server (127.0.0.1, 0)'
b22:16 |    0s  Error: (TLS) Failed opening connection on proxy socket ...
b22:17 |    1s  Error: (TLS) Failed opening connection on proxy socket ...
b22:18 |    3s  Error: (TLS) Failed opening connection on proxy socket ...
b22:19 |    8s  Error: (TLS) Failed opening connection on proxy socket ...
b22:20 |   17s  Error: (TLS) Failed opening connection on proxy socket ...
b22:21 |   35s  Error: (TLS) Failed opening connection on proxy socket ...
```

Before: one attempt (9), then nothing for the rest of the loop. After: six attempts with the doubling and jitter visible.

## 22. The test which passed forever

**Defect.** runtest.sh copies `ok` or `fail` into the test's result directory and reads the verdict from there, but never empties the directory. A test which passed once kept its `ok`, and a later failure was reported as ok. The suite's own clean target empties the directories, so full runs through it were valid; single-test runs after a passing run were not.

**Code.** src/tests/radsec/runtest.sh, the mkdir before the copy. **Fix.** Commit 23 recreates the directory on every run.

**Shown on.** Tip: test 1 run with servers up, then with no server.

```
b24:9 | RADSEC-TEST 1.basic-auth.request.test... ok
b24:10 | RADSEC-TEST 1.basic-auth.request.test... failed
```

## 23. Also observed, not fixed

### F7: util.c:568 assert in the home server

**What.** When the home server's detail reader originates a UDP CoA and gets no answer, _request_free() asserts !request->in_proxy_hash.
In part 4 it was seen on base only (tests 2 and 4, proxy already dead); in part 3 also on the patched tree, where the proxy had dropped the CoA (below); not seen on 3.2.8.

**Code (d60e1b69c4).** src/main/util.c:568. **Status.** Recorded, not fixed.

```
p4:221 | 568: 	rad_assert(!request->in_proxy_hash);
```

Tip base, isolated test 2, 19:14:10:

```
p4:888 |     fr-home:1787:Thu Oct 15 19:14:10 2026 : Debug: (2) Sent CoA-Request Id 246 from 0.0.0.0:0 to 127.0.0.1:12341 length 95
p4:889 |     fr-home:1797:Thu Oct 15 19:14:10 2026 : Error: ASSERT FAILED src/main/util.c[568]: !request->in_proxy_hash
p4:890 |     fr-home:1798:CAUGHT SIGNAL: Aborted
p4:891 |     fr-proxy:1413:Thu Oct 15 19:13:54 2026 : Error: ASSERT FAILED src/main/process.c[2675]: request->proxy_listener->num_ids_used > 0
p4:892 |     fr-proxy:1414:CAUGHT SIGNAL: Aborted
```

Tip patched, harness v1, isolated test 2, 19:04:47:

```
p3:454 |     fr-home:1740:Thu Oct 15 19:04:47 2026 : Debug: (2) Sent CoA-Request Id 183 from 0.0.0.0:0 to 127.0.0.1:12341 length 95
p3:455 |     fr-home:1750:Thu Oct 15 19:04:47 2026 : Error: ASSERT FAILED src/main/util.c[568]: !request->in_proxy_hash
p3:456 |     fr-home:1751:CAUGHT SIGNAL: Aborted
p3:457 |     fr-proxy:1412:Thu Oct 15 19:04:47 2026 : Error: Receive - Insecure packet from host 127.0.0.1:  Packet does not contain required Message-Authenticator attri
```

3.2.10 base, full run, 20:13:03:

```
x3210:587 | Thu Oct 15 20:13:03 2026 : Error: ASSERT FAILED src/main/util.c[568]: !request->in_proxy_hash
x3210:588 | CAUGHT SIGNAL: Aborted
x3210:893 |       9 ASSERT FAILED src/main/process.c[2625]: request->proxy_listener->num_ids_used > 0
x3210:894 |       4 ASSERT FAILED src/main/util.c[568]: !request->in_proxy_hash
x3210:895 | --- CAUGHT count: 13 logs
```

### Originated UDP CoA carries no Message-Authenticator

**What.** In 3.2.x the CoA that the home server originates over UDP carries no Message-Authenticator; after test 1, Blast-RADIUS auto mode makes the proxy's localhost client require one, and the proxy drops the CoA.
0008 works around this in test config only (the CoA listener gets its own localhost client with require_message_authenticator = no). **Status.** Not fixed in server code.

Tip, harness v1 (proxy log lines 1137-1141 and 1412):

```
p3:183 | 1137:Thu Oct 15 19:00:58 2026 : Error: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
p3:184 | 1138:Thu Oct 15 19:00:58 2026 : Error: BlastRADIUS check: Received packet with Message-Authenticator.
p3:185 | 1139:Thu Oct 15 19:00:58 2026 : Error: Setting "require_message_authenticator = true" for client localhost
p3:186 | 1140:Thu Oct 15 19:00:58 2026 : Error: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
p3:187 | 1141:Thu Oct 15 19:00:58 2026 : Error: It looks like the client has been updated to protect from the BlastRADIUS attack.
p3:457 |     fr-proxy:1412:Thu Oct 15 19:04:47 2026 : Error: Receive - Insecure packet from host 127.0.0.1:  Packet does not contain required Message-Authenticator attri
```

With 0008 v2, no part-4 server log has the line:

```
p4:1105 | === Insecure-packet lines in all part-4 server logs
p4:1106 | none
```
