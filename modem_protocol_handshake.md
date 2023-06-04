# Modem Handshake Protokol

The protocol code for the handshake packets is "0" (zero).

## Purpose

Since there is no flow control, we cannot reliably detect missing bytes other than with checksums. And those are also not perfect. The NPC and modem have to "agree" on a communication framework, i.e. when they are sending bytes and when they are listening for bytes. At the very least, we need to agree on packat start/end and make sure there is no ambiguity between them.

The handshake sequence is designed so it can negotiate into a working state on both sides, even if one or both sides are completely off track.

To handle this, the overall communication (i.e. connection) state between the modem and NPC is considered to be in one of the following states:

* Init or Unknown
* Connecting
* Connected
* Faulty or Error

Both sides start off in the Init state. Regular payload packets are only ever allowed to be sent/received in the "connected" state. The Connecting state is an intermedate state that indicates a handshake in progress. Any protocol violation (mismatched headers, broken checksums, etc...) will transfer the detecting side into the Error state.

## initiating a handshake

Any party might want to re-negotiate the handshake; usually this should be the NPC, but the modem might also have resons to re-sync. This makes the initial handshake request packet the only one (so far) that is valid in either direction at any time and in any state!

...