# The Low Level Protocol

In order for the Nabu and the Modem to successfully exchange information, we need a lightweight, yet flexible protocol that other parts of the infrastructure can build upon for sending small-ish blocks of data at a time.

## Concept

The protocol is "packet" oriented. That means that information is exchanged in a wrapped "block" called a "packet". This block has a header and a checksum. Both are minimized to keep the on-the-wire size to a bare minimum.

Higher protocol levels can add more checksums or featuers, but the low level protocol is just concerned with a "best effort" communication.

## initiator / receiver

Either the Nabu PC or the Modem can send a packet at any time. The originator or the that message is the "initiator". Usually, messages require a confirmation message in return ("ACK" response) to facilitate broken connection detection. This is no hard requirement though, but provisioned in the lowest level already.

## Packet format

A single packet consists of a header byte up front and a checksum in the end. Both are bytes, i.e. 8 bits. The minimum packet length thus is 16 bits. To make room for payload data, a length byte can follow the header byte and indicate how many payload bytes (1-256) are following before the checksum. This way we can compute the checksum "on the go" and know up front how many bytes we have to receive.

## timing / timeout

Since the Nabu HCCA port doesn't include any menas of flow control and we need to process bytes quickly enough, we have to assume that ANY of the transmitted bytes might be lost. There should be a maximum of 500ms assumed to transfer a full maximum sized package in sub-optimal situations. If a packet has started but isn't completed within this timeframe, the receiving party has to assume a broken/lost/misplaced byte. Same holds true, if the received data is "invalid", either for the checksum or other protocol issues.

If the received data is invalid, the "state" of the connection has to be put into the "unknown" state and a new handshake has to be initiated. To avoid race conditions, this should also happen after a slight timeout only.

## "codes"

The protocol offers "code" markers for different use cases. These are similar to "port" numbers in TCP, and offer a low level way of distinguishing between different uses of the protocol. This number is included in the header byte and thus limited. To provide enough room for expansion, 4 bits (0-F) are reserved for now.

## Checksum

The checksum is a simple addition of all the bytes inside the message, subtracted from 0xFF - thus, if a receiver adds all the bytes - including the checksum - the result should be 0xFF. This way, we can detect - together with the length info of course - quite a few errors in the transfer. Header, length and payload are all included in the computation!

## Code Registry

The following protocol codes are defined

  * 0x00 - Handshake Packets
  * 0x01 - User Data Streams
  * 0x0E - Modem User Communication
  * 0x0F - Modem Configuration Options (only available in servicing mode!)

## Binary format

  * 0x0F - mask bits (0-3) for the packet code.
  * 0x40 - bit set, if the packet is a reply to a previous packet, cleared if it is an initiated packet.
  * 0x80 - bit set, if packet has a payload. Clear if the packet is only "code and checksum".
