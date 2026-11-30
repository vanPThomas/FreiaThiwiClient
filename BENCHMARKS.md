# Performance benchmarks — Freia Thiwi v0.6.0

This report documents the companion server performance. The graphical client has not been separately benchmarked. The [server repository](https://github.com/vanPThomas/FreiaThiwi) is the canonical home of server performance results.

## Benchmark highlights — v0.6.0

| Sustained single-room workload | Hazuki (2009) | Celeron-chan (~2000) |
|---|---:|---:|
| Active clients / duration | 20 / 10 min | 20 / 10 min |
| Verified deliveries (including sender echoes) | 240,000 | 240,000 |
| Delivery errors | 0 | 0 |
| Average server CPU during messaging | 2.89% | ~15.23% |
| Peak sampled server RSS | 11.38 MiB | 9.91 MiB |
| Median / p95 peer latency | 9.39 / 14.83 ms | 16.01 / 23.67 ms |

Both machines passed the same requested workload, including one reconnect round per client before messaging. The legacy machine ran the normal server natively, with no source changes or reduced cryptographic work factors. These are workload-specific LAN results, not minimum hardware requirements or a security audit. CPU measurement methods and operating environments differ; see the detailed methodology below.

The subsequent Yuriko campaign (30 November 2026) verified **12,918,400 delivery copies across nine runs** on a 2009 Core 2 Quad desktop. With its mechanical HDD, the highest tested responsive single-room workload was 50 active users (2,500 offered deliveries/s, p95 41.40 ms). A RAM-backed SQLite diagnostic run with 200 users approached 60,000 deliveries/s at 12.66 ms p95, with one planned original send omitted but every actual delivery verified. At 80,000 offered deliveries/s, one core saturated and observed throughput was about 70,000/s. The RAM-backed results do not demonstrate durable storage performance; see the Yuriko section for failures, methodology and limitations.

## Hazuki — Dell Inspiron 1545 (2009)

Freia Thiwi is designed to make self-hosted messaging practical on modest hardware. This benchmark records the actual resource use of the full server release, not a reduced test build.

> **154 KiB server executable · 20 active users · 240,000 verified deliveries in 10 minutes · 2.89% average server CPU · 11.38 MiB peak RSS · 14.83 ms p95 peer latency.**

On **26 November 2026 (UTC)**, the unmodified server release `v0.6.0` (commit `c1959c5`) was compiled natively and tested on Hazuki, a 2009 Dell Inspiron 1545. The initial manual test used two external graphical clients; subsequent automated runs used 50 and 20 simulated clients, respectively. All exercised the normal server and SQLite implementation. No compatibility patches or reduced-feature build were used. All resource measurements in this report refer to the server, not the graphical client.

### Test hardware and software

| Component | Configuration |
|---|---|
| System | Dell Inspiron 1545 (2009; 17 years old at test time), BIOS A07 (2009-05-13) |
| CPU | Intel Celeron 900 (Penryn), 2.20 GHz maximum, 1 core / 1 thread, x86-64 |
| CPU cache | 32 KiB L1 instruction + 32 KiB L1 data, 1 MiB L2 |
| Instruction support | No AES-NI or AVX; AES is executed without dedicated AES hardware instructions |
| RAM | 4 GB DDR2-800 (2 × 2 GB); 3.8 GiB usable, 2 GiB swap configured |
| Storage | Hitachi HTS54503-series mechanical SATA HDD, 320 GB nominal (298.1 GiB reported) |
| OS / kernel | Ubuntu 24.04.5 LTS; Linux `6.8.0-139-generic` (manual test), `6.8.0-151-generic` (automated tests) |
| Build tools | GCC/G++ 13.3.0; CMake 3.28.3; Release build, `-j1` |
| Libraries | OpenSSL 3.0.13; SQLite 3.45.1 |
| Server executable | 154 KiB (rounded `ls -lh` output); 64-bit ELF PIE, dynamically linked, not stripped |

The machine had about 538 MiB of system memory in use before server startup, 3.3 GiB available, and no swap in use. The executable size does not include dynamically linked libraries or the database.

### Server memory and CPU measurements

| Workload | RSS | PSS | Private memory (USS) | CPU usage |
|---|---:|---:|---:|---|
| Idle, no clients | 9,240 KiB (9.02 MiB) | 3,079 KiB (3.01 MiB) | 1,412 KiB (1.38 MiB) | 0.0% in 10 `top` samples |
| Two authenticated clients | 9,708 KiB (9.48 MiB) | — | — | 0.0% lifetime average (`ps`) |
| One room, two clients, after exchanging messages | 9,712 KiB (9.48 MiB) | 3,264 KiB (3.19 MiB) | 1,564 KiB (1.53 MiB) | 0.1% lifetime average (`ps`) |
| 20-second manual busy-traffic test, two clients | 9,600 KiB (9.38 MiB) | — | — | **0.10% average; 1.00% highest one-second sample** (`pidstat`) |

The first three stages reported one server thread. Process swap was zero in both `smaps_rollup` snapshots. Between the idle and post-messaging snapshots, RSS increased by only 472 KiB, PSS by 185 KiB and private memory by 152 KiB. RSS includes shared library pages; PSS apportions shared pages across processes, and USS here is the sum of `Private_Clean` and `Private_Dirty`. A dash indicates a metric not measured at that stage.

### 20-second manual messaging test

Two authenticated clients exchanged repeated encrypted messages in the same room while the server process was sampled once per second (`pidstat -u -r -d -p <PID> 1 20`). The server processes transport encryption, room-specific delivery and SQLite writes of encrypted room-message bodies; room-content encryption and decryption take place on the clients.

| Metric | Observed result |
|---|---:|
| Average CPU (userspace + kernel) | **0.10%** (0.05% + 0.05%) |
| Highest one-second CPU sample | 1.00% |
| CPU samples reported as 0.00% | 18 of 20 |
| CPU scheduling wait | 0.00% average |
| RSS (minimum / maximum / average) | 9,600 / 9,600 / 9,600 KiB |
| Observed RSS growth | 0 KiB |
| Virtual memory (VSZ) | 13,832 KiB throughout |
| Minor / major page faults | 0.10 / 0.00 per second on average |
| Average process-attributed disk writes | 17.99 KiB/s |
| Highest one-second disk-write sample | 48 KiB/s |
| Approximate process-attributed writes | 360 KiB over the test |
| Process-attributed disk reads | 0 KiB/s |
| Reported process I/O delay | 0 (as reported by `pidstat`) |

### Automated stress tests — 26 November 2026

A private, headless C++ stress tester (`FreiaThiwiStressTest v0.1.0`) ran on a separate LAN workstation (Marilyn), using independent TCP connections, the real encrypted protocol, synthetic accounts and password-protected room membership. It verified decrypted message contents, delivery counts and room membership. The server ran on Hazuki with Linux `6.8.0-151-generic` for these runs. The tool is internal, not a public release or part of the server/client dependencies.

Both workloads used a single room, 256-byte message bodies and one submitted message per second per simulated user. Each submission is delivered to every room member, including its sender.

| Metric | Sustained benchmark | Heavy broadcast benchmark |
|---|---:|---:|
| Concurrent clients | **20** | **50** |
| Active send phase | 600 s | 60 s |
| Submitted messages | 12,000/12,000 | 3,000/3,000 |
| Verified peer deliveries | 228,000/228,000 | 147,000/147,000 |
| Verified sender echoes | 12,000/12,000 | 3,000/3,000 |
| Total verified deliveries | **240,000** | **150,000** |
| Achieved submitted messages/s | 20 | 50 |
| Requested outgoing deliveries/s (including echoes) | 400 | 2,500 |
| Average server CPU during send phase | **2.89%** | 15.45% |
| Highest sampled server CPU during send phase | 4.00% | 29.00% |
| Peak sampled RSS | **11,648 KiB (11.38 MiB)** | 11,264 KiB (11.00 MiB) |
| Mean peer latency | 10.01 ms | 697.08 ms |
| Median peer latency | 9.39 ms | 13.21 ms |
| p95 peer latency | **14.83 ms** | 3,672.27 ms |
| p99 peer latency | 33.89 ms | 4,756.26 ms |
| Maximum peer latency | 114.63 ms | 5,042.82 ms |
| Final delivery drain | 0.30 s | 1.98 s |
| Setup time | 14.428 s | 22.343 s |
| Completed reconnect/login rounds per client | 1 | 0 |
| Missing, duplicate, invalid or wrong-room deliveries | 0 | 0 |
| Protocol errors, unexpected disconnects or failed sends | 0 | 0 |

Both runs passed the tester's delivery-integrity checks. The 20-user run additionally completed a reconnect/login round for all 20 clients before messaging (40 TCP handshakes and room create/connect operations in total). The 50-user run exposed multi-second tail latency and transient backlogs; its delivery-integrity pass is **not** a low-latency capacity claim.

#### Sustained 20-user benchmark: resource details

| Measurement | Result |
|---|---:|
| Setup time (including reconnect/login round) | 14.428 s |
| Highest sampled CPU during setup | 91% |
| CPU during send phase (userspace / kernel) | 1.16% / 1.73% average |
| CPU during send phase (minimum / maximum) | 2% / 4% |
| RSS during send phase (minimum / average / maximum) | 11,264 / 11,546 / 11,648 KiB |
| RSS growth during send phase | 384 KiB |
| RSS plateau | 11,648 KiB for the final 430 one-second samples (~7 min 10 s) |
| Average / peak process-attributed writes | 370.51 / 604 KiB/s |
| Approximate process-attributed writes | 217 MiB over 600 s |
| Major page faults / process-attributed disk reads | 0 / 0 KiB/s |
| Reported process I/O delay | 0 in all traffic samples |
| System swap usage / swap-in / swap-out | 0 throughout recorded `vmstat` samples |
| System-wide I/O wait (`vmstat`, entire recorded window) | 14.61% average; 36% highest sample |
| Maximum outstanding delivery copies at traffic sample points | 40 |
| Sender echo latency (p95 / maximum) | 52.54 / 135.63 ms |

#### Setup and authentication timing

These are end-to-end times measured by the tester. Setup operations were sequential, not a simultaneous login burst.

| Operation | 20-user mean / p95 | 50-user mean / p95 |
|---|---:|---:|
| TCP connection and handshake | 2.34 / 3.70 ms | 1.27 / 1.37 ms |
| Account creation | 49.57 / 54.70 ms | 81.72 / 88.82 ms |
| Account login | 41.72 / 42.32 ms | Not tested |
| Room creation or connection | 282.87 / 289.11 ms | 304.84 / 303.06 ms |

#### Heavy 50-user benchmark: resource details

| Measurement | Result |
|---|---:|
| Highest sampled CPU during setup | 86% |
| CPU during send phase (userspace / kernel) | 5.15% / 10.30% average |
| Average / peak process-attributed writes | 893.17 / 1,628 KiB/s |
| Major page faults / process-attributed disk reads | 0 / 0 KiB/s |
| Reported process I/O delay | 0 in all traffic samples |

The 50-user run built a backlog during the first eight seconds, caught up by approximately 16 seconds, and experienced another backlog near the end. All expected deliveries were verified after the drain period. Blocking socket operations, synchronous database transactions, network behavior and load-generator scheduling are possible contributors; the measurements do not establish a root cause.

### Measurement methodology and limitations

The 20-user run followed the 50-user run on the same recorded server PID and started at 11 MiB RSS, so it is a warm-process measurement rather than an independent fresh-start baseline. CPU/RSS and process I/O figures for each send phase are calculated from the 600 or 60 one-second `pidstat` samples ending after the recorded traffic start through the traffic end (setup and drain excluded). The timestamps appear aligned; clock synchronization was not independently verified. System-wide `vmstat` was recorded without timestamps, so its I/O-wait figures cover the entire recording (excluding the initial since-boot report), not an exactly aligned traffic-only interval. Process-attributed writes are not necessarily physical disk writes or final database size.

The server process remained observable in `pidstat` for eight seconds after the 20-user send phase, with the final samples at 0% CPU and unchanged RSS. Subsequent process-memory snapshots were unavailable because the server was no longer running; the manner of shutdown was not recorded. No process PSS/USS measurement is claimed for the automated tests.

Latency is measured end-to-end by the load generator, not solely within the server. CPU maxima are sampled interval averages, not instantaneous peaks. The results characterize these specific LAN workloads; they are not a security audit, maximum supported user count, guarantee of long-term memory stability or a benchmark of the graphical client's resource consumption.

### Reproducing the workload

Build the server from the release tag on Linux, using its normal dependencies:

```bash
git checkout v0.6.0
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j1
server="$PWD/bin/freia-thiwi"
mkdir -p "$HOME/freia-benchmark-v060"
cd "$HOME/freia-benchmark-v060"
"$server"
```

With one server instance running, use a separate terminal on the server host:

```bash
pid=$(pgrep -x freia-thiwi)
ps -p "$pid" -o pid,pcpu,pmem,rss,vsz,nlwp,etime
cat "/proc/$pid/smaps_rollup"
top -b -d 1 -n 10 -p "$pid"
pidstat -u -r -d -p "$pid" 1 20
```

`pidstat` is provided by the `sysstat` package. Use a dedicated test database and test accounts. Record the idle baseline first, then connect two clients from another machine, authenticate both, create/join a room, and exchange messages during the 20-second sampling window.

For the automated runs, the internal tester used `--clients 20 --rooms 1 --rate 1 --duration 600 --message-size 256 --reconnect-rounds 1` and `--clients 50 --rooms 1 --rate 1 --duration 60 --message-size 256`, respectively. Monitor the server using `pidstat -u -r -d -p "$pid" 1` and `vmstat -w 1` while generating the workload from a separate machine. For future measurements, use synchronized clocks and timestamped `vmstat` output (e.g. `vmstat -w -t 1`). Keep synthetic records in a disposable database. The internal tool is not distributed with either public repository; the parameters document the workload rather than provide a publicly runnable automated test. A compatible load generator can reproduce the traffic pattern.

### Interpretation and next steps

The sustained 20-user run met the proposed targets for delivery integrity, CPU, RSS and peer latency. Across both automated runs, 15,000 submissions resulted in 390,000 verified deliveries (including sender echoes), with no missing, duplicate or invalid deliveries.

The manual two-client workload did not record message counts, exact sizes, traffic rate or delivery latency. The automated workloads provide controlled message rates and verified deliveries, but the 50-user result shows that tail latency can become unacceptable even with complete delivery. Further testing should investigate the source of intermittent delays and include longer runs, multiple rooms, cold-start comparisons and concurrent authentication under traffic.

Freia Thiwi targets small, independently hosted groups, rather than a city-scale centralized service. These results demonstrate practical performance on the tested 2009 laptop. They do not establish universal minimum requirements. The subsequent Celeron-chan experiment, described below, extends these measured results to a native 32-bit pre-SSE2 system from approximately 2000.

## Celeron-chan — native 32-bit server benchmark (circa 2000)

**Status (29 November 2026): native build, functional testing and all four automated benchmarks passed.**

> **651 MHz single-core CPU · 384 MiB installed RAM · 155.4 KiB executable · 20 active users · 240,000 verified deliveries in 10 minutes · ~15.23% average server CPU · 9.91 MiB peak sampled RSS · 23.67 ms p95 peer latency.**

Celeron-chan is a physical desktop from approximately 2000, retained as a retro CD player and experimental test bed. The normal v0.6.0 server was compiled and executed natively on its original processor, without source changes, reduced functionality or reduced cryptographic work factors. This establishes compatibility with this specific pre-SSE2 system, not a universal minimum hardware requirement.

### Test hardware and software

| Component | Configuration |
|---|---|
| System | Desktop PC from around 2000; approximately 26 years old at test time |
| CPU | Intel Pentium III (Coppermine), as reported by Linux; 651.459 MHz, 1 core / 1 thread; historically known as Celeron-chan |
| CPU identification | Family 6, model 8, stepping 6; 256 KiB reported cache; exact retail CPU model not independently confirmed |
| Architecture | 32-bit x86 (`i686`); MMX and SSE; no SSE2, AVX or AES-NI |
| RAM | 384 MiB installed; 367 MiB reported usable by Linux |
| Storage | Separate 200 GB nominal mechanical HDD (186.31 GiB); ext3 filesystem of approximately 4 GiB; original Windows XP disk retained separately |
| OS / kernel | Tiny Core Linux CorePlus 17.1 (x86); Linux `6.18.35-tinycore`, built 19 June 2026 |
| Desktop | Xvesa / FLWM, running during server tests |
| Swap | 80 MiB zram (priority -2) + 1,024 MiB HDD swap file (priority -3); 1,104 MiB configured |
| Network | Wired Ethernet; OpenSSH remote administration; external load generator on Marilyn |
| Build tools | GCC/G++ 15.2.0; GNU Make 4.4.1; CMake 3.31.5 |
| Libraries | OpenSSL 3.5.9 development headers/pkg-config; `openssl version` reported 3.5.2 runtime; SQLite 3.45.2 development version |
| Build configuration | Native Release, `-march=pentium3`, `-j1` |
| Native build time | **160.71 s** wall time (153.47 s user, 5.21 s system) |
| Server executable | 155.4 KiB (rounded `ls -lh` output); dynamically linked 32-bit executable; all dependencies resolved by `ldd` |

The tested source archive (`FreiaThiwi-v0.6.0-celeron-source.tar.gz`) matches the CMake and source/header files in the supplied project snapshot byte for byte. Its SHA-256 is `8d6d8454b9b05e0de803971fba1437cb37b2de7c457d11020e72c8243a29a745`. The archive contains no Git metadata, so its exact commit was not independently established on the target. The OpenSSL header/runtime version discrepancy is recorded rather than assuming the linked server library is 3.5.9. The actual runtime version within the server process was not separately queried. Executable size excludes shared libraries and databases.

### Operating system baseline — 28 November 2026

The installed system booted directly from the HDD without the installation CD. Persistent hostname, SSH access and both swap devices were verified after reboot. These are whole-system figures before installing the development toolchain or starting the server.

| Metric (`free -m`) | Observed value |
|---|---:|
| Total usable RAM | 367 MiB |
| Used RAM | 34 MiB |
| Free RAM | 255 MiB |
| Shared RAM | 23 MiB |
| Buffers / cache | 79 MiB |
| Available RAM | 299 MiB |
| Configured swap / used swap | 1,104 / 0 MiB |

### Native build and manual functional test — 29 November 2026

The server started successfully, initialized its SQLite storage and listened for connections. Startup after entering the server password appeared almost instantaneous to the operator; no precise startup or key-derivation timing was recorded. Two external graphical clients created/joined a password-protected room and exchanged messages. Room creation/joining was subjectively around one second, and ordinary message exchange had no perceptible delay. These are qualitative observations, not instrumented latency measurements.

| Measurement | Idle, no clients | Two clients, after messaging |
|---|---:|---:|
| RSS | 7,840 KiB (7.66 MiB) | 8,076 KiB (7.89 MiB) |
| PSS | 4,637 KiB (4.53 MiB) | 4,756 KiB (4.64 MiB) |
| USS (Private_Clean + Private_Dirty) | 4,044 KiB (3.95 MiB) | 4,148 KiB (4.05 MiB) |
| Virtual memory | 12,992 KiB | 13,124 KiB |
| Server swap | 0 KiB | 0 KiB |
| Server threads | 1 | 1 |
| Server CPU | 0.0% in three `top` samples | Not measured |

RSS increased by only 236 KiB during the manual test. At server idle, `free -m` reported 51 MiB used, 99 MiB free, 217 MiB buffers/cache, 281 MiB available and zero system swap usage. The desktop and two SSH sessions were running. No separate graphical-client resource measurements were taken.

### Automated stress tests — 29 November 2026

The same private headless C++ stress tester and separate LAN workstation (Marilyn) used for Hazuki generated four workloads. Each used one password-protected room, 256-byte message bodies and one submission per second per simulated client. All room members, including the sender, receive a copy of each submission. The final run included one full sequential reconnect/login/rejoin round for all twenty clients **before** the messaging phase. Setup, traffic and final drain were timed separately. The tester is internal and is not distributed with either public repository.

| Metric | 5 users | 10 users | 20 users | 20 users (sustained) |
|---|---:|---:|---:|---:|
| Active send phase | 60 s | 60 s | 60 s | 600 s |
| Authenticated / joined | 5 / 5 | 10 / 10 | 20 / 20 | 20 / 20 |
| Submitted messages | 300/300 | 600/600 | 1,200/1,200 | 12,000/12,000 |
| Verified peer deliveries | 1,200/1,200 | 5,400/5,400 | 22,800/22,800 | 228,000/228,000 |
| Verified sender echoes | 300/300 | 600/600 | 1,200/1,200 | 12,000/12,000 |
| Total verified deliveries | **1,500** | **6,000** | **24,000** | **240,000** |
| Achieved submissions/s | 5 | 10 | 20 | 20 |
| Requested deliveries/s (including echoes) | 25 | 100 | 400 | 400 |
| Average server CPU, inferred traffic window | 1.82% | 4.84% | 15.11% | **15.23%** |
| Highest sampled server CPU, inferred traffic window | 2.48% | 5.42% | 16.10% | 16.58% |
| Highest sampled server CPU, setup | 97.10% | 98.07% | 97.60% | 97.60% |
| Peak sampled RSS | 8,216 KiB (8.02 MiB) | 8,420 KiB (8.22 MiB) | 8,780 KiB (8.57 MiB) | **10,148 KiB (9.91 MiB)** |
| Median peer latency | 32.28 ms | 13.58 ms | 15.92 ms | 16.01 ms |
| p95 peer latency | 41.57 ms | 20.52 ms | 23.19 ms | **23.67 ms** |
| p99 peer latency | 43.70 ms | 37.04 ms | 42.52 ms | 44.07 ms |
| Maximum peer latency | 91.21 ms | 103.29 ms | 115.54 ms | 148.99 ms |
| p95 sender echo latency | 41.66 ms | 20.69 ms | 64.31 ms | 64.05 ms |
| Final delivery drain | 0.300 s | 0.300 s | 0.303 s | 0.300 s |
| Setup time | 9.466 s | 17.058 s | 32.666 s | 62.152 s |
| Successful client reconnects | 0 (not requested) | 0 (not requested) | 0 (not requested) | 20 |
| Missing, duplicate, invalid or wrong-room deliveries | 0 | 0 | 0 | 0 |
| Protocol errors, unexpected disconnects or failed sends | 0 | 0 | 0 | 0 |
| Peak sampled server swap | 0 KiB | 0 KiB | 0 KiB | 0 KiB |
| Tester result | PASS | PASS | PASS | PASS |

Across all four runs, **14,100 original messages produced 271,500 verified deliveries** (257,400 peer deliveries and 14,100 sender echoes), with no recorded delivery errors. These counts are application-level message copies, not TCP packets or distinct messages. The per-interval CSVs independently agree with the summary totals and report zero errors throughout. Maximum outstanding delivery copies at the tester's traffic reporting points were 5, 10, 27 and 40, respectively; larger transient backlogs between reports cannot be excluded.

#### Sustained 20-user benchmark: resource details

| Measurement | Result |
|---|---:|
| Resource-monitoring samples / span | 330 / 680 s |
| Setup time (including reconnect round) | 62.152 s |
| Average traffic CPU (userspace / kernel) | 4.60% / 10.62% (rounded independently) |
| System-wide I/O wait, inferred traffic window | 13.63% average |
| System-wide idle CPU, inferred traffic window | 57.42% average |
| RSS before setup | 8,780 KiB |
| RSS at inferred traffic start | 8,228 KiB (8.04 MiB) |
| Final / peak sampled RSS | 10,148 KiB (9.91 MiB) |
| RSS growth from inferred traffic start | 1,920 KiB (1.88 MiB) |
| Final unchanged RSS interval | 304 s of monitoring, including the end of traffic and post-test idle |
| Server threads / swap | 1 / 0 KiB throughout recorded samples |

RSS initially increased, reached a plateau at 10,144 KiB, then increased by only 4 KiB to 10,148 KiB and remained unchanged for the final 304 seconds of monitoring. This shows an observed RSS plateau under the tested workload; it does not prove absence of leaks under other workloads or unlimited history. The same server PID remained observable at 0% CPU after traffic ended.

#### Setup and authentication timing (p95)

| Operation | 5 users | 10 users | 20 users | 20 users (sustained) |
|---|---:|---:|---:|---:|
| TCP connection / handshake | 4.002 ms | 4.185 ms | 4.050 ms | 21.677 ms |
| Account creation | 73.817 ms | 62.856 ms | 56.756 ms | 57.177 ms |
| Account login | — | — | — | 44.661 ms |
| Room creation or connection | 2,819.006 ms | 2,817.553 ms | 1,649.297 ms | 1,557.976 ms |

Setup is sequential, not a simultaneous account-creation burst. Room password derivation is a likely major contributor to setup CPU usage, but individual server operations have not been profiled. Message traffic does not repeat the room password derivation for each message. Expensive authentication work should not be weakened to improve legacy hardware benchmarks. Future tests should assess whether setup operations delay established conversations.

### Comparison — identical sustained workload on Hazuki and Celeron-chan

| Metric | Hazuki (2009) | Celeron-chan (~2000) |
|---|---:|---:|
| CPU | Celeron 900, 2.20 GHz | Coppermine, 651 MHz |
| Architecture / installed RAM | x86-64 / 4 GB | i686 / 384 MiB |
| Idle RSS | 9.02 MiB | 7.66 MiB |
| Active clients / duration | 20 / 600 s | 20 / 600 s |
| Successful reconnects | 20 | 20 |
| Original messages / verified deliveries | 12,000 / 240,000 | 12,000 / 240,000 |
| Delivery success / errors | 100% / 0 | 100% / 0 |
| Average / peak sampled traffic CPU | 2.89% / 4.00% | 15.23% / 16.58% |
| Peak sampled RSS | 11.38 MiB | 9.91 MiB |
| Peer latency p50 / p95 | 9.39 / 14.83 ms | 16.01 / 23.67 ms |
| Peer latency p99 / maximum | 33.89 / 114.63 ms | 44.07 / 148.99 ms |
| Setup duration | 14.428 s | 62.152 s |
| Final drain | 0.30 s | 0.30 s |
| Swap | No system swap activity recorded | No server swap recorded |

The older computer required more CPU time and longer setup, but maintained responsive steady-state messaging at the same requested workload. Its p95 peer latency was below 24 ms and its maximum below 150 ms. Different architectures, operating systems, toolchains, shared libraries and measurement methods prevent attributing the differences to CPU speed or hardware alone. RSS is not equivalent to private memory; the smaller RSS on Celeron-chan does not imply a smaller USS/PSS.

### Measurement methodology and limitations

The four automated runs reused PID 5901 and the same test environment, following the manual test; they are warm-process runs rather than independent cold starts. Resource samples were collected approximately every two seconds using `/proc/<pid>/stat`, `/proc/stat` and `/proc/<pid>/status`. Process CPU is the change in user + system ticks divided by the change in total system CPU ticks on this single-core system (excluding guest fields to avoid double counting); averages use cumulative counter differences rather than an unweighted mean of interval percentages. I/O wait is the system-wide iowait counter divided by total system CPU ticks. Peak CPU is the largest interval average, not instantaneous utilization. RSS is taken from `VmRSS`, not inferred from the virtual address space or the `/proc/<pid>/stat` RSS field.

The recorded timestamps differ by approximately two hours between hosts; no synchronized clock reference was recorded. Traffic windows were inferred from the CPU activity pattern and known test durations, with elapsed monitoring windows of 25–88 s, 33–94 s, 48–108 s and 77–678 s, respectively. Boundary intervals can include a small amount of setup, idle or drain time, so CPU and I/O-wait estimates are approximate. Latencies are measured on the load generator's own clock and do not require cross-host time synchronization. I/O wait and occasional uninterruptible process states are consistent with storage waiting, but the logs do not establish a disk bottleneck or measure process-attributed disk throughput. Automated PSS/USS and whole-system swap activity were not recorded. No 50-user test was conducted on Celeron-chan.

### Reproducing the workload

On the legacy host, install the native compiler and required development extensions for Tiny Core, then build the normal release source:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-march=pentium3"
time cmake --build build -j1
```

Run the server from a dedicated benchmark directory with disposable credentials and database. On the server host, in a separate terminal, use the following monitoring loop (assuming one server process):

```bash
pid=$(pidof freia-thiwi)
while [ -r /proc/$pid/status ]; do
    date +%s
    cat /proc/$pid/stat
    head -n 1 /proc/stat
    grep -E 'VmRSS|VmHWM|VmSwap|Threads' /proc/$pid/status
    sleep 2
done | tee benchmark-monitor.txt
```

Run a compatible load generator on a separate LAN workstation. The internal tester parameters were `--rooms 1 --rate 1 --message-size 256`, with `--clients 5`, `10` or `20` and `--duration 60`; the endurance test used `--clients 20 --duration 600 --reconnect-rounds 1`. These document the workload rather than provide a publicly runnable automated test. Synchronize clocks and record disk I/O, system swap activity and cold-start runs for future comparisons.

### Interpretation and next steps

The experiment exceeded its original goal of compiling and running the normal server on very old hardware. A sustained twenty-person single-room workload at one message per person per second is deliberately aggressive: every participant submits 600 messages over ten minutes. Real conversations generally include idle readers and irregular sending rates, so connected-user count alone is not equivalent to this active workload. Distribution across rooms also reduces fan-out. These results do not establish the maximum number of connected users, worst-case latency during concurrent authentication, production readiness or cryptographic security. The graphical client was run on external hardware and has not been tested on Celeron-chan.

Future work includes realistic burst/idle traffic, concurrent authentication during messaging, multiple rooms, longer endurance tests and overload/recovery. The Yuriko saturation campaign below addresses the initial multi-room and overload questions. Repeat measurements on security-hardened releases without reducing cryptographic parameters. The legacy compatibility milestone demonstrates the project's hardware-reuse goal for v0.6.0; it is not a promise that all future builds will support this processor.

## Yuriko — Dell OptiPlex 780 (2009): storage and CPU saturation

**Status (30 November 2026): nine automated runs; six formal passes, two incomplete planned workloads with all actual sends delivered, and one incomplete delivery run.**

> **151 KiB server executable · 12,918,400 verified deliveries across nine runs · 200 clients · approximately 60,000 deliveries/s at millisecond latency with RAM-backed storage · approximately 70,000 deliveries/s under single-core saturation.**

Yuriko is a second-hand office desktop acquired in 2019 for approximately €50 or less. This campaign deliberately exceeds the intended small-community workload to identify bottlenecks in the unmodified v0.6.0 server. The RAM-backed runs are diagnostic only: they remove physical storage latency, not SQLite or cryptography, and do not demonstrate power-loss durability.

### Test hardware and software

| Component | Configuration |
|---|---|
| System | Dell OptiPlex 780, firmware A01 (2009-09-01) |
| CPU | Intel Core 2 Quad Q9400 (Yorkfield), 2.66 GHz, 4 cores / 4 threads |
| CPU architecture | x86-64, SSE4.1; no AES-NI or AVX |
| Cache | 128 KiB L1 data and 128 KiB L1 instruction in total; 6 MiB L2 (2 × 3 MiB) |
| RAM | 4 GB DDR2; 3.7 GiB usable; 1.8 GiB zram swap configured |
| Storage | Seagate Barracuda 7200.10 ST3160815AS, 160 GB nominal (149 GiB), rotational, ext4 root |
| OS | Arch Linux, `7.3.6-arch1-1`, headless SSH |
| Compiler / CMake | GCC 16.2.1 / CMake 4.5.1 |
| Libraries | OpenSSL 4.1.0; SQLite 3.54.1 |
| Network | Wired LAN, external load generator on Marilyn; `enp0s25` |
| Build | Native Release, one build job; tag `v0.6.0`, commit `c1959c5d435bb0bfcd7b6561a6ebab5af5ad77c5` |
| Build time | 13.064 s wall time (12.008 s user, 0.438 s system) |
| Executable | 151 KiB (rounded `ls -lh` output); dynamic dependencies resolved |

The HDD is believed to be the original drive, but its installation date is unconfirmed. SMART reported 24,171 power-on hours, 1,096 power cycles, 35°C, zero reallocated/pending/uncorrectable sectors, zero CRC errors and no logged errors; overall status PASSED. This does not guarantee future health or exclude mechanical wear. The results are consistent with an ordinary rotational drive's transactional I/O limitations rather than requiring a faulty disk explanation.

### Idle baseline

| Measurement | Result |
|---|---:|
| RSS (`smaps_rollup`) | 11,640 KiB (11.37 MiB) |
| PSS | 4,757 KiB (4.65 MiB) |
| USS (Private_Clean + Private_Dirty) | 3,388 KiB (3.31 MiB) |
| Virtual memory | 18,324 KiB |
| Threads / process swap | 1 / 0 KiB |
| CPU | 0% over five two-second `pidstat` samples |

The idle `pidstat` RSS was 11,344 KiB; the baseline above uses the separate `/proc` snapshot. The initial TCP connection attempt was blocked by the host firewall and did not generate traffic; it is excluded from the nine workload runs.

### Workload and delivery integrity

All nine runs used 60-second send phases, 256-byte message bodies, the normal authenticated protocol, and a separate headless load generator on Marilyn. Clients were distributed evenly across the specified rooms. A delivery is a verified application-level copy, including the sender echo, not a TCP packet or a distinct original message. For equal-sized rooms, the offered copy rate is `clients × rate × clients / rooms`.

| Storage | Clients / rooms / msg/s per user | Originals sent / planned | Expected copies for actual sends | Verified peer copies | Verified echoes | Total verified | Unverified at deadline | Tester status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HDD | 20 / 1 / 1 | 1,200 / 1,200 | 24,000 | 22,800 | 1,200 | 24,000 | 0 | PASS |
| HDD | 50 / 1 / 1 | 3,000 / 3,000 | 150,000 | 147,000 | 3,000 | 150,000 | 0 | PASS |
| HDD | 100 / 1 / 1 | 6,000 / 6,000 | 600,000 | 594,000 | 6,000 | 600,000 | 0 | PASS |
| HDD | 200 / 1 / 1 | 12,000 / 12,000 | 2,400,000 | 593,020 | 2,980 | 596,000 | 1,804,000 | FAIL |
| HDD | 100 / 4 / 1 | 6,000 / 6,000 | 150,000 | 144,000 | 6,000 | 150,000 | 0 | PASS |
| RAM | 100 / 1 / 1 | 6,000 / 6,000 | 600,000 | 594,000 | 6,000 | 600,000 | 0 | PASS |
| RAM | 200 / 1 / 1 | 12,000 / 12,000 | 2,400,000 | 2,388,000 | 12,000 | 2,400,000 | 0 | PASS |
| RAM | 200 / 1 / 2 | 23,993 / 24,000 | 4,798,600 | 4,774,607 | 23,993 | 4,798,600 | 0 | FAIL |
| RAM | 200 / 1 / 1.5 | 17,999 / 18,000 | 3,599,800 | 3,581,801 | 17,999 | 3,599,800 | 0 | FAIL |

All clients authenticated and joined in every run; no reconnect rounds were requested. All nine summaries report zero duplicates, invalid or wrong-room deliveries, protocol errors, failed sends and unexpected disconnects. The 200-user HDD run missed 1,794,980 peer deliveries and 9,020 sender echoes by the deadline; whether these were ultimately persisted was not verified. The RAM-backed 1.5 and 2 msg/s/user runs sent one and seven fewer originals than planned, respectively, and formally failed the workload-completeness criterion, but verified every delivery expected from actual sends. The cause of the send-count shortfall was not separately diagnosed.

Across all nine runs, 88,192 original submissions yielded **12,918,400 verified deliveries**, including 1,520,000 HDD-backed and 11,398,400 RAM-backed copies. The totals include the incomplete HDD run and must not be presented as an error-free campaign.

### Latency, throughput and backlog

| Storage | Clients / rooms / rate | Offered copies/s | p50 (ms) | p95 (ms) | p99 (ms) | Max (ms) | Setup (s) | Drain (s) | Peak sampled outstanding copies | Verified copies/s incl. drain |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HDD | 20 / 1 / 1 | 400 | 8.636 | 43.314 | 50.285 | 109.306 | 5.537 | 0.300 | 21 | 398 |
| HDD | 50 / 1 / 1 | 2,500 | 9.640 | 41.395 | 97.724 | 197.408 | 12.679 | 0.326 | 252 | 2,486 |
| HDD | 100 / 1 / 1 | 10,000 | 1,893.708 | 3,616.402 | 3,775.538 | 3,874.386 | 23.112 | 3.366 | 30,813 | 9,469 |
| HDD | 200 / 1 / 1 | 40,000 | 30,405.051 | 57,513.318 | 59,859.624 | 60,010.478 | 45.995 | 15.304 | 1,886,209 | 7,915 |
| HDD | 100 / 4 / 1 | 2,500 | 539.617 | 1,414.303 | 2,251.964 | 2,434.954 | 23.557 | 1.833 | 3,906 | 2,426 |
| RAM | 100 / 1 / 1 | 10,000 | 11.260 | 31.426 | 31.870 | 33.701 | 21.365 | 0.332 | 246 | 9,945 |
| RAM | 200 / 1 / 1 | 40,000 | 8.215 | 17.652 | 18.125 | 40.513 | 40.980 | 0.336 | 500 | 39,777 |
| RAM | 200 / 1 / 2 | 80,000 | 4,060.799 | 7,650.955 | 8,086.256 | 8,197.193 | 41.264 | 8.383 | 559,835 | 70,172 |
| RAM | 200 / 1 / 1.5 | 60,000 | 7.112 | 12.655 | 13.141 | 41.280 | 41.144 | 0.339 | 583 | 59,660 |

Latency percentiles describe verified peer copies only, so the failed HDD test's statistics omit deliveries not received by the deadline. Outstanding copies are calculated at each reporting point as cumulative sent × room size minus cumulative verified peer copies and echoes. This is an end-to-end count, not a measurement of a specific server queue. The final sample of the 200-user HDD run is short of the summary by 33 peer copies; final totals use the summary, and sampled backlog uses the interval CSV. The last reporting interval includes drain time. Throughput including drain is conservative and includes the tester's final quiet period.

### Resource utilization

| Storage | Clients / rooms / rate | Server CPU avg / peak (%) | Setup CPU peak (%) | Peak sampled RSS (MiB) | HDD busy avg (%) | System I/O wait (%) | System idle (%) | NIC utilization (%) | Outgoing Mbit/s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HDD | 20 / 1 / 1 | 1.40 / 3.00 | 90 | 11.83 | 27.43† | 6.51 | 86.75 | 0.20 | 1.96 |
| HDD | 50 / 1 / 1 | 6.20 / 8.00 | 96 | 13.14 | 50.20 | 11.86 | 79.75 | 1.20 | 12.03 |
| HDD | 100 / 1 / 1 | 18.88 / 22.00 | 97 | 13.37 | 79.94 | 19.09 | 67.37 | 4.40 | 43.98 |
| HDD | 200 / 1 / 1 | 15.85 / 44.00 | 98 | 13.51 | 82.44 | 19.56 | 67.57 | 3.77 | 37.68 |
| HDD | 100 / 4 / 1 | 6.90 / 9.00 | 96 | 13.51 | 91.33 | 21.86 | 69.51 | 1.18 | 11.82 |
| RAM | 100 / 1 / 1 | 15.66 / 17.00 | 100 | 13.30 | 0.55 | 0.13 | 89.13 | 4.17 | 41.75 |
| RAM | 200 / 1 / 1 | 58.93 / 63.00 | 100 | 13.59 | 0.39 | 0.08 | 75.44 | 16.13 | 161.25 |
| RAM | 200 / 1 / 2 | 99.07 / 100.00 | 100 | 13.59 | 0.48 | 0.11 | 59.54 | 28.44 | 284.42 |
| RAM | 200 / 1 / 1.5 | 86.48 / 90.00 | 100 | 13.58 | 0.46 | 0.08 | 64.27 | 23.97 | 239.65 |

Process CPU is normalized to one logical CPU (100% = one fully occupied core), not all four cores. RSS is the maximum sampled process RSS across the full monitoring log (including setup and drain), not total host memory or a measurement of filesystem and kernel socket buffers. The RAM-backed database's memory is not included in process RSS except for mapped pages. Whole-system CPU idle and I/O wait are averages across four cores.

### Diagnostic findings

**Mechanical storage.** On the HDD, 50 active users in a single room (50 submissions/s, 2,500 offered deliveries/s) passed with p95 latency 41.40 ms. At 100 active users, all 600,000 copies arrived, but p95 rose to 3.62 s. At 200, only 596,000 of 2.4 million expected copies arrived by the deadline (24.83%). The drive's average utilization was 82.44%, system I/O wait 19.56% and the server used only 15.85% of one core. This is not a failure of the TCP connection or evidence that all unverified copies were permanently lost.

Splitting 100 users across four rooms reduced the offered fan-out from 10,000 to 2,500 copies/s while maintaining 100 submissions/s. CPU fell from 18.88% to 6.90% and p95 from 3.62 s to 1.41 s, but HDD utilization rose from 79.94% to 91.33%. The physical write rate remained small (about 1.85 MiB/s for four rooms). The source snapshot uses SQLite WAL and calls `RoomDatabase::saveMessage` synchronously before looping over recipient sockets in the `PROT5 MESSAGE` handler. This makes transactional latency a plausible cause of blocked networking. The comparison does not isolate every variable (room histories and access patterns also differ).

**RAM-backed control.** The server was restarted from `/dev/shm/freia-bench-v060` after copying the committed HDD database with SQLite `.backup`. The same binary, protocol and SQLite settings were used. At 100 users, median latency dropped from 1,893.708 ms to 11.260 ms and peak sampled backlog from 30,813 to 246. At 200 users, the 40,000-copy/s workload went from 24.83% completion to 100%, with p95 17.652 ms, while average HDD utilization fell to 0.39%. This strongly supports physical storage as the dominant HDD-run constraint. It is not a perfectly controlled comparison: the database snapshot was taken after the HDD campaign, and the process was restarted. RAM-backed SQLite is volatile and is not a production durability recommendation.

**Single-threaded saturation.** With 200 users in one room, the RAM-backed 1.5 msg/s/user run verified 3,599,800 copies with p95 12.655 ms, average CPU 86.48% of one core and no growing sampled backlog (peak 583). The 2 msg/s/user run saturated one core (99.07% process CPU, 100% peak; core 0 had zero sampled idle time), while the system remained 59.54% idle overall and NIC utilization averaged 28.44%. It accumulated 559,835 outstanding copies at the last regular sample and drained all actual sends in 8.383 s after the 60-second send phase. Observed throughput was about 70,172 copies/s including drain, not the 80,000/s offered. These runs identify a computational constraint under this workload, not an absolute capacity ceiling. Load-generator CPU was not independently monitored.

### Measurement methodology and reproduction

Monitor a dedicated disposable server instance on the target with `pidstat -u -r -d -w -p "$pid" 1`, `mpstat -P ALL 1`, `iostat -dxt -y 1`, and `sar -n DEV,TCP,ETCP 1`. The private headless tester parameters were `--duration 60 --message-size 256`, with client count, room count and rate as in the tables. The tester is not distributed with the public repositories. Build and run the tagged server from a dedicated benchmark directory; use a separate LAN workstation to generate traffic. Do not expose a test instance publicly or use production accounts or data.

CPU, disk and network averages are arithmetic means of the approximately one-second reporting intervals ending in the 60-second local-time windows below. Windows are anchored to the first tester sample (UTC + 1 hour, CET); subsecond alignment is approximate. Setup peak is the maximum sampled process CPU before the traffic window. Peaks are interval averages, not instantaneous readings. All process RSS peaks use the entire log.

| Run | Local-time window (CET) | Process / system CPU / disk / NIC samples |
| --- | --- | --- |
| 20 | 03:18:20–03:19:19 | 60 / 60 / 60† / 60 |
| 50 | 03:24:31–03:25:30 | 60 / 60 / 60 / 60 |
| 100 | 03:30:18–03:31:17 | 60 / 60 / 60 / 60 |
| 200 | 03:35:45–03:36:44 | 60 / 60 / 60 / 60 |
| 100-4rooms | 03:44:10–03:45:09 | 60 / 60 / 60 / 60 |
| 100-ram | 03:54:00–03:54:59 | 60 / 60 / 60 / 60 |
| 200-ram | 03:59:06–04:00:05 | 60 / 59 / 60 / 60 |
| 200-ram-2rate | 04:04:40–04:05:39 | 60 / 60 / 60 / 60 |
| 200-ram-15rate | 04:12:36–04:13:35 | 60 / 60 / 60 / 60 |

† The first HDD run's `iostat` output lacked timestamps; its 60 disk samples were inferred from report order (zero-based indices 287–346 of 350 device reports). Treat its disk average as approximate. The 200-user RAM run contains 59 rather than 60 system CPU samples in its selected window. No process swap or thread-count series was captured during the automated Yuriko runs; the one-thread baseline and server architecture support the single-thread interpretation, not a continuous thread-count measurement. No zram block I/O was observed in the timestamped traffic windows. No durability recovery, extended endurance, production WAN or graphical-client resource measurements were performed on Yuriko.

### Implications and next steps

The highest tested responsive HDD-backed workload was 50 users in one room at one submission/s/user. The highest tested responsive RAM-backed workload was about 60,000 verified deliveries/s (200 users, 1.5 submissions/s/user, one planned send short); single-thread saturation was observed around 70,000 verified deliveries/s. These are workload-specific LAN observations, not recommended production limits.

Future development should investigate durable transaction batching and an independent persistence worker with explicit commit/acknowledgement semantics, bounded queues and backpressure; parallelize expensive authentication and profile broadcasting before introducing broader concurrency. Preserve security parameters, room isolation, ordering and durable storage. Repeat identical snapshots and workloads on future releases and include recovery and longer endurance tests. A 60-second stress run is not a stability or security audit.

## Campaign overview — all three test hosts

| Host | Automated runs | Verified delivery copies |
|---|---:|---:|
| Hazuki | 2 | 390,000 |
| Celeron-chan | 4 | 271,500 |
| Yuriko | 9 | 12,918,400 |
| **Total** | **15** | **13,579,900** |

The aggregate includes successful and incomplete runs, both disk-backed and volatile-storage experiments, and sender echoes. It is not a count of unique messages, TCP packets or error-free deliveries across the entire campaign. See individual runs for failure conditions and measurement limitations.
