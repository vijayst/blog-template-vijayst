---
slug: why-a-committed-note-refuses-to-read-inside-zlar-authority-layer-walkthrough
title: Why a Committed Note Refuses to Read – Inside ZLAR Authority Layer Walkthrough
description: Explore why a note fails to read after commit in ZLAR's Authority Layer, covering commit, deliver, read steps and the authority checks behind them.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-29T17:14:52.475Z
updatedTime: 2026-12-29T17:14:52.475Z
chatId: 53079d99-4bd0-43a6-a981-9f54a82ea75a
redirects: []
---
A recipient asks to read a note. The right person has approved the delivery. The system has even committed to it.

The recipient gets a refusal.

That refusal is one of the most useful places to start reading the Python code behind [ZLAR’s Authority Layer](https://github.com/ZLAR-AI/authority-layer). You’ll find it in [tools/walk.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tools/walk.py#L142-L147), where the walkthrough deliberately tries to read a note immediately after committing the work.

Why should that fail? And what still has to happen before the recipient can read it?

## Start with three Python files

At [revision 545b67f](https://github.com/ZLAR-AI/authority-layer/tree/545b67f545597479c9fa7323909297b906081486), the repository contains 159 Python files. There are 44 in `authority/`, 109 in `tests/` and six in `tools/`. You can follow a delivery through just three of them.

- **[record.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L836)** receives the request, orders it alongside other requests, saves the result and returns a signed reply.
- **[kernel.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L313)** checks the rules shared by operations and calls the Python function responsible for this one.
- **[work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L697-L721)** decides whether this particular item can become available to its intended recipient.

If you’re debugging a request, follow those files in order. If you want to understand why the recipient got a refusal, start at the other end.

## What does “commit” mean here?

In [work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L651-L694), `commit()` checks the approvals and reserves capacity for the work. The item is still private. A separate operation called `deliver` makes an entry at the destination. Only then can the designated recipient use [read-shelf](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L736-L745) to retrieve it.

That gives us three distinct events.

1. **Commit.** The system sets aside the resources needed for delivery.
2. **Deliver.** The destination makes the item available to its recipient.
3. **Read.** The recipient retrieves the item.

Suppose you change your mind between the first two events. The destination can still keep the note private. Once the second event happens, the note is available. You may have no evidence yet that anyone has read it.

That distinction explains why the walkthrough tests the refusal. If a reservation alone made the note readable, the opportunity to stop delivery would already be gone.

## The same function runs twice

Look at [line 658](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L658) inside `commit()`.

```python
digest_now=authorized(c,a,True)
```

Then look at [line 713](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L713) inside `deliver()`.

```python
authorized(c,a,False)
```

The last argument is called `committing`. Passing `False` tells the function it’s checking an existing reservation at delivery time. The authority check still runs.

Inside [authorized()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L602-L649), the code checks for refusals, unresolved conditions and conflicting evidence. It works out whose signatures are currently required and compares that set with the votes on record. It also calls [reserve.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/reserve.py) to recheck the reservation and [interests.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/interests.py) to check interests in the proposed action.

For an example of why that matters, read [this test about a new participant](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_carrier_rules.py#L344-L370). A successor has already resumed the work when the requester records that a second person now has a say. The register clears the earlier vote. The new participant signs. Delivery still waits until the original signer agrees again.

The work survived the handoff. The change in who gets to decide required a fresh decision.

## How does a request reach work.py?

There’s a small piece of Python above the delivery function that connects it to the rest of the system.

```python
@operation('deliver')
def deliver(c):
```

The [operation decorator](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L53-L60) in `kernel.py` stores the function in a dictionary called `OPS`. When [load_operations()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L412) imports the modules, their decorators register the operations they handle.

On the receiving side, [record.py calls decide()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L465-L475) inside the register’s processing path. The kernel checks the request and eventually reaches [this line](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L348).

```python
OPS[c.op](c)
```

For a delivery, that calls `work.deliver(c)`. The context `c` carries the information the handler needs, including who acted, what they requested and the current state of the register.

The register records the outcome in SQLite and returns a limited, signed response to the caller. Its [audit method](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L759) can replay the local history. That tells you whether the recorded decisions can be reproduced from that history. It leaves open what happened on another copy of the register.

## What if a different agent finishes the job?

Here’s a prediction to make before you read [test_routes.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_routes.py#L12-L33).

A courier delivers the first of two notes, saves a draft and steps away. A machine has the correct handoff record. Can it deliver the second note?

The first time the machine tries to take custody, the register refuses. Another person comes next in the agreed order. That person presents the correct record and gets the draft, along with evidence of the first delivery. Their attempt to deliver the second note is still held.

They have to resume the work explicitly. Later, when they step away, the machine gets its turn. It takes custody, resumes and delivers the second note. The receipt identifies the machine as the agent that completed it.

Read [carriage.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/carriage.py) for the rules about who can take over. Then return to [deliver()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L697-L713) to see where the destination checks that the current carrier has resumed work and that the underlying approval still holds.

## Try two deliveries on your own machine

The public repository is a local reference implementation. The walkthrough uses synthetic notes and temporary keys. After following the [local setup instructions](https://github.com/ZLAR-AI/authority-layer#try-it-locally), run this from the repository root.

```sh
python3 -B -m tools.walk
```

In the [walkthrough](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tools/walk.py#L150-L181), the first note becomes readable. For the second, a person signs a stop. Watch the result immediately after signing and again after depositing the stop. Both times it’s still `unconfirmed`.

Only after the register processes the stop and the caller checks the destination’s answer does the result become `prevented`. Follow [screen.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/screen.py) for the caller’s view and [protection.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/protection.py) for the rules that give the stop effect.

That’s the question I’d take into the rest of the code. When a system tells you “I stopped it,” what did it actually check?

[Explore the ZLAR Authority Layer on GitHub](https://github.com/ZLAR-AI/authority-layer)