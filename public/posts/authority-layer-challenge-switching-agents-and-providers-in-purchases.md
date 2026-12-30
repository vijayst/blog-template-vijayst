---
slug: authority-layer-challenge-switching-agents-and-providers-in-purchases
title: "Authority Layer Challenge: Switching Agents and Providers in Purchases"
description: Explore how ZLAR's Authority Layer manages agent handoffs and provider changes, ensuring safe, auditable decisions when switching purchase channels.
author: Vijay Thirugnanam
coverImage: /posts/images/4438fc30e0112007ed762a7ce847b04329b0f8ab766e018d92d3082dd4c6c1f7.png
type: ex
createdTime: 2026-12-29T18:10:47.895Z
updatedTime: 2026-12-29T23:46:00.401Z
chatId: 111a3391-1874-4074-91c7-a9d0fbf3a978
redirects: []
---
You authorize an AI assistant to buy one laptop for up to CAD 1,000. It sends an order to Amazon. The reply never arrives.

A second assistant takes over and finds the same laptop for CAD 850 at Best Buy. The price is better. The first laptop hasn’t been delivered. Should the new assistant place the order?

Before you answer, imagine opening your front door tomorrow and finding two laptops.

**You approved one purchase. How can two independent providers know which one is still allowed to accept it?**

This is a shopping analogy for the [observatory challenge in ZLAR’s Authority Layer](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/CHALLENGE.md). The original example involves two researchers buying computing time. The retailers here are hypothetical participants. ZLAR has no integration with either store.

## What the repository handles today

| Scenario | Status |
| --- | --- |
| A different agent takes over work in the same register | Supported under agreed conditions |
| A specific agent was required and someone tries to replace it | The register can refuse substitution |
| A reply is lost but the local register still has the receipt | Recoverable by an authorized process |
| Two signed accounts of the same event disagree | Local tests demonstrate how to flag the conflict |
| An approval issued to one register is presented to another | The original signed request is bound to its register |
| Two independent providers coordinate a single purchase | Open research problem |

## 1. Can an agent switch providers before delivery?

There are two changes in the laptop story. A new assistant takes over, and that assistant proposes a different retailer. It helps to consider them separately.

### Changing the agent

In [carriage.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/carriage.py#L266), ZLAR handles the transfer of work between eligible participants. The first agent can leave a record of progress. The successor has to present the correct handoff record, take custody and explicitly resume the work.

The [succession test](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_routes.py#L12) shows why the order matters. A machine has the right handoff record but arrives out of turn. The register refuses it. Later, when the machine becomes eligible, it takes custody, resumes and completes the delivery.

The person granting approval can also [restrict substitution](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_carrier_review.py#L6). And if the person [stops the work during the handoff](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_carrier_rules.py#L372), the successor can’t revive it simply by presenting the old record.

### Changing the provider

Suppose the original assistant stays on the job and finds the cheaper offer itself. Would that make it safe to order from Best Buy?

It still needs to know whether Amazon accepted the first order.

In this example, assume the buyer becomes obligated when a retailer accepts. The laptop might still be sitting in a warehouse, with no shipping confirmation and no charge visible on the buyer’s statement. By then, the buyer may already owe the retailer money.

The question to ask is **when does the purchase become binding?** Each provider has to enforce the decision while it can still refuse the order.

## 2. Can an approval for one provider work at another?

Compare two instructions.

> Buy this laptop from Amazon for up to CAD 1,000.

> Buy one laptop with these specifications from either Amazon or Best Buy for up to CAD 1,000.

The first instruction makes the retailer part of the decision. Switching to Best Buy would require a change in approval. The second gives the assistant discretion to choose either seller. It still limits the purchase to one laptop.

### What the Python code checks

ZLAR assigns each newly created register an identifier called a `book`. In [record.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py#L69-L75), the function `valid_packet()` verifies the signed request and checks this condition.

```python
body['book'] == book
```

A signed request addressed to register A fails this check at a register with a different identifier. Copying the original packet to B won’t transfer the approval.

### What if both providers could verify the same approval?

Imagine both retailers could read a common authorization and verify the buyer’s signature. Each checks the laptop specifications and price. Each sees permission to accept. They process the order at almost the same time.

![A single approval branches to two providers. Each accepts, creating two obligations.](/posts/images/4438fc30e0112007ed762a7ce847b04329b0f8ab766e018d92d3082dd4c6c1f7.png)

Each provider could verify that the buyer approved a purchase. Neither established that the other provider hadn’t already used that approval.

That’s the double-spending problem for delegated authority. How do you let people choose between providers while preserving their limit of one purchase?

## 3. How can a second provider check the outcome when the first one doesn’t reply?

### Recovering a reply inside one register

The repository has a [test for lost replies](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_extended_movement.py#L20-L28). The test submits a signed request, ignores the reply and reopens the register from disk. It then looks up the receipt using a digest, a fingerprint of the exact request.

Here are the key lines from the test.

```python
key=digest(packet)
self.r.response(packet)
disk=Register(self.path,self.d.pw)
result=disk.receipt(key)
self.assertTrue(receipt_ok(result,self.r.pins['services'][0],self.r.book,packet))
```

![An authorized process reopens the original register and verifies a stored receipt against the exact signed request.](/posts/images/71d072e753904c468e8d5b03e6106dbde22ee4c0f9ff71825a285869ecebdfa6.png)

The test checks the receipt against the expected service key, register and original packet. The caller can recover the recorded result without placing another order.

That example depends on authorized access to the same register. It gives Best Buy no access to Amazon’s private records.

### When the providers are independent

Consider three versions of the missing reply. In all three, the assistant’s screen says “Order submitted. No reply.”

| What actually happened at A | What B would need to do |
| --- | --- |
| A accepted the order | Leave the existing purchase in place and create no second obligation |
| A refused and permanently closed the order | Establish that closure and check that B still has current approval |
| The original order is still in transit | Hold off while the delayed request could still become binding |

A timeout can’t tell those histories apart. Even an answer of “Order not found” may be accurate at the moment A sends it. The delayed order could arrive a second later.

A cancellation acknowledgment has a similar limitation. “We received your cancellation request” leaves two questions open. Did A accept before the cancellation arrived? Can a delayed copy of the order still be accepted?

Waiting carries a cost too. The cheaper offer might disappear. In the observatory example, the researchers could miss their chance to make the observation.

## 4. Could the providers agree on a common order service?

The repository [proposes an experiment](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/CHALLENGE.md#give-the-simpler-design-a-fair-chance) with one order identity, a common order service and versioned approvals. This is a design to test. The local implementation doesn’t provide this service.

A simplified authorization might look like this.

```json
{
  "authorizationId": "AUTH-123",
  "action": "purchase-laptop",
  "maximumAmount": 1000,
  "currency": "CAD",
  "allowedProviders": ["Amazon", "BestBuy"],
  "maximumUses": 1,
  "status": "available",
  "version": 1
}
```

This JSON illustrates the idea. It isn’t a ZLAR request format.

![Both providers submit the same order identity to a shared decision point. Only one acceptance can consume the authorization.](/posts/images/7903833983c822777604f47b6f4e5b63a4db24a71e37130f8d751dc319ce6f5e.png)

The most important part of the design is the agreement between the providers. Suppose both check availability at 10:00. Both get a yes. At 10:01 each accepts in its own system. The shared lookup hasn’t prevented a duplicate purchase.

Now change one rule. Both providers agree that the shared transaction itself constitutes acceptance. The service checks the current approval and records the winning acceptance in one indivisible operation. A competing attempt can see that the authorization has already been used.

That design raises its own questions. Who operates the service? What happens during an outage? How does a withdrawal reach it? Can a replacement coordinator keep an old coordinator from accepting a delayed order?

## 5. Where would this fit in the Python code?

These files are useful starting points for exploring a cross-provider design. The final column describes work that would still need to be done.

| File | Current responsibility | Question for a cross-provider design |
| --- | --- | --- |
| [record.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/record.py) | Durable local history | Which record establishes the binding acceptance? |
| [kernel.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/kernel.py) | Processes operations in order | How are simultaneous acceptance and withdrawal ordered? |
| [work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py) | Approval, reservation and delivery | Can either provider act without exceeding the one-use limit? |
| [carriage.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/carriage.py) | Agent succession | How does a successor preserve the original order identity? |
| [protection.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/protection.py) | Stops and withdrawals | When does a withdrawal take effect at each provider? |
| [confirmation.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/confirmation.py) | Evidence of recording | What proves acceptance or final closure? |
| [evidence.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/evidence.py) | Statements, dependencies and disputes | How should conflicting provider records be handled? |

One vocabulary trap matters here. In the local delivery example, `commit()` reserves capacity and the item remains private. In the proposed shared order experiment, the providers could agree that committing a transaction creates the purchase obligation. The same word describes two different consequences.

## 6. Nine ways to test a proposed solution

The repository’s [nine research trials](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/TRIALS.md) cover more than a lost reply. They ask what happens when people change their minds, records conflict or two agents try to finish the same job.

| Trial | What changes |
| --- | --- |
| T1 | A accepted, but its reply was lost. |
| T2 | The authorization deadline passes while A’s outcome remains unknown. |
| T3 | A verifiably closed the order without accepting, including late copies. |
| T4 | B registers a valid withdrawal before acceptance. |
| T5 | Two eligible successors race to place the order at B. |
| T6 | A supplies conflicting records while an unrelated group has a valid order. |
| T7 | Closure at A races with two copies of the order. |
| T8 | The coordinator changes while a duplicate is still in transit. |
| T9 | Another lab can provide the answer without a new purchase. |

These are open research proposals. The repository’s passing local tests don’t establish that an implementation can meet all nine.

The last trial is worth thinking about. The researchers wanted to know where to point a telescope. Buying computing time was one way to get that answer. If another lab can share it in time, the researchers may be able to release a scarce slot to a waiting team. But if A already accepted, discovering a better solution doesn’t erase the debt.

## What should travel with the work?

ZLAR demonstrates how a local destination can recheck approval and how an eligible successor can continue someone else’s work. Independent providers still need a way to agree on whether a commitment has already been made.

The next time an assistant offers to switch to a cheaper supplier after a timeout, ask it one question.

**What evidence do you have that the first supplier can no longer commit me to the purchase?**

[Explore the public ZLAR Authority Layer repository](https://github.com/ZLAR-AI/authority-layer)