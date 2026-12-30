---
slug: zlar-authority-layer-managing-multi-assistant-booking-consent
title: "ZLAR Authority Layer: Managing Multi‑Assistant Booking Consent"
description: Explore how ZLAR's Authority Layer ensures safe handoffs between AI assistants, preventing duplicate flight bookings while respecting user approvals.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-28T19:48:02.211Z
updatedTime: 2026-12-28T19:55:51.895Z
chatId: dd727015-3ee3-4c09-a969-c77435dcf274
redirects: []
---
You ask an AI agent to book one flight. It submits the booking, but the airline never replies. You switch to another assistant. Within seconds, it finds a cheaper seat that gets you home an hour earlier.

Should it book the flight?

The new assistant knows your budget, has your payment details, and can see the entire conversation. What it can’t see is whether the first airline issued a ticket.

**You authorized one booking. Changing assistants didn’t authorize a second.**

That’s the problem behind [ZLAR’s Authority Layer](https://github.com/ZLAR-AI/authority-layer).

## Why is it called the Authority Layer?

As AI agents become more capable, we are giving them access to increasingly powerful tools. They can write software, manage infrastructure, negotiate with suppliers, make purchases, and communicate on our behalf.

An AI agent might have the credentials, tools, and intelligence to execute an action. But several questions remain.

- Did the right people approve it?
- Does their approval still stand?
- Have the circumstances changed since approval?
- Can another agent inherit that authority?
- Has someone withdrawn their consent?
- Does the action now require someone else’s agreement?

These are questions of **authority**.

And authority deserves its own architectural layer.

## Where does the Authority Layer fit?

Consider four distinct responsibilities in an autonomous system.

| Layer | Question |
|---|---|
| Intelligence | What should we do? |
| Capability | Can we do it? |
| **Authority** | **Are we still authorized to do it?** |
| Execution | How do we make it happen? |

Let's apply this to our flight booking example.

**Intelligence** evaluates the available flights, compares prices, considers your preferences, and recommends the best option.

**Capability** gives the agent access to the airline’s booking system, your payment method, and the tools required to complete the purchase.

**Authority** establishes whether the agent is still permitted to make that purchase, under what conditions, and on whose behalf.

**Execution** completes the booking, issues the ticket, and returns a confirmation.

Each of these responsibilities can change independently.

Imagine you decide to take the train instead and withdraw your approval.

The flight is still a good deal. The agent’s credentials still work. The airline can still issue the ticket.

What changed?

**Your decision.**

An autonomous system needs a way to respect that decision, even when everything else remains technically possible.

## Why traditional access control isn't enough

Most software systems already have authentication, permissions, access tokens, and role-based access control.

These mechanisms provide important foundations. Autonomous delegation introduces additional questions about the circumstances under which an action may take effect.

Consider the difference between these two permissions.

> This agent can access my bank account.

And:

> This agent can pay this particular supplier up to $1,000, before Friday, provided my business partner still agrees and the invoice hasn't already been paid.

The second involves a specific purpose, financial limits, time constraints, joint authority, and the current state of the transaction.

Now imagine replacing the agent halfway through the process.

Which permissions should transfer? Which decisions need to be revisited? What happens if your business partner withdraws approval during the handoff?

The Authority Layer gives these questions a place in the architecture.

## Authority must survive a change of intelligence

Today, you might use one AI assistant. Tomorrow, another model might be faster, more capable, less expensive, or better suited to your needs.

Should changing your AI provider require you to surrender control over your existing decisions?

Ideally, you should be able to change:

- Your AI model.
- Your AI provider.
- Your autonomous agent.
- The operator managing that agent.
- Eventually, the infrastructure enforcing your authority.

Your decisions should remain yours throughout that transition.

A successor agent should be able to continue authorized work when the terms permit succession. It should also respect the restrictions, withdrawals, and obligations that came before it.

Possessing the previous agent’s conversation history does not automatically grant the right to act.

## What happens when someone else gets a say?

One of ZLAR’s local tests starts with a delivery that someone has already approved. A successor takes over the work. Then the requester records that a second person’s agreement is required.

The register clears the old vote.

When the successor tries to deliver, the register holds the item. The second person signs, and delivery still waits.

Only when the original signer agrees again under the new terms does the item become available.

The successor keeps the work already done. Both people get to decide under the circumstances that now apply.

This is an important property of delegated autonomy. An earlier approval may become insufficient when the people affected by a decision change.

## The last moment where a decision can still matter

When should an autonomous system check whether an action is authorized?

Checking when the agent receives its instructions is useful. But hours, days, or even months might pass before the action takes effect.

During that time, circumstances can change.

ZLAR explores a principle of checking authority at the last point where the destination can still refuse the action.

For a flight booking, that would be before the airline commits you to the purchase.

For a payment, it would be before the transaction becomes irreversible.

For a confidential document, it would be before the recipient gains access.

Once an action has taken effect, withdrawing permission may no longer undo its consequences.

## What if nobody knows whether the action happened?

Let's return to the missing flight confirmation.

Waiting could cost you the cheaper seat. Booking immediately could leave you paying twice.

Giving the new assistant a more powerful reasoning model or a larger context window won't resolve that uncertainty.

What would help is a way for the first airline to establish that it closed the request without issuing a ticket and that even a delayed copy of the request can no longer go through.

With that assurance and your approval still current, the second assistant could act.

Coordinating authority across independent providers remains an open research problem. It is one of the more interesting questions that ZLAR invites people to explore.

## The larger ambition behind ZLAR

Much of the progress in artificial intelligence is measured by what machines can accomplish.

There is another question worth asking.

**As intelligence becomes more powerful, do people become more free?**

Can we delegate increasingly complex work while retaining the ability to change our minds?

Can we replace an AI provider without losing control of our ongoing commitments?

Can several people work together through autonomous agents while preserving their individual and collective decision-making rights?

Can someone affected by an autonomous decision have a meaningful opportunity to object?

These questions are central to ZLAR.

The ambition is to make intelligence interchangeable while preserving human authority.

## Explore the open-source implementation

ZLAR is available as a public, open-source reference implementation. It uses synthetic records and executable tests to explore delegation, succession, withdrawal, conflicting evidence, and the enforcement of authority.

It is a candidate for public review, with several open research questions.

**[Explore ZLAR — The Authority Layer on GitHub](https://github.com/ZLAR-AI/authority-layer)**

You can also start with [six scenarios that invite you to predict what should happen](https://github.com/ZLAR-AI/authority-layer/blob/main/questions.json) before looking at the implementation.

You might agree with the results. You might discover that an assumption deserves to be challenged. You might even find a simpler way to solve the problem.

Ultimately, the idea behind the Authority Layer is simple.

**Intelligence can be delegated. Authority remains with the people who hold it.**
