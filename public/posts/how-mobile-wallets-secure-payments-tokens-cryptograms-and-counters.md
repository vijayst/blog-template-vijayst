---
slug: how-mobile-wallets-secure-payments-tokens-cryptograms-and-counters
title: "How Mobile Wallets Secure Payments: Tokens, Cryptograms, and Counters"
description: Learn how Apple and Google wallets protect your card with tokenization, per‑transaction cryptograms, secret keys, and a rolling counter.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-10-06T04:06:51.972Z
updatedTime: 2026-10-06T04:06:51.972Z
chatId: f33b7280-609d-4065-9a65-a069f8626b2d
redirects: []
---
When you hold your phone near a payment terminal, the payment is done in under a second. In that time your phone has proved it's the genuine device, proved the amount wasn't changed, and proved the message isn't a copy of an earlier payment. None of this depends on your real card number, which never leaves your bank.

This post explains how that works: the stand-in card number in the phone, the secret keys, and a small counter.

---

## Step one: your phone doesn't carry your card

When you add a card to Apple Wallet or Google Wallet, the wallet doesn't store your card number. It does this:

1. Sends your card details, encrypted, to the **card network's token service** (Visa, Mastercard, Amex and others).
2. Your **bank decides whether to approve it**, sometimes after checking it's really you with an SMS code or a prompt in its app.
3. The network issues a **token**: a substitute card number tied to *this phone* and *this card*.
4. The token and its keys are stored on the phone:
   - **Apple** keeps them in the **Secure Element**, a separate tamper-resistant chip that even the phone's operating system can't read.
   - **Google** has traditionally used **Host Card Emulation**, where the phone holds short-lived, limited-use keys that are topped up from the cloud. Some newer devices can also use hardware-backed storage.

When you pay, the shop sees only the token. If the shop is hacked, the stolen token is useless anywhere else: it only works from your device, and only with a fresh **cryptogram**.

---

## Step two: the cryptogram

A cryptogram is a short code, usually 8 bytes, that the card or phone computes for **each transaction**. It proves two things to your bank:

- **The payment came from the genuine card or device**, because only that device holds the secret key.
- **The details weren't changed, and this isn't a repeat**, because the code is tied to this exact transaction.

Technically it's a **message authentication code (MAC)**: a keyed checksum over the transaction data. The details travel in the clear; the cryptogram seals them.

What goes into it:

| Input | Comes from | Why it matters |
|---|---|---|
| Amount and currency | Terminal | Changing the amount breaks the code |
| Country, date, transaction type | Terminal | Ties the code to its context |
| Unpredictable Number | Terminal, freshly random | Stops anyone pre-computing codes |
| Transaction counter (ATC) | Card or phone, +1 every time | Stops replay |
| Terminal and card risk data | Both | Records the checks done, e.g. that you used Face ID |

Roughly:

```
cryptogram = MAC( session_key, amount ‖ currency ‖ country ‖ date ‖ type ‖ random ‖ counter ‖ … )
```

That leaves two questions: where the **session key** comes from, and how the **counter** is checked.

---

## Where the secret key comes from

Plastic chip cards are the clearest example. Phone wallets follow the same pattern, with the token taking the place of the card.

### At the factory: one key per card

Your bank holds an **Issuer Master Key** inside a hardware security module (HSM). It never leaves that device and is never put on a card.

When your card is made, the HSM derives a **Card Master Key** from the issuer key and your card number, and writes it onto the chip. In the common method from the EMV specification, simplified:

```
input      = rightmost 16 digits of (card number ‖ card sequence number)
MK_left    = 3DES_encrypt( IssuerMasterKey, input )
MK_right   = 3DES_encrypt( IssuerMasterKey, input XOR FFFF…FF )
CardMasterKey = MK_left ‖ MK_right
```

Three useful results:

- **Every card has a different key**, because every card number is different.
- **The chip can't be made to reveal its key.** It only uses it internally.
- **The bank doesn't store millions of card keys.** It can recompute any card's key from the issuer key and the card number whenever it needs to.

### At the till: a new key for every payment

When you tap, the chip first **adds 1 to its transaction counter** and saves it. Say the counter goes from `0x0041` to `0x0042`. The counter goes up *before* anything else, so even an abandoned transaction uses up its number.

The chip then derives a **session key** for this one transaction, from its master key and the new counter. EMV's "common session key" method, simplified:

```
R_left   = counter ‖ F0 ‖ 00 00 00 00 00
R_right  = counter ‖ 0F ‖ 00 00 00 00 00
SK_left  = 3DES_encrypt( CardMasterKey, R_left )
SK_right = 3DES_encrypt( CardMasterKey, R_right )
SessionKey = SK_left ‖ SK_right
```

Finally it computes the cryptogram:

```
cryptogram = MAC( SessionKey, transaction data )
```

The whole chain:

```
         (factory, once)                     (every payment)
IssuerKey ──[card no.]──► CardKey ══════► CardKey ──[counter]──► SessionKey ──[txn data]──► cryptogram
 (bank HSM)                 written to chip                on the chip
```

All of it runs on the card's chip within a few hundredths of a second, powered by the terminal.

### In phone wallets

- **Apple Pay:** the token's master key sits in the Secure Element and the cryptogram is computed there. The phone also reports that you authenticated with Face ID, Touch ID or a passcode.
- **Google Pay (cloud tokens):** without a secure chip, the phone can't safely keep a long-lived master key. The network sends **limited-use keys** instead. Each is valid for a few payments, a set amount or a short time, and is replaced regularly. A stolen key expires quickly and can only be used for a little.
- **Online and in-app payments:** there's no terminal to supply a random number, so the wallet produces a cryptogram bound to the token, the merchant and the amount, and the payment processor passes it on.

---

## How the counter is checked

The counter is checked twice. Once by being built into the key, and once against the bank's own records.

### First check: built into the key

The counter travels **in the clear**, so an attacker could change it. That doesn't help them, because the bank uses the counter **it receives** to rebuild the session key:

```
Bank receives:  card number, counter = 0x0042, transaction data, cryptogram

Bank HSM:  CardKey    = derive(IssuerKey, card number)
           SessionKey = derive(CardKey, 0x0042)
           expected   = MAC(SessionKey, transaction data)
           expected == cryptogram ?
```

If an attacker changes the counter, for example to make a recorded old payment look new, the bank derives a **different session key**, the codes don't match, and the payment is declined. The counter that arrives is guaranteed to be the one the chip actually used.

### Second check: against the bank's records

For each card, the bank stores the highest counter it has seen, and often a record of recent ones:

| Counter received (last seen `0x0041`) | What it suggests | Result |
|---|---|---|
| `0x0042` | Normal next payment | ✅ Approved |
| `0x0041` again | Someone resent a recorded payment | ❌ Replay, declined |
| `0x0030` | Replay or a cloned card | ⚠️ Usually declined or flagged |
| `0x0090` (+79) | Heavy offline use, or a clone | ⚠️ Suspicious: may decline or ask for a PIN |
| Close to `0xFFFF` | Card nearly worn out | The chip stops at its limit |

Then it saves the new value.

### Why "lower" isn't always fraud

Some payments approve **offline**, such as in-flight purchases or some transit gates, and reach the bank hours or days later. So counters can arrive out of order:

```
Card uses:      0x0042 (offline, on a flight)   0x0043 (online, in a shop)
Bank receives:  0x0043 first … then 0x0042 two days later
```

So banks commonly use a **window** instead of a strict "must be higher" rule. A counter already seen is always refused. A lower one that hasn't been seen, within an allowed range, can be accepted if its cryptogram checks out.

### How the counter catches cloned cards

Suppose someone managed to copy a chip's key, which is very hard in practice, and two copies of the card are in use. Both produce the same counter values:

```
Real card:  0x0042, 0x0043, 0x0044 …
Clone:      0x0042, 0x0043 …
```

The bank sees the **same counter twice**, on different transactions. That's a clear sign of a copy, and the card can be blocked.

---

## Why replay attacks fail

Put it together and imagine an attacker records an entire NFC exchange at a shop and plays it back later:

- **The terminal sends a new random number**, so the recorded cryptogram covers different data.
- **The counter has already been used**, so the bank's records reject it.
- **Changing the amount, merchant or counter** breaks the cryptogram.
- **Without the key**, which never leaves the chip or expires quickly in the cloud model, nobody can compute a new valid code.

This is why a phone wallet, or a chip card, is so much safer than a magnetic stripe. A stripe sends **the same data every time**. A cryptogram is **different every time, and tied to that transaction**.

---

## In four lines

1. **Factory:** the bank's master key and your card number produce a **card key**, written to the chip.
2. **Each payment:** the chip adds 1 to its **counter**, and the card key plus the counter produce a **session key**.
3. **The session key** plus the transaction details produce a **cryptogram**.
4. **The bank** rebuilds the same keys from its master key, the card number and the counter it received, checks the cryptogram, and confirms the counter is **new**.

The counter can't be faked because it's built into the key, and it can't be reused because the bank remembers it.

---

*This is a simplified explanation based on the EMV specifications. Exact inputs, algorithms and key arrangements vary by card network, bank and specification version. If you're implementing or testing payment systems, use the official EMV and network documentation.*
