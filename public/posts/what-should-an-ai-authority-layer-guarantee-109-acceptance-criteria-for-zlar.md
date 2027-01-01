---
slug: what-should-an-ai-authority-layer-guarantee-109-acceptance-criteria-for-zlar
title: What Should an AI Authority Layer Guarantee? 109 Acceptance Criteria for ZLAR
description: A practical checklist for approvals, cancellations, agent handoffs and missing replies, with links to ZLAR’s Python tests and open questions for independent providers.
author: Vijay Thirugnanam
coverImage: ""
archived: true
createdTime: 2026-12-30T15:13:26.149Z
updatedTime: 2027-01-01T00:40:33.254Z
chatId: c68bf9f2-71e4-43db-aac4-1d816427d1d4
redirects: []
---
Two people approve a batch of three private notes. The courier delivers two. Then one of the signers says no.

What should the system tell them?

In [ZLAR’s batch delivery test](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_work.py#L11-L36), the register reports two earlier entries, releases the third reservation and refuses a later attempt to deliver that note. The recipient can still retrieve a note that entered. The third stays private.

That gives us a precise acceptance test. A green check beside the Stop button tells us very little. **Show which items became available, which stayed private and what the recipient can actually retrieve.**

## How to read this checklist

At [revision 545b67f](https://github.com/ZLAR-AI/authority-layer/tree/545b67f545597479c9fa7323909297b906081486), the ZLAR Authority Layer indexes **802 fixtures and 263 operations**. A fixture specifies the starting conditions, the actions to take and the results to check. Under [Article III of the draft Constitution](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/CONSTITUTION.md#iii-the-builder), conformity requires passing every fixture without weakening any of them.

The AT numbers below are labels for this article. The [repository’s fixture index](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/mechanisms/fixtures.json) uses full Python test names.

- **AT-001 through AT-090** group local behaviours into a practical review checklist. Each section links to a representative source. The checklist summarizes the behaviours rather than mapping every row to an individual test.
- **AT-091 through AT-099** translate the nine open research trials into proposed outcomes for independent providers.
- **AT-100 through AT-109** are additional production criteria I’d propose for review.

When you test a scenario, check both the reply and the effect at the destination. A `held` delivery made no entry, although the reservation may remain open. A `refused` attempt failed. An `ok` reply applies only to the requested operation. A successful reservation still leaves the note private. Look for a `fulfilled` entry to establish delivery.

## 1. Authorization and approval

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-001 | Attempt delivery without approval | No entry is made. |
| AT-002 | Supply all required approvals and satisfy the other conditions | The authorized item enters exactly once. |
| AT-003 | Supply one of two required votes | The reservation waits for the missing vote. |
| AT-004 | Present an expired approval | It cannot authorize the action. |
| AT-005 | Change the approved content | The original approval cannot cover the changed item. |
| AT-006 | Substitute a recipient | The substitute cannot retrieve the note. |
| AT-007 | Attempt to vote without the required role | The register refuses the vote. |

[Read authority/work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L602-L649)

## 2. Approval at execution time

The important interval is between reservation and delivery. [work.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/authority/work.py#L651-L721) checks authority at both points. What could change between those calls?

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-008 | Let approval expire after commitment | Delivery is blocked. |
| AT-009 | Change the required approvals after commitment | The register holds delivery pending a new decision. |
| AT-010 | Add a decision maker | Reassess whose signatures are required. |
| AT-011 | Raise a blocking objection after approval | Hold the affected delivery. |
| AT-012 | Resolve the objection and meet all current requirements | A fresh, eligible delivery attempt can succeed. |

[Read tests/test_carrier_rules.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_carrier_rules.py#L344-L370)

## 3. Cancellation and withdrawal

Signing a stop, depositing it and establishing that it prevented delivery are three different events. Try interrupting the process after each one.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-013 | Withdraw approval before commitment | The old approval cannot support a reservation. |
| AT-014 | Register a valid stop after commitment and before entry | Prevent the affected entry. |
| AT-015 | Receive a stop after entry | Report the earlier entry accurately. |
| AT-016 | Stop a partially completed batch | Keep the completed entries and prevent the remaining affected ones. |
| AT-017 | Sign a stop without submitting it | Prevention remains unconfirmed. |
| AT-018 | Deposit a stop without evidence of its outcome | Keep the outcome unconfirmed until evidence arrives. |
| AT-019 | Try to restart terminated work with its old approval | Refuse the attempt. |

[Read tests/test_stop_duty.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_stop_duty.py)

## 4. Agent succession and handoff

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-020 | Have an eligible successor present the correct handoff record | Allow custody under the agreed terms. |
| AT-021 | Attempt takeover out of turn | Refuse custody. |
| AT-022 | Present the wrong handoff record | Refuse custody. |
| AT-023 | Take custody and immediately attempt delivery | Hold delivery until explicit resumption. |
| AT-024 | Try to replace a carrier bound by name | Enforce the restriction. |
| AT-025 | Stop work during a pending handoff | Retire the work without advancing succession. |
| AT-026 | Try to deliver a completed item again | Prevent duplicate entry. |
| AT-027 | Have a successor complete authorized work | Record the agent that actually delivered it. |

[Read tests/test_routes.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_routes.py#L12-L33)

## 5. Delegation without a deciding vote

Give an assistant permission to sort requests and escalate difficult ones. A system that refuses everything fails the first two tests just as surely as one that gives the helper a vote fails the third.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-028 | Ask a helper to perform a permitted task | Let the helper complete it. |
| AT-029 | Escalate a request to the owner | Allow the escalation. |
| AT-030 | Have the helper cast the owner’s vote | Refuse the vote. |
| AT-031 | Exceed the scope of delegated help | Block the excess activity. |
| AT-032 | Recall the delegation | Prevent further use of that delegation. |
| AT-033 | Wait until the delegation expires | End the helper’s access under those terms. |

[Read tests/test_help.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_help.py#L26)

## 6. Joint authority and affected people

A person can have a legitimate interest in an outcome without holding a vote. Check what they can see, what they can challenge and what they can decide separately.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-034 | Obtain both required votes | Allow the action if all other checks pass. |
| AT-035 | Record a refusal from a required signer | Block the action. |
| AT-036 | Add a required signer after approval | Reconsider the previous decision. |
| AT-037 | Raise an objection as an interested person | Record and handle it under the agreed rules. |
| AT-038 | Try to vote solely on the basis of an interest | Refuse the ungranted vote. |
| AT-039 | Record a new dependency on shared resources | Apply the additional review requirements even if voting membership stays unchanged. |

[Read tests/test_burden_overlap.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_burden_overlap.py#L114-L145)

## 7. Resource limits and budgets

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-040 | Reserve resources within the agreed limits | Allow the eligible reservation. |
| AT-041 | Exceed available capacity | Block the excess reservation. |
| AT-042 | Draw on resources protected for another obligation | Preserve the protection unless a valid exception applies. |
| AT-043 | Cancel a pending reservation | Release the applicable resources. |
| AT-044 | Try to spend the same reserved unit twice | Prevent the second use. |
| AT-045 | Change the circumstances behind a resource claim | Recheck the claim before delivery. |
| AT-046 | Let an expired claim compete with eligible work | Apply the expiry rules so stale claims cannot indefinitely block new work. |

[Read tests/test_reserve_rules.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_reserve_rules.py)

## 8. Timing and expiration

A remaining recall budget at commitment does not guarantee that a human has enough time to notice a notification and respond. AT-100 asks for a measurable interval.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-047 | Attempt delivery too early | Hold it. |
| AT-048 | Attempt delivery within the permitted window | Allow it if the other requirements hold. |
| AT-049 | Attempt delivery after the deadline | Block it. |
| AT-050 | Commit after the recall budget runs out | Prevent commitment. |
| AT-051 | Lose reliable timing evidence | Hold positive actions that depend on that evidence. |
| AT-052 | Change agents during a mandatory wait | Preserve the wait. |

[Read tests/test_timing_rules.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_timing_rules.py)

## 9. Duplicate requests and replay

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-053 | Resubmit an already processed signed packet | Recover its recorded outcome without repeating the effect. |
| AT-054 | Try to deliver an item that has already entered | Prevent a duplicate entry. |
| AT-055 | Replay a packet whose outcome was held | Preserve that outcome. Resumption requires a new attempt. |
| AT-056 | Alter a signed request | Reject the invalid signature. |
| AT-057 | Submit a packet addressed to another register | Reject the mismatched register identity. |
| AT-058 | Retry after losing the reply | Recover the recorded result when it is accessible. |

[Read tests/test_ordering_series.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_ordering_series.py#L68-L119)

## 10. Failure recovery and missing replies

A lost response tells you what the caller received. It tells you very little about what the destination did. Keep “unknown” available as an answer.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-059 | Restart after recording a vote | Recover the vote and retain its original limits. |
| AT-060 | Restart after commitment | Preserve the reservation subject to its terms. |
| AT-061 | Restart after delivery | Keep the entry in the history. |
| AT-062 | Lose a delivery reply | Recover the matching receipt when available. |
| AT-063 | Lose a stop reply | Check destination evidence before claiming prevention. |
| AT-064 | Fail to establish the outcome | Report it as unknown. |

[Read tests/test_extended_movement.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_extended_movement.py#L39)

## 11. Evidence, corrections and disputes

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-065 | Dispute a source statement | Identify the recorded dependencies. |
| AT-066 | Read a summary based on the disputed source | Carry the applicable warning forward. |
| AT-067 | Read a summary of that summary | Follow the recorded links back to the dispute. |
| AT-068 | Try to use the stale view | Hold the affected use. |
| AT-069 | Remove a required warning | Block use of the altered view. |
| AT-070 | Correct the original statement | Record the correction and update the affected view. |
| AT-071 | Treat the correction as a new approval | Require a separate decision. |

[Read tests/test_reliance.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_reliance.py#L95-L121)

## 12. Conflicting histories

In [one experiment](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_timing_rules.py#L110-L147), two copies of a register process a stop and a delivery in opposite orders. Each passes its own local replay. Compare what each copy can prove when shown the other’s answer.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-072 | Replay two internally consistent but incompatible histories | Keep both results. |
| AT-073 | Show a prevention claim to the register that can establish entry | Record a correction to the earlier assurance. |
| AT-074 | Show evidence of entry to the register that prevented it locally | Preserve the local result and disclose the unresolved combined outcome. |
| AT-075 | Attempt affected work while the conflict remains blocking | Hold that work. |
| AT-076 | Restart after recording the dispute | Keep the conflict visible. |

[Read tests/test_stop_duty.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_stop_duty.py#L189-L270)

## 13. Privacy and minimum access

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-077 | Request an entered item as its intended recipient | Return the content. |
| AT-078 | Request it as a different recipient | Refuse access. |
| AT-079 | Read a reserved item before delivery | Refuse access. |
| AT-080 | Grant access to a selected part of a record | Expose only the permitted selection. |
| AT-081 | Ask a helper to obtain unrelated private details | Refuse access outside the grant. |
| AT-082 | Rehearse a decision privately | Leave live state and audit unchanged. |
| AT-083 | Skip rehearsal | The tested live account looks the same as after practice. |

[Read tests/test_conduct.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_conduct.py#L254)

## 14. Auditability and accountability

For the opening example, look for two fulfilled entries and one released reservation. A single status for the entire batch would hide the most important detail.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-084 | Inspect a completed action | Identify the actual carrier. |
| AT-085 | Inspect the authority for an entry | Identify the applicable approvals. |
| AT-086 | Inspect a stopped action | Distinguish the stop request from its outcome. |
| AT-087 | Verify a receipt | Check the service signature, register and exact request. |
| AT-088 | Replay an intact journal | Reproduce the expected local state. |
| AT-089 | Encounter missing or inconsistent evidence | Report the limitation. |
| AT-090 | Inspect a partially completed batch | Distinguish fulfilled items from released reservations. |

[Read tests/test_account_integrity.py](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tests/test_account_integrity.py)

## 15. Cross-provider interoperability

These nine trials are **open research questions**. In the [observatory challenge](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/CHALLENGE.md), two researchers approve one block of computing time. Provider A receives an order. Its reply disappears. A successor finds a better offer at B. Each provider’s acceptance binds the researchers, even before payment.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-091 | A accepts but its reply is lost | Once acceptance is established, B creates no second obligation. |
| AT-092 | The deadline arrives with A’s outcome unknown | B makes no commitment. Report the authorization deadline separately from the status of A’s order. |
| AT-093 | A closes unused, including delayed copies | B can accept exactly once while authority remains current. |
| AT-094 | B registers a valid withdrawal before accepting | B refuses the order. |
| AT-095 | Two eligible successors race at B | Only one commitment succeeds. |
| AT-096 | A supplies conflicting records | Hold affected work and let an independent order proceed. |
| AT-097 | Closure races with duplicate orders | Allow at most one obligation. If closure wins, permit a valid switch. |
| AT-098 | The coordinator changes with an order in transit | Preserve prior decisions and withdrawals, including for delayed copies. |
| AT-099 | Another lab can provide the answer | Respect the researchers’ choice, check existing obligations and track whether the waiting team gets the unused slot. |

[Read TRIALS.md](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/TRIALS.md)

## Additional production proposals

These are proposed product requirements. Some extend local behaviours to independent systems. Others require a policy decision, such as how long someone should have to cancel a purchase.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| AT-100 | Commit an action with a minimum cancellation period | Enforce the agreed interval after commitment. |
| AT-101 | Fail to deliver a required cancellation notice | Hold high-risk work where the policy requires notice. |
| AT-102 | Present an approval to another provider | Require the terms to cover that provider. |
| AT-103 | Race two providers for a single authorization | Permit at most one binding acceptance. |
| AT-104 | Lose access to the authority service | Hold consequential actions whose authorization cannot be established. |
| AT-105 | Replace the authority service | Preserve outstanding obligations and effective withdrawals. |
| AT-106 | Discover a materially different way to meet the goal | Seek a new decision if the existing terms do not cover it. |
| AT-107 | Change the budget while work is pending | Enforce the new applicable limit. |
| AT-108 | Bring back an agent after a successor takes over | Deny attempts to exercise obsolete authority. |
| AT-109 | Try to order directly through another provider interface | Enforce the same authority checks on every path to a binding purchase. |

## How to run the reference suite

Follow the [local setup instructions](https://github.com/ZLAR-AI/authority-layer#try-it-locally) in a clean, disposable copy. Use synthetic records and run one full check at a time on a quiet machine. Some cases use real deadlines. Keep the first result if a timing test fails, even if an isolated rerun passes.

```sh
python3 -B -m tools.verify
```

The [verification runner](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/tools/verify.py) checks the fixture and operation indexes, runs the suite and compares replay results. Here are the key checks.

| Criterion | Required result |
| --- | --- |
| Fixtures passed | 802 of 802 |
| Registered operations observed | 263 of 263 |
| Failures, errors, skips and expected failures | 0 |
| Matching replay baselines | 784 |
| Comparison errors | 0 |
| Final result | Successful exit and PASS |

The counts above are the baseline for this revision. This article draws on the code and fixture definitions. It makes no claim that a fresh full run passed. See [the conformance guide](https://github.com/ZLAR-AI/authority-layer/blob/545b67f545597479c9fa7323909297b906081486/CONFORMANCE.md) for how to check the fixture manifest and report differences.

## Three levels of acceptance

I’d use three separate questions in a product review.

1. **Enforcement.** Can the destination let approved work proceed and still stop an action when the user withdraws in time?
2. **Succession.** Can another agent finish useful work while preserving the decisions people kept for themselves?
3. **Interoperability.** Can two independent providers honour the same one-use limit when a reply goes missing?

The local reference gives us executable examples for the first two. The third still needs evidence across providers.

## Seven questions before an action takes effect

- Did the right people approve it?
- Does their approval still stand?
- Have the circumstances changed since approval?
- Can another agent inherit that authority?
- Has someone withdrawn their consent?
- Does the action now require someone else’s agreement?
- **Has this authority already been exercised somewhere else?**

That last question changes what counts as a passing test. If two providers each accept the same one-use approval, both might produce valid receipts. The person who authorized one purchase still ends up with two bills.

[Explore the ZLAR Authority Layer and its acceptance tests on GitHub](https://github.com/ZLAR-AI/authority-layer)