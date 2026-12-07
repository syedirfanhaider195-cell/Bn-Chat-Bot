# UDP networking and peer membership validation

Assigned reviewer: Syed Irfan Hussain (534613). Prepared with ChatGPT assistance. This is a source-based test plan, not a record of executed tests.

## Implementation review

- `main.c` initializes Winsock, binds UDP port `5000 + peerID` and launches receiver and monitor threads. IDs are 1–32.
- `udp.c` uses loopback, limited broadcast and subnet-directed broadcast for discovery. Text datagrams carry the `PC2|` prefix. HELLO/WELCOME exchanges learn endpoints; PEER hints trigger a direct HELLO. No central coordinator is needed.
- `peer.c` monitors liveness: HELLO approximately every second during scanning, unicast keepalive approximately every three seconds when scanning is stopped, and inactivity timeout above seven seconds. Actual timings depend on scheduler and transfer load.
- A newer startup session triggers chat and storage state reset; graceful LEAVE marks a peer inactive. PING/PONG provides a manual liveness probe.

## Setup

Use Windows with MinGW-w64 GCC on PATH. Run `build.bat` from the repository root. Open four CMD windows and start `peerconnect.exe 1` through `peerconnect.exe 4` separately. For LAN testing use distinct IDs across all computers, same reachable IPv4 LAN and allow UDP 5001–5032 on the trusted private network. Check option 4 on each peer. For troubleshooting, run `ipconfig`, `netstat -ano -p udp`, and check firewall/AP isolation. Optional static bootstrap: `set PEERCONNECT_PEER_2=192.168.1.20` (replace with actual address) before starting a peer.

## Test matrix

| ID | Action | Expected result | Observed / status |
|---|---|---|---|
| N01 | Build from clean checkout | Executable generated, no compile errors | Not run |
| N02 | Launch IDs 1–4 on one PC | Each sees three remote peers via option 4 | Not run |
| N03 | Repeat across multiple LAN PCs | Correct remote IPv4 addresses and ports | Not run |
| N04 | Start ID 5 after initial discovery | All existing peers discover newcomer; newcomer discovers group | Not run |
| N05 | Option 30 on all peers; wait 15 s | Known peers remain active via unicast keepalive | Not run |
| N06 | Option 25, choose active peer | PONG/ONLINE response | Not run |
| N07 | Option 7 on peer 4 | Remaining peers mark it inactive on LEAVE or timeout | Not run |
| N08 | Restart peer 4, then terminate abruptly | Remaining peers mark it inactive after heartbeat timeout | Not run |
| N09 | Restart peer 4 with same ID | New session accepted; peer becomes active again | Not run |
| N10 | Attempt second process using an already bound local ID | Bind failure with port-in-use message | Not run |
| N11 | Option 29 after stopping search | Broadcast discovery resumes | Not run |

## Measurement procedure

For N02/N03/N04 record time from last process startup to complete membership on all peers. For N07/N08 record time from exit/termination to first inactive observation on each remaining peer. Use a stopwatch or timestamped screen recording; repeat at least three times and record topology, peer count, trial number, start/end timestamps, elapsed seconds and outcome in `tests/networking-measurements.csv`. Do not enter estimates as measurements. Report mean and range and keep screenshots/logs as evidence. Optional Wireshark display filter: `udp.port >= 5001 && udp.port <= 5032` on loopback or the active LAN adapter.

## Review limitations

The configured limit is 32 IDs, not unlimited membership. This is a trusted LAN protocol, not authenticated or encrypted. Native Windows behavior and cross-machine connectivity require actual testing. No source code behavior was changed by this documentation contribution.
