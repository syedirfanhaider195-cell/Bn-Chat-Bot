# Distributed Storage, Chunk Placement, and Fault Tolerance

## Scope

This document describes the distributed file-storage implementation in `file_sharing.c`, the DHT metadata lookup in `dht.c`, the shared packet structures in `peerconnect.h`, and the wire rules in `PROTOCOL.txt`. It documents the current implementation; it does not claim that runtime measurements or a live multi-peer fault-injection test have been completed.

## 1. Storage model

A shared file is identified by its full 64-character lowercase SHA-256 digest. The implementation also derives a 32-bit `fileId` from the first eight hexadecimal characters of the digest for deterministic placement and packet fields. The full digest remains the identity check, avoiding reliance on the shorter ID alone.

Files are split into independent chunks of up to 16,384 bytes (16 KiB). The final chunk may be shorter. Each peer stores complete chunk files under its local `peer_<peerID>_store` directory, with names of the form:

```
chunk_<sha256>_<chunk-index>.chk
```

The catalog metadata is appended to `catalog.txt`. On startup, `loadStorage()` reads the catalog and checks local chunk files; only complete chunks with the expected size are restored as locally available. Chunk writes use a temporary `.part` file followed by a rename so an interrupted write is not advertised as a complete chunk.

A peer can therefore store a subset of a file's chunks rather than the complete shared file. A completed user download is written as an output file and is not counted as distributed chunk storage.

## 2. Deterministic replica placement

The placement calculation is performed independently by each peer; there is no central chunk-placement server.

1. Build the current membership view from this peer and active peers with known sessions.
2. Sort the active peer IDs in ascending order.
3. For chunk index `c`, calculate `k = (c + fileId) mod n`, where `n` is the number of peers in the view.
4. The intended holders are the peers at sorted positions `k` and `(k + 1) mod n`.

The implementation uses the current membership bitset and the file's derived ID to compute these targets. When fewer than two peers are in the view, the placement helper returns the current view; publication itself checks that at least four active peers are present before beginning. With the normal multi-peer view, the two adjacent placement positions provide two intended copies of each chunk.

A membership change can change the target set. Peers compare their local chunk bitmap with the intended placement and request chunks they are missing.

## 3. Inventory and chunk-location discovery

Each peer maintains a per-file inventory bitmap for each remote peer. A set bit means that the remote peer has a complete chunk, not merely a partial transfer.

Inventories are sent using the binary `FILE_INVENTORY` message. One inventory page contains up to 512 bytes (4,096 chunk bits). The page index is carried in `blockIndex`; the membership bitset and generation number identify the membership snapshot. Bit numbering is least-significant-bit first within each byte.

Inventory is sent when peers join and periodically (about once per second). Received inventory is treated as fresh for five seconds. Old generations or inventories for an obsolete membership view are not used as current placement evidence. The DHT stores and looks up file metadata (owner, file ID, size, hash, and name); current chunk possession is learned from inventories rather than inferred from DHT metadata.

## 4. Transfer format and reliability

A 16 KiB chunk is transferred in 1 KiB blocks. Each block is divided into two 512-byte data shards:

- shard 0: first 512-byte half (D1);
- shard 1: second 512-byte half (D2);
- shard 2: bytewise XOR parity (D1 XOR D2).

Any two distinct shards are sufficient to reconstruct the original block. The receiver ignores duplicate shards, reconstructs a block when two distinct shards are present, and writes only the actual file bytes; padding in the final block is not written.

File messages use a packed 250-byte binary header followed by up to 512 payload bytes. Multi-byte header integers are network byte order (big endian). The header carries protocol version, message type, sender and destination IDs, file and block identifiers, total block count, file size, sender and destination sessions, membership and generation, payload length, source index, filename, and full SHA-256 digest.

Relevant message types are:

| Type | Message | Purpose |
|---:|---|---|
| 2 | `FILE_REQUEST` | Request a block; `blockIndex` identifies the block |
| 3 | `FILE_DATA` | Carry one of the three 512-byte shards |
| 5 | `FILE_NACK` | Retry a missing block |
| 6 | `FILE_ACK` | Acknowledge a reconstructed block; the all-ones block index marks a verified whole-file download |
| 7 | `FILE_INVENTORY` | Advertise complete local chunks |

Requests, data, and acknowledgements carry session identifiers. Packets from an obsolete or unknown peer session are discarded. The protocol's FEC and retry behavior is intended to tolerate packet loss without requiring TCP.

## 5. Parallel multi-source downloads

A download selects the catalog entry and schedules requests for missing blocks using fresh inventory from multiple active holders. Source selection rotates across the sorted set of advertised holders using the chunk index, block index, and retry attempt. This allows different blocks to be requested from different peers rather than relying on one source for the entire file.

The scheduler uses bounded request batches and separate budgets for user downloads and storage repair. A missing block is retried after approximately 600 ms; the retry increments the attempt so the selected provider can rotate. Up to 32 partial chunks can be in flight per transfer stream. A local copy can be used when no remote source is available for a chunk already held locally.

After all chunks are assembled, the output file is checked against the catalog's full SHA-256 digest. Only a matching file is marked verified and acknowledged as a completed download. Duplicate requests, data shards, and acknowledgements do not count the same data twice.

## 6. Repair, peer failure, and rebalancing

A peer that loses contact is eventually marked inactive by peer monitoring. A request can time out and rotate to another advertised holder before failure detection completes. Stale inventory expires after five seconds, preventing a known-dead holder from remaining a preferred source indefinitely.

After a membership change, surviving peers recalculate intended replica locations and fetch chunks they should hold but do not yet have. A peer removes an excess chunk only after the membership view has remained stable for eight seconds, at least three peers remain, and both intended holders have advertised that chunk under the same current membership view with fresh inventory. This delay is designed to avoid deleting a copy while replacement replicas are still being populated.

On restart, a peer restores catalog metadata and validates complete local chunk files, then advertises its inventory under its new process session. If every copy of a chunk is lost, that chunk cannot be reconstructed; the design's recovery guarantee depends on at least one surviving valid copy and eventual successful packet delivery.

## 7. DHT metadata lookup

The DHT component maintains bounded routing buckets and expiring metadata records. It can publish local file records and look up files by SHA-256 hash or filename. Records expire after the configured DHT time-to-live (one hour in the current header constants). Lookup results add file metadata to the remote catalog.

DHT records are discovery hints, not authoritative proof that a peer still stores a chunk. The inventory exchange is the mechanism used to determine which peers currently advertise complete chunks.

## 8. Key implementation entry points

| Function | Responsibility |
|---|---|
| `shareFile()` | Publish a selected local file and stage its chunks |
| `loadStorage()` | Restore catalog and validate persisted chunks at startup |
| `processFilePacket()` | Handle incoming file-transfer and inventory packets |
| `monitorFileTransfers()` | Drive inventory, storage repair, request retries, and download progress |
| `downloadFile()` | Start a catalog-based download |
| `showStoredChunks()` | Display locally stored chunk information |
| `showChunkLocations()` | Display known chunk locations |
| `dhtPublishLocalFiles()` | Publish metadata records into the DHT |
| `dhtLookupFile()`, `dhtLookupName()` | Search metadata by hash or filename |

## 9. Constraints and validation status

- The current constants define up to 32 peers, 256 catalog entries, 50 locally shared files, 8 simultaneous transfers, and a maximum file size of 256 MiB.
- The network implementation is UDP over IPv4 and uses the protocol version documented in `PROTOCOL.txt`.
- Two intended replica locations are calculated for each chunk in a normal multi-peer view. Actual availability depends on successful transfer and fresh inventory confirmation.
- The source and protocol specify packet-loss recovery, multi-source requests, replica repair, and failover behavior. This document does not substitute for measured results: throughput, recovery time, and packet-loss test graphs must be produced from actual runs and reported separately.
- A full live demonstration should include at least four peers, publication of files, a multi-source download, and termination of one holder during a download while the remaining replica serves the missing data.

## 10. Changes in the final build

Sections 1–9 describe `file_sharing.c` as imported in commit 2d0b7ca. The team's final working copy (CNFinalized) changes the storage behaviour as follows. This list compares `file_sharing.c` in both versions; it reports code differences, not test results.

| Behaviour | Commit 2d0b7ca | Final build |
|---|---|---|
| Inventory freshness (`INVENTORY_FRESH`) | 5 seconds | 15 seconds |
| Peers required to publish | At least four active peers | Any number; with one peer all chunks stay local and replication starts when peers join (`[LOCAL ONLY]`) |
| Accepted file size | 2 MB to 256 MiB | Any nonempty file up to 256 MiB |
| Folder sharing | Not supported | Folder archived with Windows `tar.exe` and published as `<folder>.zip`; the recipient extracts it manually |
| After a peer departs | Storage placement continues | Storage placement pauses; option 33 resumes it on each surviving peer, a peer joining or a new publication also resumes it |
| Replication status | `[REPLICATED]` / `[REPAIR]` console notices | Option 32 shows chunks with at least two active copies |
| Download retries | `[RETRY / FAILOVER]` printed on the first retry | Retries are silent; option 21 shows progress |

Unchanged: 16 KiB chunks, 1 KiB blocks with two 512-byte shards and XOR parity, two replicas per chunk from `(c + fileId) mod n`, 600 ms retry with source rotation, removal of excess replicas only after 8 seconds of stable membership with at least three peers, `.part`-then-rename chunk writes, and final SHA-256 verification.
