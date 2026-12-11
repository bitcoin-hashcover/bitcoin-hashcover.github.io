---
subtitle: A proposal to safeguard Bitcoin from an ECC break with minimal risk.
updated: Dec 10 2026
---

An important step for Bitcoin is generalizing its security beyond the lifetime of a
single crypto system. While we are not aware of any substantiated evidence for an ECC
break, caution and planning are still reasonable.

**Hashcover** is a proposal that prepares Bitcoin for the possibility of an ECC weakness
in the least invasive way.  It is a subset of [an earlier
proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade) by
other Bitcoin developers.

Our view is that Bitcoin would be better served by a smaller, simpler proposal that
gives users more flexibility to manage a potential migration to new crypto systems.

A chief goal is to retain the existing security guarantees and
functionality of Bitcoin in a new context where hash-based signature schemes can be
used in an opt-in manner for **additive security**.

## Philosophy

1. The most minimal change that solves for a possible secp256k1 failure is the right
   approach.
2. ECC could still be very useful even under weakened security.
3. P2MR is a useful concept in its own rite.
4. Other cryptographic schemes can be considered over time, and shouldn't be jammed
   into this "fix" on a hunch.
5. Making use of a hash-based signature schemes should not force users to do anything
   else.

## Details

Hashcover is a simple proposal that implements two changes in Bitcoin:

1. Pay-to-merkle-root (`P2MR`): a way to
   efficiently hide script trees under a hashed value.
2. [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md)
   signature verification: a compact hash-based signature
   scheme that is quantum-resistant.
   - The specific opcode format and execution semantics are TBD.

There will be no other major changes included in the proposal.

The authors see this as the most direct, lowest risk, and least intrusive
route to adding a new crypto system to Bitcoin's consensus.

## Roadmap

- Develop initial implementation and any accompanying BIPs
    - [`bitcoin-hashcover/bitcoin`](https://github.com/bitcoin-hashcover/bitcoin)
    - [`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin)
- Test comprehensively
- Wait for further need / community consensus

## What's wrong with the other proposal? {#whats-wrong}

The authors believe that the first proposal to introduce SHRINCS spending
suffers from a few shortcomings, even after [the restoration of secp256k1]().

### The tripwire

The "tripwire" is a complex, novel design with unclear motivations.

Even if secp256k1 suffers a weakness and the tripwire is broken, it doesn't necessarily
mean that secp is useless. On the contrary, the likely case is that even large
amounts can still be kept under that scheme safely, as well as existing systems that
rely on its use like MuSig2 or layer 2 constructs.

The witness size for SHRINCS is very large, making it expensive to use. If the tripwire
falls, users will be forced into that regime in many cases unnecessarily. Scripting
ability with hash-based signatures is also limited.

The tripwire's purpose is also unclear; some authors indicate that it is actually just
a motivational tool used to try to get wallet authors to build in SPHINCS
spend paths, rather than actually be used.

### P-521 ECC

The inclusion of P-521 ECC seems unnecessary at this time, and can be done separately if needed.
It may also not be the right ECC primitive to "upgrade" to. Thought should be
put into [potentially generalizing](https://x.com/GrapheneOS/status/2130889592043929944)
the Koblitz curve that we have now to a larger field size.

### Preformatted leaf structure

The preformatted leaf structure is complicated and not clearly motivated.

### A simpler path

We believe that simply giving users a new SHRINCS verification opcode in
the familiar Bitcoin script context has a number of benefits: it simplifies this change,
wallet implementors retain optionality, and any number of existing scripting capabilities
can make use of P2MR.

## Implementation philosophy {#implementation}

We have forked the Core repository, and will keep the repo consistent with the
[`bitcoin/bitcoin`](https://github.com/bitcoin/bitcoin) upstream.
We're interested in a minimal, rebaseable code fork.

## Get involved

If you are an engineer with strong PoW on (or near) a Bitcoin implementation,
we'd love your help editing BIPs, testing implementations, and building
infrastructure.  Get in touch.

::: sigs
- [@jamesob](https://github.com/jamesob)
- [@reardencode](https://github.com/ReardenCode)
- [Rijndael](https://github.com/rot13maxi)
- [@portlandhodl](https://github.com/portlandhodl)
- [avg_gary](https://github.com/EthnTuttle)
:::
