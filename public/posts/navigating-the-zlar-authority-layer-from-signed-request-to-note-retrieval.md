---
slug: navigating-the-zlar-authority-layer-from-signed-request-to-note-retrieval
title: "Navigating the ZLAR Authority Layer: From Signed Request to Note Retrieval"
description: Learn how five key Python files in the ZLAR Authority Layer guide a delivery from request approval to recipient access, and which line can halt it.
author: Vijay Thirugnanam
coverImage: ""
archived: true
createdTime: 2026-12-29T17:18:43.107Z
updatedTime: 2027-01-01T00:40:59.042Z
chatId: a413dd05-2566-4a41-bdf5-ff38ade84066
redirects: []
---
Where do you start when you open the [ZLAR Authority Layer repository](https://github.com/ZLAR-AI/authority-layer) and find 159 Python files?

Start with a question you can follow through the code. **If I approve a delivery now and change my mind before it happens, which line of Python can still stop it?**

This guide follows one delivery from a signed request to the moment a recipient can retrieve a note. The links point to [revision 545b67f](https://github.com/ZLAR-AI/authority-layer/tree/545b67f545597479c9fa7323909297b906081486) so you can read the same code even as the project changes.

| Directory | Python files | What you’ll find |
| --- | ---: | --- |
| `authority/` | 44 | The local register, decision rules and tools for participants |
| `tests/` | 109 | Behavioural tests and their supporting code |
| `tools/` | 6 | Walkthroughs and verification tools |

## 1. The five most important Python files

If you have ten minutes, open these five files. Each answers a different question about the same delivery.

| File | Question |
| --- | --- |
| [work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py) | Can this particular note be delivered now? |
| [kernel.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py) | Which rules apply to the incoming request? |
| [record.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py) | What did the destination receive, decide and record? |
| [protection.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/protection.py) | Who can stop the work, and what does a stop affect? |
| [carriage.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/carriage.py) | Who can take over if the current agent steps away? |

The code uses the word *carrier* for the person or machine carrying out the work. A *register* is the local system that receives requests, enforces the rules and keeps a history of its decisions.

## 2. How the files fit together

Imagine a courier trying to deliver a note. The courier sends a signed request. The register has to decide whether to make that note available to its intended recipient.

```text
Signed delivery request
    |
    v
record.py   Receives the request and orders it
    |
    v
kernel.py   Checks common rules and selects a handler
    |
    v
work.py     Checks the carrier, approvals and timing
    |
    v
record.py   Saves the outcome and signs a reply
```

This is a simplified view of a successful request. A request can also be held or refused along the way.

The relationship between files matters most when something changes. A stop handled by `protection.py` can change the state that `work.py` checks on the next delivery attempt. A handoff handled by `carriage.py` can change which agent may make that attempt.

## 3. work.py — Where a delivery becomes possible

Open [authorized()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L602) first. It checks for refusals, unresolved conditions, conflicting destination evidence and outstanding appeals. It works out whose signatures are required and compares that set with the votes on record.

Here’s how the main functions fit together.

| Function | Responsibility |
| --- | --- |
| [review()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L389) | Show the proposed work for review |
| [yes()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L432) | Record a vote for the proposal |
| [authorized()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L602) | Check whether the current approvals and conditions allow the work |
| [commit()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L652) | Reserve capacity for the approved work |
| [deliver()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L698) | Check one item and admit it at the destination |
| [release()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L726) | Release a reservation |
| [shelf()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L737) | Let the designated recipient retrieve an admitted item |
| [new_person()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L802) | Record a change in who is affected |

The most revealing detail is a function call that appears twice. During commitment, [line 658](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L658) reads:

```python
digest_now=authorized(c,a,True)
```

During delivery, [line 713](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L713) reads:

```python
authorized(c,a,False)
```

That last argument is named `committing`. Passing `False` means the system is checking a delivery against an existing reservation. It still checks authority.

**The time between those two calls is time in which someone can change their mind.**

## 4. kernel.py — How Python finds the right function

Above the delivery function in `work.py`, you’ll see this code.

```python
@operation('deliver')
def deliver(c):
```

The [operation decorator](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L53-L61) puts the function into a dictionary called `OPS`. When [load_operations()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L412) imports the modules, their decorators register the names they handle.

| Operation in the request | Handler |
| --- | --- |
| `yes` | `work.yes()` |
| `commit` | `work.commit()` |
| `deliver` | `work.deliver()` |
| `read-shelf` | `work.shelf()` |

The kernel’s [process()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py#L313) function checks common requirements, including whether it recognizes the operation. It eventually reaches one short line.

```python
OPS[c.op](c)
```

If `c.op` is `deliver`, that line calls `work.deliver(c)`. The context `c` carries the request, the identity of the actor, timing information and the current state.

You can use this pattern to explore the rest of the repository. Pick an operation from a test and search for its name inside an `@operation` decorator.

## 5. record.py — What the destination can establish

Two requests arrive close together. A courier wants to deliver the note. The person who approved it wants to stop it. Which one took effect first?

The [Register class](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L178) orders operations under a lock and uses SQLite transactions to keep a durable local history. Follow [the call to kernel.decide()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L465-L475) to see where the register hands the decision to the kernel.

Three methods are especially useful when reading the code.

- `submit()` processes a request and produces a service receipt.
- [response()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L836) builds a signed reply limited to what the caller should see.
- [audit()](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L759) replays the recorded history to check whether the local decisions can be reproduced.

That last word, *local*, matters. Two copies of a register can each replay their own history successfully and still disagree about a delivery. Section 10 points to the test that demonstrates this.

## 6. protection.py — What it takes to stop an action

Suppose you press Stop and the screen immediately tells you the delivery was prevented. What would the screen need to know to make that promise?

ZLAR separates three events.

1. You sign a request to stop the work.
2. You deposit that request at the destination.
3. The destination processes it and reports what happened to the item.

[screen.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/screen.py) handles the person’s side of signing a stop and checking the answer. The `Entrance` class in [record.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py) lets protective requests be deposited separately. [The stop handler](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/protection.py#L136) applies the rules at the register.

A signature can establish that someone requested a stop. The destination still has to establish whether the note had already become available.

## 7. carriage.py — What a replacement agent inherits

In [the two-transfer test](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_routes.py#L12-L33), a courier delivers the first of two notes, saves a draft and steps away. A machine has the correct handoff record. Can it take over immediately?

The register refuses. Another person comes next in the agreed order.

That person presents the correct record and receives the draft and the history of the first delivery. Their attempt to deliver the second note is held. They still have to resume work explicitly.

Later, that person steps away. The machine takes custody, resumes work and delivers the second note. The receipt identifies the machine as the agent that completed the delivery.

Read [the custody and resumption handler](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/carriage.py#L266) alongside [the delivery checks](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L697-L713). One file manages the handoff. The other checks that the agent trying to deliver is the current carrier and has actually resumed the work.

## 8. The supporting modules

When you encounter a new question, these are the files I’d open next.

### Who agreed to the rules?

- [terms.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/terms.py) defines and validates the operating terms.
- [enrollment.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/enrollment.py) brings participants and their chosen terms into the register.
- [codec.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/codec.py) handles serialization, signatures and encrypted local files.

### Who else might be affected?

- [reserve.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/reserve.py) tracks claims on shared resources.
- [interests.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/interests.py) handles interests in a pending action. Someone can have grounds to object without having a deciding vote.
- [assistance.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/assistance.py) lets a named helper assist with requests while keeping the decision with the person entitled to make it.

### What can someone learn afterwards?

- [evidence.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/evidence.py) tracks statements, their dependencies and disputes.
- [account.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/account.py) builds a dated account of commitments and outcomes.
- [faces.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/faces.py) limits which details appear in a caller’s reply.

## 9. Follow two deliveries from start to finish

Open [tools/walk.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tools/walk.py#L142-L181). The walkthrough uses two separate reservations so you can compare what happens to each note.

| Step | First note | Second note |
| --- | --- | --- |
| Approval and reservation | Succeed | Succeed |
| Read immediately after reservation | Refused | Refused |
| Before delivery | The delivery window opens | A stop takes effect |
| Delivery attempt | Succeeds | Refused |
| Recipient tries to read | Receives the note | Refused |

The first refusal is worth pausing over. Even an approved, reserved note remains private. The destination can still prevent disclosure at that stage.

For the second note, the walkthrough checks that the stop remains `unconfirmed` after signing and after deposit. Only after the register processes the request and the caller checks its answer does the result become `prevented`.

Finally, a separate process reopens the register and compares the recovered audit with the original.

## 10. Tests worth reading

Each of these tests changes one part of the story. Try predicting the outcome before looking at the assertions.

| Test | Question to follow |
| --- | --- |
| [test_work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_work.py#L11) | What happens if two items have already entered when someone stops a batch of three? |
| [test_routes.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_routes.py#L12) | Can the next agent continue as soon as it takes custody? |
| [test_carrier_review.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_carrier_review.py#L6) | Can an operator substitute a carrier when the approved terms bind the choice? |
| [test_carrier_rules.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_carrier_rules.py#L372) | What happens to a pending handoff if the holder ends the work? |
| [test_reliance.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_reliance.py#L95) | Who hears about a dispute over the source of a summary? |
| [test_timing_rules.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_timing_rules.py#L110) | Can two locally consistent histories disagree about whether delivery occurred? |
| [test_stop_duty.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_stop_duty.py#L189) | What should the register report when it sees evidence that conflicts with its own? |
| [test_burden_overlap.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_burden_overlap.py#L114) | Can a new dependency on shared resources change the review requirements? |

## 11. A practical reading order

I’d read the repository in three passes.

**First, follow one outcome.** Start with `tools/walk.py` and `tests/test_work.py`. Write down when the note becomes readable and when a stop can still prevent delivery.

**Next, trace the decision.** Read `work.py`, `kernel.py` and `record.py`. Find the two calls to `authorized()`, the operation dictionary and the transaction that records the outcome.

**Finally, change one fact.** Read `protection.py` and `carriage.py` to see what happens when someone withdraws approval or changes agents. Follow the references into `terms.py`, `codec.py` and `evidence.py` when you need to understand a particular rule, signature or disputed fact.

By the end of those three passes, you should be able to pick a request from a test and follow it all the way to the signed reply.

## 12. What the repository implements today

ZLAR is a local reference implementation. It lets you examine signed requests, decisions, handoffs and replayable records using synthetic examples.

The register controls whether a note becomes available through its own collection. That gives it a concrete place to enforce a stop. An independent provider would need to enforce the relevant decision at its own point of commitment. The [observatory challenge](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/CHALLENGE.md) explores what happens when two providers could each accept an order and one reply goes missing.

To try the local example, follow the [setup instructions](https://github.com/ZLAR-AI/authority-layer#try-it-locally) in a disposable copy and run this command from the repository root.

```sh
python3 -B -m tools.walk
```

Look for `readable` and `releasedWithoutEntry`. Each should be one. Together they answer the question we started with. One note reached the point where its recipient could retrieve it. For the other, someone still had time to change their mind.

[Explore the ZLAR Authority Layer on GitHub](https://github.com/ZLAR-AI/authority-layer)