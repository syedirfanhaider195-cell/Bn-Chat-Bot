# Bn Chat Bot

Computer Networks group project: decentralized UDP group chat and distributed file sharing in C for Windows (Winsock / MinGW-w64). The executable retains the name `peerconnect.exe`.

## Features

- LAN peer discovery, membership and crash detection
- Reliable ordered chat, acknowledgements, retransmission and XOR FEC
- Distributed chunk storage, two replicas per chunk and multi-source downloads
- Replica failover, repair and SHA-256 integrity verification
- Versioned application-layer protocol

## Build and run (after source import)

Open CMD in the source directory and run `build.bat`. Open four terminals and run `peerconnect.exe 1`, `peerconnect.exe 2`, `peerconnect.exe 3` and `peerconnect.exe 4`. Use unique IDs and permit UDP ports 5001–5032 on the private LAN. See `README.txt` and `PROTOCOL.txt` from the source distribution for detailed instructions.

## Team

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for proposed responsibilities and group details.

## Validation

Native Windows compilation, four-peer demonstration, measured performance graphs and the academic report remain to be verified or completed. Source import is pending.
