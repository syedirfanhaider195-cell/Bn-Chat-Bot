# Reliable Group Chat and Application-Layer Protocol

**Contributor:** Shahzad Umar  
**CMS ID:** 534611  
**Assigned module:** Reliable Group Chat and Application-Layer Protocol  
**Repository:** Bn-Chat-Bot  
**Branch:** `feature/reliable-chat`

> This document describes the implementation present in the repository branch. It is technical documentation, not a claim that every reliability property has been independently load-tested. Existing application source files are not modified by this documentation contribution.

## 1. Overview

Bn-Chat-Bot is a peer-to-peer application that uses UDP over IPv4. Each peer communicates directly with other peers; the chat module does not depend on a central chat server. UDP does not guarantee delivery, ordering, or duplicate suppression, so the chat module adds an application-layer delivery mechanism.

The reliable chat design combines:

- A separate outgoing message queue and sequence counter for each destination peer.
- Stop-and-wait delivery: only the first queued message for a peer is transmitted until acknowledged.
- Sequence checking at the receiver to preserve order and suppress duplicate delivery.
- Explicit `CHAT_ACK` acknowledgements and periodic retransmission.
- Three-shard XOR forward error correction (FEC), allowing a message to be reconstructed from any two distinct shards.
- Session identifiers to reject delayed packets from an earlier process instance.

Group messages are copied into the stream for each currently active peer. Private messages are queued only for the selected peer.

## 2. Network and peer addressing

The application supports peer IDs 1 through 32. Each peer uses a UDP port derived from its ID:

```text
UDP port = BASE_PORT + peer ID - 1
BASE_PORT = 5001
```

For example, peer 1 listens on UDP port 5001 and peer 2 on UDP port 5002. Text protocol datagrams are sent with the four-byte ASCII prefix `PC2|`. The receiver checks this prefix before dispatching the text packet to the appropriate handler.

The local process has a session identifier (`localSession`). The value is generated at startup using the Windows FILETIME clock. The sender and receiver session values are included in chat packets so that traffic from an old peer process can be rejected after a peer restarts.

## 3. Chat message lifecycle

### 3.1 Sending and queueing

The user can send a group message or a private message:

- **Group:** `sendGroupMessage()` reads the message and calls `sendFECMessage(0, 'C', message)`. Destination 0 means all eligible active peers.
- **Private:** `sendPrivateMessage()` reads a destination peer ID and calls `sendFECMessage(destination, 'P', message)`.

Messages must be non-empty and no longer than `FEC_MAX_MESSAGE` (700 characters/bytes as handled by the C string implementation). The sender checks each peer and queues a separate copy only if that peer is not the local peer, is marked active, has a known session, and matches the requested destination when the message is private.

Each destination has its own monotonically incremented sequence counter. Group and private messages share that destination's sequence stream, so the sender's messages to that peer retain queue order. The sequence stream begins at 1 for a new peer session.

### 3.2 Stop-and-wait transmission

The sender retains each queued message in a linked list until its matching acknowledgement is received. Only the queue head for a destination is transmitted. Later messages for that destination wait behind it.

`monitorChat()` checks the queue periodically. If the head has not been sent or at least 500 milliseconds have elapsed since its previous transmission, it calls `emitChat()` again. The current implementation does not specify a fixed maximum retry count for chat messages; an unacknowledged head remains queued and is retried while the peer is active.

This stop-and-wait approach simplifies ordering: the sender does not advance to the next message for that peer until the current sequence has been acknowledged.

## 4. XOR forward error correction

### 4.1 Shard construction

For a message containing `len` bytes, the sender divides the data into two approximately equal parts:

- `D1`: first half.
- `D2`: second half, padded with zero when the message length is odd.
- `P`: parity shard, calculated byte by byte as `D1 XOR D2`.

The shard length is:

```text
n = ceil(len / 2)
```

The sender encodes each shard as hexadecimal text and sends three FEC datagrams with the same sender, session, sequence, destination, message kind, and original message length. The shard index identifies D1 (0), D2 (1), or parity (2).

### 4.2 Recovery

Any two distinct shards are sufficient:

| Shards received | Recovery |
|---|---|
| D1 and D2 | Use both data halves directly |
| D1 and P | Reconstruct D2 = D1 XOR P |
| D2 and P | Reconstruct D1 = D2 XOR P |

After reconstruction, the receiver combines the two halves and uses the original message length to discard any padding byte. The implementation increments the FEC recovery statistic when it reconstructs a missing data shard.

FEC reduces the need to wait for retransmission when one of the three datagrams is lost. It does not replace the message acknowledgement: the sender still retains and retries the message until it receives `CHAT_ACK`.

## 5. Chat application-layer packet formats

All chat packets below are text payloads. The UDP transport layer prepends `PC2|` before sending them on the network. Fields are separated by the ASCII pipe character (`|`).

### 5.1 FEC data packet

Application payload:

```text
FEC|sender|senderSession|destinationSession|seq|destination|kind|shard|len|hex
```

| Field | Meaning |
|---|---|
| `sender` | Sender peer ID |
| `senderSession` | Session ID of the sending process |
| `destinationSession` | Expected session ID of the receiving peer |
| `seq` | Message sequence number for this sender/recipient session |
| `destination` | Intended recipient peer ID |
| `kind` | `C` for group chat or `P` for private chat |
| `shard` | 0 = D1, 1 = D2, 2 = XOR parity |
| `len` | Original message length |
| `hex` | Hexadecimal representation of the shard bytes |

The receiver validates the sender and destination IDs, both session values, sequence number, message kind, shard index, message length, and encoded shard length before accepting the data.

### 5.2 Acknowledgement packet

Application payload:

```text
CHAT_ACK|sender|senderSession|destinationSession|seq
```

The acknowledgement identifies the peer sending the ACK, its current session, the session of the original sender, and the delivered sequence number. The sender accepts an ACK only when the session values match the currently known peer session and its own local session. It removes the queue head only when the ACK sequence equals that head's sequence.

## 6. Receiver ordering and duplicate prevention

The receiver maintains an expected sequence counter for each sender. A message is delivered only when its sequence is exactly the next expected value:

- **Expected sequence:** collect shards, reconstruct the message after any two distinct shards arrive, display and save it, advance the receive sequence, and send an ACK.
- **Old or duplicate sequence:** do not display or save it again; send the ACK again. This lets a sender recover when the original ACK was lost.
- **Future sequence:** do not deliver it. The sender is expected to retry the earlier outstanding message first.

The receiver keeps partial shard state for the current incoming sequence. Once a message is reconstructed, it is written to the chat history and the acknowledgement is sent. Thus, a retransmitted message does not create a second user-visible delivery.

## 7. Peer session changes

A peer restart creates a new session identifier. When the receiver observes a new session for a peer, `chatPeerReset()`:

1. Records the new peer session.
2. Clears pending outgoing messages for that peer.
3. Resets the outgoing and incoming sequence counters.
4. Clears any partially received FEC message for that peer.

Packets addressed to a previous session are rejected by the session checks. This prevents delayed packets from an earlier process instance from being treated as messages in the new session. Pending messages from the old session are discarded rather than silently transferred to a different process instance.

## 8. Main chat module functions

| Function | Responsibility |
|---|---|
| `initChat()` | Initializes the chat critical section |
| `cleanupChat()` | Frees queued messages and releases the chat lock |
| `chatPeerReset(peer, session)` | Resets one peer's queue, sequence state, and partial FEC state after a session change |
| `sendFECMessage(destination, kind, message)` | Adds a group or private message to the relevant per-peer queues |
| `emitChat(peer, item)` | Builds D1, D2, and XOR parity shards and sends FEC packets |
| `monitorChat()` | Retransmits an unacknowledged queue head after the 500 ms interval |
| `processFEC(packetText)` | Validates incoming FEC data, reconstructs and delivers the next message, and acknowledges it |
| `processChatAck(packetText)` | Validates an ACK and removes the matching queue head |
| `sendGroupMessage()` | Reads and queues a group chat message |
| `sendPrivateMessage()` | Reads a destination and queues a private message |
| `showHistory()` | Displays saved chat history |
| `liveChat()` | Prints the non-blocking chat-ready message |

The UDP receive loop in `udp.c` dispatches `FEC|` packets to `processFEC()` and `CHAT_ACK|` packets to `processChatAck()`. The application calls `monitorChat()` from its monitoring logic to service outgoing chat queues.

## 9. Reliability properties and limitations

The implementation provides application-level ordering and duplicate suppression per sender/recipient session stream, ACK-driven retransmission, and single-shard-loss recovery through XOR parity. Group delivery is performed independently for each active recipient; it is not an atomic all-members group transaction.

Important limitations:

- UDP itself remains best-effort. The chat layer improves delivery but does not provide a formal guarantee under permanent network failure.
- The chat sender retries an unacknowledged message while the peer remains active; the current chat code has no fixed retry ceiling or congestion-control algorithm.
- Group messages are queued for peers active at send time. A peer that is offline at that moment is not automatically added to that message's recipient set.
- Session reset intentionally discards queued messages belonging to the previous peer process.
- The protocol does not provide end-to-end encryption or cryptographic authentication of chat participants.
- Runtime performance, behavior under sustained packet loss, and large-scale peer counts require separate testing.

## 10. Source files referenced

- `chat.c` — chat queues, sequence handling, FEC construction/recovery, ACK processing, and user chat functions.
- `chat.h` — chat module header.
- `udp.c` — UDP sending/receiving, text packet prefixing, and packet dispatch.
- `peerconnect.h` — shared constants, structures, and function declarations.
- `PROTOCOL.txt` — broader application-layer and file-transfer protocol reference.

## 11. Contribution note

This file is an AI-assisted technical description of the existing implementation. No application source code is changed by this documentation contribution. Runtime testing and performance measurements for this document remain pending.
