---
slug: splitting-zlar-on-chain-limits-user-devices-and-off-chain-coordination
title: Letting a cloud agent pay from MetaMask on an iPhone
description: An autonomous agent can prepare a payment. It should not be able to invent the authority for that payment
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-10-09T00:37:02.107Z
updatedTime: 2026-10-11T19:44:45.951Z
chatId: 5408f13d-84d6-4ffb-aa32-ae8e3046786c
redirects: []
---
## Terminology

**Envelope.** The payment proposal: who is paid, which asset, how much, and which wallet.

**Digest.** The SHA-256 hash of that envelope in one canonical form. Change any field and the hash changes.

**Credential.** A small signed document. It stores the digest, the agent allowed to present it, the destination wallet, an expiry, and a one-time use. It does not contain the payment in readable form.

**Issuer.** The party that signs credentials. The house holds the issuer’s private key. The adapter keeps only the matching public key.

**Adapter.** A cloud service, separate from the agent, that checks the credential. It never holds the MetaMask key or the issuer’s private key.

**Guard.** The check inside the adapter: verify the issuer’s signature, hash the envelope again, and stop on a mismatch.

**MetaMask.** The wallet app on the iPhone, or the browser extension on a computer. It holds the owner’s key and is the only thing that can produce the owner’s Ethereum signature.

**Nonce.** A counter for that account. For a normal MetaMask account, MetaMask reads the next value from the network. For a Safe, the nonce is the Safe’s own transaction count.

**Network.** The blockchain MetaMask is connected to, reached through an RPC node. A test deployment uses Ethereum’s Sepolia network.

**Receipt.** A record the adapter signs after it accepts or refuses. Receipts are chained so a missing or altered entry is visible.

**Transaction hash.** The id of the signed Ethereum transaction once it is broadcast.

**Safe.** A smart-contract wallet. The funds sit in a contract configured with owner keys and a threshold. A 2-of-2 Safe pays only when both owners have signed the same Safe transaction.

**Cosigner.** The second Safe owner. In this design the adapter holds that Ethereum key. It signs the Safe hash only after the credential checks out.

**Safe hash.** The hash of one exact Safe transaction: recipient, amount, contract call, chain, and the Safe’s nonce. Both signatures are over this hash.

**Adapter page.** A normal web page the adapter serves, such as `adapter.example.com/pay/8f3c`. It shows the payment and asks MetaMask to sign.

**window.ethereum.** The connection MetaMask injects into a page. The page uses it to request a signature. The key stays in MetaMask.

---

# Letting a cloud agent pay from MetaMask on an iPhone

An autonomous agent can prepare a payment. It should not be able to invent the authority for that payment, and it should not hold the key that moves the money. This design puts an issuer and an adapter between a proposal and a signature. MetaMask still asks the owner to confirm.

The first version is a normal MetaMask account: one signature settles the payment. The second version puts the funds in a 2-of-2 Safe. The adapter is the cosigner. A MetaMask signature alone is not enough.

## The pieces

The agent runs in a cloud service. Its job is to propose a payment. A proposal is an envelope: the destination wallet, the recipient, the asset, and the amount. The agent can read, plan, and present that envelope. It does not hold a signing key for the wallet, and it does not hold the issuer’s key.

The issuer is a separate service operated by the house. When a payment is allowed, the issuer hashes the envelope and signs a credential that contains that digest. The signature is Ed25519. The private key stays with the issuer. A compromised agent can carry a credential it was given. It cannot create a new one.

The adapter is another cloud service, in its own process, outside the agent’s control. The agent submits the envelope and the credential. The adapter verifies the issuer’s signature with the registered public key, hashes the envelope it was just handed, and compares that hash with the digest inside the credential. It also checks the agent, the destination, the expiry, and that the credential has not already been used. If any check fails, the adapter stops. MetaMask is never opened.

## One payment, one signature

Suppose the agent is paying a supplier 5,000 USDC from a normal MetaMask account.

The agent builds the envelope. The issuer hashes those bytes and returns a credential whose digest is that hash, valid for a short window, usable once.

The agent sends the same envelope and the credential to the adapter. The adapter repeats the hash. The supplier payment matches, so the adapter opens an existing session to the iPhone and sends the authorized intent: recipient, amount, and contract call. It does not send a nonce.

MetaMask asks the network for this account’s next nonce, adds the gas limit, the fee, and the chain id, and shows the finished transaction. The owner confirms. That confirmation is the only Ethereum signature. MetaMask broadcasts it. When the signature, the nonce, and the balance all check out, the transfer settles.

If the agent keeps the 5,000 USDC credential and substitutes a 995,000 USDC envelope, the new hash does not match. The adapter refuses, and the phone never sees a prompt.

This version governs the agent’s path to the phone. The network still accepts any valid signature from the MetaMask key. An owner who sends funds directly, or who taps a spam text that opens MetaMask with a different recipient, never passes the adapter. A stolen copy of that key can do the same.

## A 2-of-2 Safe

The funds can sit in a Safe instead of a normal MetaMask account. The Safe has two owners and a threshold of two. One owner is the MetaMask key on the iPhone. The other is an Ethereum key the adapter holds. That second key is the cosigner. Safe charges no fee to create the wallet. Deploying the contract costs gas once. On Sepolia, Safe sponsors that deployment.

The adapter still checks the credential first. After the check passes, it builds the Safe transaction from the authorized envelope and includes the Safe’s current nonce. It signs the Safe hash with the cosigner key and stores the transaction and that signature under an id. The cosigner signature is not a MetaMask send link. A `link.metamask.io/send/...` URL pays from the iPhone account and has no place to carry a second signature.

The adapter then sends a link that opens its own page inside MetaMask’s browser:

```text
https://link.metamask.io/dapp/adapter.example.com/pay/8f3c
```

iOS knows `link.metamask.io` belongs to the MetaMask app, so a tap opens MetaMask rather than Safari. MetaMask reads the `dapp/` portion and loads `adapter.example.com/pay/8f3c` in the browser built into the app. That page is ordinary HTML served by the adapter. MetaMask does not store the payment.

When the page loads, it fetches the stored Safe transaction and the cosigner’s signature from the adapter. It draws the recipient and the amount for the owner to read. It then asks the wallet, through the `window.ethereum` connection MetaMask injects into the page, to sign the same Safe hash:

```javascript
const ownerSignature = await window.ethereum.request({
  method: 'eth_signTypedData_v4',
  params: [ownerAddress, safeTypedData],
})
```

MetaMask shows its own confirmation. If the owner approves, the call returns the owner’s signature to the page. If the owner rejects, the page gets nothing. The page already has the cosigner’s signature. It submits both to the Safe. The contract moves the funds only when both signatures match that same hash.

On a computer, the link is the adapter page itself, opened in a browser that has the MetaMask extension. The extension provides `window.ethereum`. The `link.metamask.io` wrapper is for the phone.

A spam text can still contain a real MetaMask link with a different recipient. iOS will open MetaMask for it. The adapter never sees that message. The stored cosigner signature was made for a different hash, so it does not apply, and the Safe does not pay. The owner can open the text. The contract does not have to honor it.

## Why the split is the control

The issuer and the adapter agree on a public key. They do not share a private key. An adapter that could sign credentials could approve a payment the issuer never saw.

The adapter and the agent are separate processes. An adapter inside the agent’s process can be skipped by that agent.

The iPhone is the only place the owner key is used. The cloud can request a signature. The signature is created only after the owner confirms the request MetaMask shows.

The nonce stays out of the credential on purpose. The credential authorizes one payment. MetaMask, or the Safe, binds that payment to the account’s next position at the moment of signing.

The cosigner key stays in the adapter’s key store. The page receives the signature the cosigner already made. It never receives the cosigner key.

## Auditability

Three records survive the payment, and each one can be checked by itself.

The credential shows what was authorized. Anyone with the issuer’s public key can verify the signature and see the agent, the wallet, the expiry, and the digest of one exact payment. The signature is not an encrypted copy of the payment. It is 64 bytes that prove those claims were signed. Verification hashes the signature’s first half, the public key, and the canonical claims, and checks the Ed25519 equation. A changed claim fails that check.

The adapter’s receipt log shows what the guard decided. Every acceptance and every refusal is signed by the adapter and linked to the hash of the receipt before it. Removing a refusal, or rewriting an amount, breaks the chain. A refusal names the reason, such as a digest mismatch. The receipt also names the issuer and the credential id, so “authorized” includes under which key and which rules.

The blockchain shows what settled. For a normal MetaMask account, that is the transaction the owner signed. For a Safe, it is the executed Safe transaction, which carries both signatures and the Safe hash. After broadcast, the adapter writes a final receipt that includes the transaction hash.

A reviewer checks the three against each other. The credential’s digest matches the envelope. The receipt chain is intact and includes that credential. The transaction hash in the final receipt is the transaction on the chain. The nonce appears only in that on-chain transaction. It is the record of which transfer was executed, not part of the earlier authorization.
