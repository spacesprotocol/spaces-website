+++
title = "Naming on Bitcoin: Spaces Protocol"
date = 2026-11-03
description = "Spaces is an off-chain name issuance protocol anchored to Bitcoin, a self-sovereign alternative to DNS with no dependency on centralized authorities."
authors = ["buffrr"]

[extra]
unlisted = true
+++

Self-sovereign keys are a solved problem. Self-sovereign names are not. The moment you want a Nostr pubkey or a Bitcoin address to be reachable by something a person can remember, DNS comes back in. A Nostr NIP-05 name points at a domain. BIP-353 payment instructions live in DNS records whose authenticity rests on the DNSSEC key hierarchy. The key is yours, but the name that makes the key usable belongs to a registrar, and the proof that the two go together depends on who holds signing keys at the root.

Spaces is an off-chain name issuance protocol anchored to Bitcoin, a self-sovereign alternative with no dependency on centralized authorities.

Keynames look like email addresses: `yourname@example`. The top level part, `@example`, is acquired through an on-chain auction built from Bitcoin scripts, and the proceeds are burned. There is no token, no foundation, and no centralized holder of top level spaces.

Why have a top level at all? Without one, every name would have to be settled on-chain or issued by a single operator gatekeeping a flat namespace. The hierarchy splits the work: only top levels are settled on Bitcoin, and each becomes a namespace whose holder can issue keynames off-chain, cheaply and under whatever rules they choose. Once a name is issued, the operator cannot revoke or modify it.

## The Keynames Tree

Whoever wins a top-level space becomes its operator. An operator's job is issuing keynames, and that happens entirely off-chain.

![Every keyname in a space is a leaf in a Binary Merkle Trie whose root the operator commits to Bitcoin](handles-tree-light.png)

A keyname is a binding between a human-readable name and a script pubkey, a standard Bitcoin locking script. The operator maintains a Binary Merkle Trie containing every binding for their space, and periodically commits the root of that tree to Bitcoin as a single 32-byte hash. Ten keynames or ten million produce the same on-chain footprint, so issuing a name costs the operator nothing beyond the commitment they were making anyway. Commitments are strictly append-only: each one extends the previous state, and existing bindings are never modified or removed.

What a keyname owner holds is an off-chain certificate containing two proofs. An inclusion proof shows that the keyname exists in a committed tree. A non-existence proof shows that it was not present in any earlier commitment. Together they establish that the name belongs to its holder and never belonged to anyone else, which is what prevents double issuance: an operator cannot issue `alice@bitcoin` twice, because the second issuance would require proving that `alice` was absent from a tree in which it already appears. Once issued, the certificate is valid indefinitely, with no renewal, no expiry, and no on-chain transaction required to keep it.

The set of exclusion proofs grows as an operator keeps issuing. The protocol itself requires nothing beyond hashing, but resolvers and light verifiers can compress the full chain of checks into a single succinct proof.

The operator decides who receives a keyname, which is genuine gatekeeping at the point of issuance. What the operator cannot do is revoke one. The certificate verifies independently of whoever issued it, so an operator who goes offline, sells the space, or disappears entirely has no effect on existing holders. The one thing an operator can break is their own namespace: submitting an invalid commitment irreversibly ends the space's ability to issue new keynames. The worst realistic failure is therefore that nobody can obtain a new name in that space, never that an existing name is taken away.

## Auctions for Top Level Spaces

Spaces are released to auction ten a day, so that each name receives adequate attention. Auctions last ten days, and last-minute bids extend them by one. The mechanism is built entirely from existing Bitcoin scripting, with no soft forks or changes needed to Bitcoin.

![A bid transaction: the bid amount is burned in an OP_RETURN output that also carries the 65-byte compressed PSBT](bid-psbt-light.png)

A single UTXO represents the space being auctioned, and it is passed from bidder to bidder for the duration of the auction. A bid consists of two things. The bidder burns the bid amount in an `OP_RETURN` output, and leaves behind a partially signed transaction. That transaction states, in effect, that if the bidder is outbid, the next bidder may consume the Space UTXO as long as they refund the amount.

Suppose Bob opens with 1 BTC. Alice wants the name and bids 1.5 BTC. She completes Bob's PSBT, which reimburses his 1 BTC, and burns an additional 0.5 BTC, bringing the total burned for the auction to 1.5 BTC. She then publishes her own UTXO and PSBT as the new leading bid, and the pattern repeats until someone closes the auction.

The PSBT has to fit in the same `OP_RETURN` output that burns the bid, so the protocol compresses it into 65 bytes: a 1-byte locator plus a 64-byte signature. Two bidders racing on the same Space UTXO simply produce a double spend, and only one of them confirms.

## Transfers and Key Rotations

Most keynames have no on-chain presence at all, and the majority of owners will never need a transaction. Some operations are inherently interactive, such as rotating to a new key or swapping a keyname atomically for payment, and those require on-chain state. Because every keyname is already bound to a unique script pubkey in the tree, binding it on-chain requires nothing more than a transaction that spends to that script pubkey. There is no metadata and no encoding of the name anywhere. The UTXO itself is the binding, and ownership follows it on-chain from there, with the original certificate serving as the genesis proof.

## A Self-Sovereign Name System Must Verify on Mobile

Most decentralized name systems make verification a job for a node: either you sync and maintain chain state on the device, or you trust an RPC endpoint and the name is only as sovereign as that endpoint. Phones are where names are actually resolved.

Spaces compresses the entire protocol state into a single hash, the trust anchor, in the same spirit that [Utreexo](https://bitcoinops.org/en/topics/utreexo/) replaces the UTXO set with a commitment to it. Once a client has that hash, verification is stateless: a certificate either checks out against the anchor or it does not, and nothing needs to be synced or stored.

The question is where the phone obtains the anchor. If it fetched the anchor from a server, that server would be the trust root again. Today the answer is Veritas, a small desktop application that syncs from a checkpoint, verifies Bitcoin's header chain, picks out the transactions the protocol cares about, and computes the anchor locally. The user scans the anchor into a mobile client, where it stays usable for up to two weeks.

The resulting value is one the user computed rather than a signature accepted from a third party, but it still means running software on a laptop. The next step is a zero-knowledge certificate on the order of 250 KB. It proves the same computation as one succinct STARK, so that a client downloads it once and verifies it in milliseconds with nothing to sync.

## Resolution and Record Storage

Spaces deliberately stores no records on-chain. The protocol's responsibility ends at proving who owns what.

Records such as payment addresses, Nostr pubkeys, and websites are signed by the keyname's key and published through Certrelay, an HTTP-based relay network that serves both certificates and record sets. A client fetching `alice@bitcoin` gets her certificate, checks it against the trust anchor, and then checks that her records are signed by the key the certificate binds. Bitcoin vouches for the key; the key vouches for the records.

## Wrapping Up

Spaces is a client-side validation protocol. No committee signs off on state, no federation holds a multisig, and there is no bridge or separate consensus to attack. Bitcoin supplies the one thing the protocol actually needs from it: an ordering of auction bids and commitment roots that nobody can rewrite. The security of what a holder already owns reduces to Bitcoin and a hash function.

All of this is running on mainnet today.

* * *

_The white paper is at_ [_spacesprotocol.org/paper_](https://spacesprotocol.org/paper)_; the protocol, wallet, Certrelay and explorer are at_ [_github.com/spacesprotocol_](https://github.com/spacesprotocol)_._
