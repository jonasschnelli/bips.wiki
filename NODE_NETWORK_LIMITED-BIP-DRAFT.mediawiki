<pre>
  BIP: ?
  Layer: Peer Services
  Title: NODE_NETWORK_LIMITED service bits
  Author: Jonas Schnelli <dev@jonasschnelli.ch>
  Status: Draft
  Type: Standards Track
  Created: 2017-05-11
  License: PD
</pre>

== Abstract ==

Define service bits that allow pruned peers to signal their limited services

==Motivation==

Pruned peers can offer the same services as traditional peer except of serving all historical blocks.
Bitcoin right now only offers the NODE_NETWORK service bit which indicates that a peer can serve
all historical blocks.
# Pruned peers can relay blocks, headers, transactions, addresses and can serve a limited number of historical blocks, thus they should have a way how to announce their service(s)
# Peers no longer in initial block download should consider to switch a low percentage of their outbound connections to pruned peers to allow other peers to bootstrap from non-pruned peers

== Specification ==

=== New service bits ===

This BIP proposes two new service bits

{|class="wikitable"
|-
| NODE_NETWORK_LIMITED_LOW || If signaled, the peer <i>MUST</i> be capable of serving at least the last 144 blocks (~1 day)
|-
| NODE_NETWORK_LIMITED_HIGH || If signaled, the peer <i>MUST</i> be capable of serving at least the last 1008 blocks (~7 days)
|}

A peer signaling <code>NODE_NETWORK_LIMITED_LOW & NODE_NETWORK_LIMITED_HIGH</code> <i>MUST</i> be capable of serving at least the last 7'056 blocks (~49 days) (<code>NODE_NETWORK_LIMITED_HIGH</code>'s value ^2).

A peer signaling one or both of the <code>NODE_NETWORK_LIMITED_*</code> service bits <i>MUST</i> not signal <code>NODE_NETWORK</code>.

A peer signaling <code>NODE_NETWORK</code> <i>MUST</i> not signal one or both of the <code>NODE_NETWORK_LIMITED_*</code> service bits.

A safety buffer of additional 144 blocks to handle chain reorganizations <i>MUST</i> be taken into account when signaling one or both of the <code>NODE_NETWORK_LIMITED_*</code> service bits. Current Bitcoin-Core pruned full nodes guarantees a minimum of 288 blocks, thus allowing to signal <code>NODE_NETWORK_LIMITED_LOW</code> with the current minimum configuration.

=== Address relay ===

Full nodes following this BIP <i>MUST</i> relay address/services (<code>addr</code> message) with only one or both of the <code>NODE_NETWORK_LIMITED_*</code> service bits set.

=== Network health (optional) ===

Peers following this BIP <i>SHOULD</i> connect a limited amount of their available outbound connections to peers signaling one or both of the <code>NODE_NETWORK_LIMITED_*</code> service bits if they expect to request less blocks than the signaled number.

Full nodes that completed the initial block download <i>SHOULD</i> switch a low percentage of their outbound connections made to peers signaling <code>NODE_NETWORK</code> to peers signaling one or both of the <code>NODE_NETWORK_LIMITED_*</code> service bits (ideally, they should choose <code>NODE_NETWORK_LIMITED_LOW</code>).

=== Risks ===

Pruned peers following this BIP may consume more outbound bandwidth.

Light clients (and such) who are not checking the <code>nServiceFlags</code> (service bits) from a relayed <code>addr</code>-message may unwillingly connect to a pruned peer and ask for (filtered) blocks at a depth below their pruned depth.

== Compatibility ==

This proposal is backward compatible.

== Reference implementation ==

* https://github.com


== References ==

== Copyright ==
This work is placed in the public domain.
