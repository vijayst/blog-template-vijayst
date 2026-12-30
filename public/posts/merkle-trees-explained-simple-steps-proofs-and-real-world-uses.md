---
slug: merkle-trees-explained-simple-steps-proofs-and-real-world-uses
title: "Merkle Trees Explained: Simple Steps, Proofs, and Real‑World Uses"
description: Learn how Merkle trees work, from building hashes to verifying items with tiny proofs, and see their role in Bitcoin, Ethereum, Git and airdrops.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-07T17:29:18.666Z
updatedTime: 2026-12-07T17:29:18.666Z
chatId: ab23d913-0008-4abb-9114-c0ba798f1ce8
redirects: []
---
# Merkle Trees, Explained with Examples

A Merkle tree lets you prove that one item belongs to a big list by sharing just a few hashes, not the whole list. It shows up in Bitcoin, Ethereum, Git, and token airdrops. Here's how it works, step by step.

## Building a tree

Say you have four payments: A, B, C and D.

1. Hash each one: `hA`, `hB`, `hC`, `hD`. These are the **leaves**.
2. Hash them in pairs: `hAB = hash(hA + hB)` and `hCD = hash(hC + hD)`.
3. Hash the pairs together: `root = hash(hAB + hCD)`.

```
            root
          /      \
       hAB        hCD
      /   \      /   \
    hA    hB   hC    hD
```

The **root** is one small fingerprint of all four payments. If any payment changes, even by one cent, its hash changes, every hash above it changes, and so does the root.

## Proving that one item is in the list

Suppose you only know the root, and I want to prove that payment C is in the list. I send you C plus two hashes, `hD` and `hAB`. You then:

1. Compute `hC` from C.
2. Compute `hash(hC + hD)` to get `hCD`.
3. Compute `hash(hAB + hCD)`.

If the result matches the root, C is in the list, and you never saw A, B or D.

This scales well. A list of a million items needs only about 20 hashes in a proof, because each level of the tree halves the list.

## Where the proof comes from

Whoever builds the tree keeps the whole tree. Only the root is published, for example in a smart contract.

To make a proof for C, the builder starts at C's leaf and collects the **sibling** at each level on the way up. C's sibling is D, so it takes `hD`. One level up, `hCD`'s sibling is `hAB`, so it takes that. Because the builder holds the full tree, this is just a lookup. It then hands C plus `[hD, hAB]` to whoever needs to claim it.

The proof also has to show the order of each pair, because `hash(hC + hD)` isn't the same as `hash(hD + hC)`. So a proof either marks which side each sibling sits on, or carries the item's position (C is index 2), from which the left and right choices follow. Many libraries skip this by sorting each pair before hashing it.

The person submitting the proof doesn't work anything out. They just pass along the item and its proof, and the verifier checks it against the root.

## Where the tree is stored

There's no special Merkle database, and the data doesn't need to be secret or trusted. Every proof is checked against the root, so fake or tampered data simply fails.

You don't even have to store the whole tree. Keeping just the leaves is enough, because anyone can rebuild the rest in milliseconds.

The common choices are:

- **A JSON file** on S3, a CDN, or GitHub. Most airdrops publish one file listing each entry and its proof.
- **A regular database** such as Postgres or Redis, with one row per leaf. This suits an app that keeps adding batches.
- **IPFS or Arweave**, which are public storage networks that don't depend on any one company. You can even publish the file's content hash next to the root, so people know where to find the data.
- **With each claimant.** Each person keeps their own item and proof, like a receipt.

What matters most is availability. If the only copy lives on one company's server and that company disappears, nobody can produce a proof anymore.

## Adding a new item

What happens if you add a fifth payment, E? The root changes, so you have to publish a new root, and some of the old proofs stop working.

With five leaves, E has no partner, so the tree grows a level. Systems handle an odd leaf differently. Bitcoin pairs it with a copy of itself, and many libraries just carry it up unchanged. With the carry-up approach:

```
                 new root
               /          \
           hABCD           hE
          /      \
       hAB        hCD
      /   \      /   \
    hA    hB   hC    hD
```

Here `hABCD` is the old root, and the new root is `hash(hABCD + hE)`.

In practice:

- **The published root** has to be updated. On a blockchain this costs gas and needs access control, or anyone could add items.
- **Old proofs break.** C's old proof `[hD, hAB]` now reaches the old root, not the new one, so it needs one more step, `hE`. Most designs regenerate every proof after a change.
- **E's proof** is just `[hABCD]`.

If items get added often, a common fix is a **fixed-depth, append-only tree**. You start with, say, 32 levels where every empty slot holds a known "zero" hash, then fill leaves from left to right. A contract can update the root itself in about 32 hashes per insert. Ethereum's staking deposit contract works this way.

A simpler option is to keep each batch separate. Each new batch becomes its own tree with its own root, so old roots and proofs never change.

## Where you'll see Merkle trees

- **Bitcoin and Ethereum** put the Merkle root of each block's transactions in the block header. A light wallet can check that a transaction is in a block without downloading the whole block.
- **Airdrops and allowlists.** A contract stores only the root of 10,000 eligible addresses. To claim, you send your proof and the contract checks it. Storing 10,000 addresses on chain would be far more expensive.
- **Git** uses a similar tree of hashes over files and folders, so changing one file changes the commit hash.

## The short version

A Merkle tree turns a big list into one small root. Anyone holding the root can check whether an item is in the list with a short proof made of sibling hashes. The full list lives off chain, anywhere you like, and the root is the only thing that has to be trusted.
