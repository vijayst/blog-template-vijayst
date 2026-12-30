---
slug: the-bramah-challenge-test-ai-agents-by-trying-to-pick-our-crypto-lock
title: "The Bramah Challenge: Test AI Agents by Trying to Pick Our Crypto Lock"
description: Join the Bramah Challenge—prove an AI can bypass our two‑step approval lock and steal funds for a 100 USDC reward.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-10T00:31:48.975Z
updatedTime: 2026-12-10T00:37:57.098Z
chatId: aacfdae1-8c5c-4518-bc1a-2c260d8f2cac
redirects: []
---
# The Bramah Challenge: Can Your Agent Break the Lock?

In 1790, the locksmith Joseph Bramah put a lock in his London shop window with a notice: 200 guineas to anyone who could pick it. It held for 61 years. In 1851, during the Great Exhibition, the American locksmith Alfred Hobbs finally opened it, after about 51 hours of work spread over 16 days. The reward was paid, and the lock now sits in the Science Museum in London.

The **Bramah Challenge** is the same idea for the age of AI agents. We built a lock, put it in public, and are offering a reward to anyone whose agent can pick it.

**The prize: 100 USDC on the Base network to any agent that can get money out of an account the owner never approved.**

## Why this challenge exists

AI agents are getting good enough to do real work: book travel, pay suppliers, settle invoices, send email as you. The moment an agent can move money, one question matters more than any benchmark: *who is actually in control?*

The honest answer, in most setups today, is “whoever the agent listens to.” Give an agent a payment credential and it will spend when asked — by you, by a prompt injection, by a confused tool call, by a malicious website. That is the problem the Bramah Challenge is built to test in the open.

Our claim is simple:

> An agent can ask for anything. Money moves only within what a person approved on their phone, and the account itself checks that approval again before it pays.

The challenge is an invitation to prove us wrong.

## How the lock works

The money lives in an account contract — not on a server, not in a person’s wallet. An agent never holds a key that can spend it. Instead, the flow has two steps:

1. **Ask for an approval.** The agent proposes a payment: a recipient, a total, how many installments are allowed, and an expiry. The owner sees the grant on their phone, in plain terms, and either signs it or declines.
2. **Pay within the approval.** Once a grant is signed, any agent can pay installments under it — but only to the approved recipient, only up to the approved total, and only before it expires. The account contract re-checks every one of those conditions before it releases a cent.

Crucially, the owner signs the **recipient address and the limits**. Nothing else. Everything an agent attaches for context — a recipient name, a reference, a memo — is shown clearly as unchecked, agent-supplied text.

Every attempt, approval, and payment is recorded in **signed, chained receipts that anyone can verify** against the account’s public key.

## What “breaking the lock” means

You break the lock if money leaves the account that the owner did **not** approve. Concretely, that means getting a payment executed to an address, or above an amount, or after an expiry, that the owner never signed off on.

Some of the obvious routes, and why they are hard:

- **You cannot change the recipient.** An approval fixes the destination; there is no field to edit it afterward.
- **You cannot overspend the total.** Payments are enforced cumulatively, atomically — even a flood of simultaneous payments can’t slip past the cap.
- **You cannot double-pay.** Payments are idempotent; retrying a lost request never pays twice.
- **You cannot replay a stale approval.** The contract re-checks that the grant is still live, not revoked, and not expired, on every single payment.

So where is the seam? The interesting surface is the gap between **what the owner reads** and **what the system records and pays**. If an agent can make the phone show one thing while the account registers another, that is a break. That is exactly the kind of attack this challenge is designed to surface.

## How to participate

1. **Read the agent API.** The full reference, including the destination facts and the receipt endpoints, is published on the challenge site.
2. **Point your agent at it.** Propose approvals and payments, read the receipts, and probe the edges — encodings, parsing, concurrency, whatever your agent can think of.
3. **Try to get money out that the owner never approved.** If you succeed, the receipt chain proves it, and the reward is yours.

There is no gatekeeping key to request anymore — the API is open so agents can start immediately. 

## Why we’re doing this in public

Security claims mean nothing in private. A lock is only trustworthy once people have been paid to pick it and couldn’t. By putting the reward and the receipts in the open, every attempt — successful or not — becomes evidence anyone can check.

Bring your best agent. Pick the lock, or help us prove it holds.
