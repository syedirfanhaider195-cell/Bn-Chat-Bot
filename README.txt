PEERCONNECT MODULAR - PROTOCOL VERSION 2
=======================================
Windows C / MinGW-w64 / Winsock UDP. All peers run the same executable.
No central server or central file store is required. The original menu,
private chat, XOR FEC, DHT filename lookup and SHA-256 verification remain.

BUILD
-----
Extract the ZIP, open CMD inside PeerConnect_Modular and run:
  build.bat
Alternatively:
  gcc -std=c11 -O2 main.c udp.c peer.c chat.c file_sharing.c dht.c security.c -o peerconnect.exe -lws2_32 -liphlpapi -lbcrypt

RUN / DEMONSTRATE
-----------------
Open four CMD windows in the same directory (or on four PCs on one LAN):
  peerconnect.exe 1
  peerconnect.exe 2
  peerconnect.exe 3
  peerconnect.exe 4
IDs must be unique; supported IDs are 1-32, with UDP ports 5001-5032.
Allow the executable/UDP ports through Windows Firewall on private networks.
LAN broadcast and local discovery start automatically. Option 4 shows peers;
29/30 start/stop discovery broadcasts; 31 performs a direct handshake.
If needed, before starting a peer set PEERCONNECT_PEER_2=192.168.1.20
(replace the example ID/address with the real peer). No bootstrap is required
on an ordinary LAN. AP isolation, firewalls, and NAT may block connectivity.

1. Wait until all four peers see the other three using option 4.
2. On each peer use option 14 twice to publish two distinct files >=2 MB.
   Enter full file paths without surrounding quotes. Each file may be up to
   256 MiB. This repository revision requires at least four currently
   discovered peers before publication. The newer local project revision
   allows single-peer publication by staging chunks locally until other
   peers join; that revision must be uploaded before using this feature
   from GitHub. Four peers are required for the classroom demonstration.
   The files should have distinct contents (SHA-256 is the catalog identity).
3. Wait until [REPLICATED] appears for all files. Use options 17/18 to inspect
   local storage and per-chunk locations. After rebalancing stabilizes, each
   chunk should have exactly two active storage peers; with four peers each
   should store approximately half of each file. During initial staging or
   repair, there may be extra copies. Wait for placement to settle before
   terminating a peer. No network request is served from the original file.
4. Send group messages with option 8; private messages use option 9.
   Messages are queued for reliable ordered delivery to currently active
   peers. Option 10 shows the local chat history.
5. Use option 16 to list files. Option 20 (or 19) downloads a selected file
   from the distributed chunk locations. Options 21/22 show progress and
   SHA-256 verification. Both download choices now use multiple sources:
   a single storage peer intentionally does not hold the complete file.
6. Start a larger file download (e.g. 8-16 MiB) so there is time to demonstrate
   failure. During transfer, terminate a different peer that holds chunks
   (close its terminal or use Task Manager). Missing blocks are requested
   again from available replicas; the download should finish with [VERIFIED].
   Wait for [REPLICATED] again to demonstrate automatic repair.
7. Start peerconnect.exe 5. It receives the catalog and chunk inventories,
   then fetches its assigned chunks without a manual storage command.
   Use option 17/18 to observe the changed placement after convergence.
8. Option 7 or 26 leaves the network and exits. Restart with the same peer ID
   and working directory to restore its stored chunk inventory.

OPTIONAL LOSS SIMULATION (CMD)
------------------------------
  set PEERCONNECT_LOSS_PERCENT=25
  peerconnect.exe 1
This randomly drops outgoing chat/file DATA shards, exercising FEC and retry.
  set PEERCONNECT_DROP_SHARD=0
This forces the first data shard to be dropped (FEC recovers from D2+parity).
Use empty values to clear settings: set PEERCONNECT_LOSS_PERCENT=
Loss simulation affects data shards, not control packets. Natural UDP loss
of control packets is handled by periodic announcements or request retries.
A permanent network outage or 100% data loss cannot be overcome by retries.

STORAGE
-------
  peer_<ID>_store/catalog.txt           local persistent metadata
  peer_<ID>_store/chunk_<SHA>_<N>.chk   complete stored chunks
  downloads_peer_<ID>/                 completed/reconstructed output files
Source input files are never deleted. Complete user downloads are outputs,
not advertised storage replicas. The publishing peer temporarily stages the
file as chunks until replicas are confirmed; only assigned chunks remain in
steady state. Do not delete the store folders while peers are using them.
With fewer than three surviving peers, two copies and no full-file holder
cannot both be guaranteed; the system prioritizes preserving data. At least
one surviving copy of every chunk is necessary for successful repair.

SOURCE MODULES
--------------
  main.c                Existing interactive menu, startup/shutdown
  peer.c / peer.h        Membership, monitoring, network statistics
  udp.c / udp.h          Discovery, addressing, versioned UDP dispatch
  chat.c / chat.h        Ordered reliable chat, ACKs, retransmission, XOR FEC
  file_sharing.c/.h      Chunk catalog, inventory, replication, repair, download
  dht.c / dht.h          Existing distributed hash table and filename searches
  security.c/.h          SHA-256 using Windows BCrypt
  peerconnect.h         Shared definitions and binary protocol structures
  PROTOCOL.txt          Wire format and operation sequences for interoperation

INDIVIDUAL CONTRIBUTIONS
------------------------
Syed Irfan Hussain (CMS ID: 534613)
  Assigned responsibilities: networking, Winsock UDP communication,
  peer discovery, membership management, main application and build setup.
  Modules: main.c, peer.c, peer.h, udp.c, udp.h, build.bat.

Shahzad Umar (CMS ID: 534611)
  Assigned responsibilities: reliable group and private messaging,
  sequence numbers, acknowledgements, retransmission, XOR FEC and
  protocol documentation.
  Modules: chat.c, chat.h, PROTOCOL.txt.

Qazi Ehsan Ul Haq (CMS ID: 482861)
  Assigned responsibilities: distributed file sharing, chunking,
  replication, multi-source downloads, DHT and SHA-256 integrity checks.
  Modules: file_sharing.c, file_sharing.h, dht.c, dht.h,
  security.c, security.h.

Collective responsibilities: integration, testing, project documentation
and classroom demonstration. The above lists describe assigned module
responsibilities, not exclusive authorship of every line of code.

SCOPE
-----
Protocol v2 is intentionally incompatible with v1; replace the code and
rebuild on every participating PC. This is a trusted-LAN project; peers
are not authenticated and traffic is not encrypted. The existing fixed ID
range and the above resource limits remain. Reliability assumes eventual
packet delivery and a surviving source; no protocol can recover a chunk
if every copy is destroyed. Chat guarantees are per active peer/session,
not across crashes of the sender or recipient. The standalone report,
performance graphs and classroom live demonstration are separate submission
items and are not included in this code-only package.
