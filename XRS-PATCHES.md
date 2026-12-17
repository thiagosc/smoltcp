# smoltcp 0.14.0, patched for xrs

This branch (`xrs-0.14`) is smoltcp 0.14.0 (the commit "Release 0.14.0.")
with the fixes below, one commit each, every change marked with an `xrs:`
comment. It is the network stack of xrs's INET server
(`servers/inet`): xrs's root `Cargo.toml` and `tools/netfuzz/Cargo.toml`
put it in place of the crates.io crate with `[patch.crates-io]`, a git
dependency pinned to a commit of this branch (`rev`).

INET is not restarted when it dies, and a panic kills it. Each change
below removes a panic that a frame from the network could cause. They are
plain `panic!`/`assert!`, so they fire in release builds too. They were found
by xrs's `tools/netfuzz` (audit of 2026-12-16), and `netfuzz regress`
replays them.

## 1. SLAAC: prefixes that are not /64, or are multicast

`src/iface/slaac.rs`, `process_prefix`. A router advertisement whose prefix
information option had a length over 128 reached `Ipv6Cidr::new`, which
asserts `prefix_len <= 128`. One with a multicast prefix made SLAAC add a
multicast address to the interface, and `check_ip_addrs` panicked ("is not
unicast"). Any host on the link can send either one.

SLAAC now ignores a prefix unless its length is 64 and it is not multicast.
Its address is the prefix and the 64-bit interface identifier from the MAC,
and RFC 4862 (5.5.3) says to ignore a prefix whose length plus the
identifier's is not 128.

## 2. TCP: a listener reset by an RST kept the last connection's state

`src/socket/tcp.rs`, `process`, the RST in SYN-RECEIVED that sends a
listener back to LISTEN. Before, it only cleared the tuple. The socket kept
the last ACK and window it had sent. With the next SYN, until its SYN-ACK
went out, the receive window was measured from that old ACK, and it could
span more than 2^31. Sequence numbers exactly 2^31 apart compare as less
than each other both ways, so an RST 2^31 past the new SYN passed the
window test. The offset computed from it was then negative, and
`SeqNumber`'s `Sub` panicked. It takes four segments to any listening port:
SYN, RST, SYN, RST.

The listener now forgets the whole connection (`reset`, keeping the
listening endpoint), as `listen` does.

## 3. TCP: the payload slice of an accepted segment

`src/socket/tcp.rs`, `process`, right after the window test
(`segment_in_window`). This is defence in depth for 2 (committed before
it). The offsets of the part of the segment inside the window are computed
with a signed distance (`span`), and the segment is dropped if one is
negative or past the payload. Before, the code trusted the window test and
subtracted, which panicked on a negative result.

## Updating

When a new smoltcp release comes out, check whether it fixes these. For
the ones it lacks, make a branch `xrs-0.X` from the release commit and
cherry-pick their commits (and this file). Then point the `rev` of the
`[patch.crates-io]` in xrs's root `Cargo.toml` and
`tools/netfuzz/Cargo.toml` at the new branch's head, update the version in
`servers/inet/Cargo.toml`, and run `cargo run -- regress` and a long
fuzzing run in `tools/netfuzz`.

If the release fixes them all, drop the `[patch.crates-io]` of both
manifests in xrs.
