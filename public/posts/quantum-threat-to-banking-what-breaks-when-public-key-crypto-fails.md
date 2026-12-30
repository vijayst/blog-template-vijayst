---
slug: quantum-threat-to-banking-what-breaks-when-public-key-crypto-fails
title: "Quantum Threat to Banking: What Breaks When Public-Key Crypto Fails"
description: Explore how a quantum computer would shatter RSA/ECC in banks, exposing logins, apps, payments, and interbank messaging while symmetric crypto stays safe.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-11-30T19:49:47.091Z
updatedTime: 2026-11-30T19:57:50.330Z
chatId: 71641047-6ff1-4877-9236-b8943c689830
redirects: []
---
Almost every secure interaction with a bank, including logging in, paying with a card, sending a wire and signing a mortgage, depends on public-key cryptography. Today that means RSA and elliptic-curve cryptography (ECC). A large enough quantum computer running Shor's algorithm would break both.

When that happens, what actually breaks at a bank? The rule is simple:

> **Anything that relies on public-key cryptography (RSA, ECC) breaks. Anything that uses only symmetric cryptography (AES, HMAC) or hashing survives.**

The rest of this post walks through what that rule means for a typical large bank.

## Customers

| Area | What breaks | Consequence |
|---|---|---|
| **Website and online login** | TLS certificates (RSA or ECDSA) can be forged | A fake bank website with a valid padlock. Anyone who can sit on the network path, such as public Wi-Fi, a compromised router or a hijacked DNS record, captures passwords and sessions |
| **Mobile app** | Certificate pinning: the attacker can work out the private key behind the pinned public key | The app's last line of defense against fake servers fails |
| **App updates** | App-store and code signing, which uses RSA or elliptic curves | Malicious "bank" updates could look genuine |
| **Recorded traffic** | Connections that used the classical key exchange only (older apps, APIs, partner links) | Years of recorded sessions can be decrypted: account numbers, balances, transfers |
| **Sessions and tokens** | JWTs signed with RSA or elliptic curves | Forged logins to any account, with no theft needed |
| **Passkeys** | Signatures can be forged, but only with the user's public key | Exposed only if the bank's stored public keys leak |

The recorded-traffic row is the "harvest now, decrypt later" threat. An adversary can record encrypted traffic today and decrypt it once a quantum computer exists. Browsers and major web platforms have already moved to a hybrid post-quantum key exchange (X25519 + ML-KEM), which protects new connections. Older clients, internal APIs and partner links often haven't.

## Cards and ATMs

| Area | What breaks | What survives |
|---|---|---|
| **Chip cards (EMV)** | The card's offline authentication uses RSA, so cloned cards could pass offline checks | Online authorization uses a symmetric cryptogram (3DES or AES), so the bank's real-time approval still catches clones |
| **ATMs** | Remote key loading, which sends ATMs their keys over RSA, so new keys can be intercepted | PIN encryption itself is symmetric; it's safe as long as the keys inside were loaded safely |

Card payments come out better than most systems, because the critical check, the online authorization, never relied on public-key cryptography.

## Between banks

| Area | What breaks | Consequence |
|---|---|---|
| **Interbank messaging and large-value payment systems** | The PKI that signs payment messages | Forged payment instructions could look genuine |
| **Payment networks and processor connections** | Mutual TLS and signed messages | Impersonating a bank or a processor |

Forged messages between banks are the most serious risk to the financial system as a whole. These networks move very large sums, and they rely on signatures to know who sent an instruction.

## Inside the bank

| Area | What breaks |
|---|---|
| **Email** (DKIM, S/MIME) | Spoofed emails from the bank's own domain pass authentication checks, which makes phishing much easier |
| **VPN and SSH** | Remote access can be impersonated |
| **Signed contracts** (mortgages and similar e-signatures) | Past signatures no longer prove who signed. A borrower could say "that wasn't me," and the bank couldn't prove otherwise |
| **Code signing, internal PKI, smart cards** | Fake software and fake identities are trusted |

The signed-contracts row is easy to overlook. Breaking a signature scheme doesn't just enable new forgeries. It also undermines every signature already made, because a valid signature no longer proves that the key holder made it.

## What still holds

- **Data stored encrypted with AES:** databases, disks, backups. The exception is where an AES key was itself wrapped with RSA and an attacker has that wrapped copy.
- **Passwords stored as hashes.**
- **Symmetric message authentication:** HMAC, and MACs between hardware security modules.
- **The card network's online authorization cryptograms.**

## What it adds up to

Encrypted storage mostly holds, but **identity collapses**. The bank can't prove who it is to its customers, partners or its own systems, and it can't trust anyone else's proof either.

## What Post-Quantum Cryptography Already Keeps Safe

Post-quantum cryptography has so far made one thing safe: **eavesdropping no longer works**. Data traveling between up-to-date apps and up-to-date services stays private, even if someone records it today and gets a quantum computer later. In plain terms:

### On the web

With current Chrome, Safari, Firefox or Edge, on sites hosted by Google, Cloudflare, Vercel, AWS and similar:

- **Your login cookie** can't be read off the network.
- **Your bank login**, meaning the password you type, can't be read off the network.
- **What you see on your bank's site**, such as balances, statements and transfers, can't be read by someone recording the traffic.
- **Forms you fill in** (addresses, card numbers, messages) stay private on the way.

### Messaging

- **iMessage** (Apple's PQ3) and **Signal** keep your chats private, even ones recorded years earlier.

### For IT staff

- **SSH sessions** with current OpenSSH, used to log into servers, stay private.

### The limit

All of this applies only when both ends are up to date. An old browser, an old app, or a service that hasn't upgraded doesn't get the protection.

It also protects privacy, not identity. Your cookie can't be read in transit, but a quantum attacker could still set up a convincing fake website, because website certificates haven't moved to post-quantum yet. That's the next step of the migration.


## The way forward

The replacements already exist. NIST has standardized post-quantum algorithms built on lattice problems, which no known quantum algorithm solves efficiently:

- **ML-KEM** (key exchange): already deployed in browsers and major web platforms.
- **ML-DSA** and **SLH-DSA** (signatures): the slower part of the migration, because certificates, hardware security modules, smart cards and payment networks all have to change.

Governments are setting deadlines. US guidance calls for deprecating RSA and ECC by 2030 and disallowing them by 2035, and other countries have similar timelines. Regulators increasingly expect banks to have migration plans.

The hardest part isn't changing the algorithm. It's **finding every place that uses RSA or elliptic curves**: in applications, vendor products, hardware, partner connections and decades-old systems. Banks that start that inventory now will be the ones ready when the time comes.
