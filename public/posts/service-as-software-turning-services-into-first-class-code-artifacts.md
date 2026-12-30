---
slug: service-as-software-turning-services-into-first-class-code-artifacts
title: "Service as Software: When the Software Does the Work"
description: How enterprises are moving from Software as a service to Service as software
author: Vijay Thirugnanam
coverImage: ""
type: kb
createdTime: 2026-10-28T00:10:43.977Z
updatedTime: 2026-10-28T00:35:37.155Z
chatId: d389b909-275c-45c0-aff2-d19dd8165f0e
redirects: []
---
For twenty years, the deal behind software was simple: a vendor builds a tool, you pay per seat, and your people use it to get work done. Salesforce didn't close your deals. Zendesk didn't answer your tickets. QuickBooks didn't do your books. The software helped, but a human did the work.

That deal is changing. A growing group of companies is selling **the work itself**: a resolved support ticket, a booked meeting, a reconciled ledger, a reviewed contract. The idea has a name that flips the old acronym: **Service as Software**.

## From tools to outcomes

The simplest way to see the shift is to compare what you buy:

| | Software as a Service (SaaS) | Service as Software |
|---|---|---|
| **What you buy** | Access to a tool | A finished piece of work |
| **Who does the work** | Your employees | AI agents (with human oversight) |
| **How you pay** | Per seat, per month | Per task, per outcome, or a hybrid |
| **Market it competes for** | IT and software budgets | Labor and outsourcing budgets |
| **What success looks like** | Adoption and usage | Work completed correctly |

That last row matters most. Global spending on software is large, but spending on services — customer support, accounting, legal work, IT operations, recruiting, sales development — is many times larger. Investors such as Foundation Capital and Decibel have argued that this is the real opportunity: AI agents don't just win software budgets, they go after the much bigger pool of money businesses spend on people and outsourced services.

## Why it's happening now

Three things came together:

1. **Agents that can finish tasks.** Language models no longer just draft text. With tool use, memory, and better reasoning, they can carry a task through several steps: read the ticket, look up the order, issue the refund, update the CRM, and close the loop.
2. **Moving from pilots to production.** 2024 and 2025 were years of demos and experiments. In 2026, trend reports from firms like SADA describe agentic software taking over categories of service work that companies used to staff with large teams. A Salesforce benchmark cited by Belitsoft says the average company now runs about 12 AI agents, and expects that to reach 20 by 2027.
3. **Pricing that matches the value.** If the software does the work, charging per human seat makes less sense, since the whole point is that you need fewer seats. That pressure is pushing vendors toward new pricing models.

## The pricing experiment

Pricing is where Service as Software becomes concrete, and where it is still unsettled.

- **Outcome-based pricing** charges only when the work succeeds, such as per resolved conversation. Customer support is the leading example. Intercom's Fin, Sierra, and Decagon all price around resolutions, and Zendesk introduced outcome-based pricing for its AI agents. HubSpot moved its Customer Agent and Prospecting Agent to outcome-based pricing in April 2026.
- **Usage-based pricing** charges per action, per token, or per task attempted. It is still the most common model by far.
- **Hybrid pricing** combines a platform fee with usage or outcome charges. This is fast becoming the default.

The data here is messy. Billing platform Orb reports that only about 4% of the companies it sampled use pure outcome-based pricing, while other vendor surveys put the figure closer to 20%. The fair takeaway is that outcome pricing gets the headlines, but **hybrid models are what most companies actually ship**. Outcome pricing works best where the "outcome" is easy to define and verify, such as a closed ticket or a booked meeting. It is much harder for fuzzy knowledge work.

## Where it's working today

Service as Software is furthest along in work that is high-volume, repeatable, and easy to measure:

- **Customer support.** The clearest case. Zendesk has projected that AI agents will handle more service interactions than humans, and Intercom reports a 76% average resolution rate for Fin.
- **Sales development.** AI SDRs that research prospects, write outreach, and book meetings.
- **Finance and back office.** Bookkeeping, invoice processing, collections, and reconciliation.
- **IT and security operations.** Alert triage, access requests, and routine remediation.
- **Legal and compliance.** First-pass contract review, document classification, and regulatory checks.

The pattern: start where a mistake is cheap and a result is easy to check, then move up toward higher-judgment work as trust grows.

## Is SaaS dead?

No, and the "SaaS is dead" takes are overstated. Deloitte's 2026 predictions describe SaaS vendors building agent platforms on top of their existing products, with the bigger change being in *how* software is bought rather than whether it exists. Propel Software argues that SaaS is far from dead and coexists with AI agents.

A more accurate picture is that SaaS becomes the **foundation** that Service as Software runs on. The agent still needs a CRM, a ticketing system, and an accounting ledger, which are the systems of record. What changes is who uses them: more and more often, it's an agent rather than a person.

## What this means for builders

If you're building a product right now, a few lessons stand out:

- **Sell the job, not the feature.** Customers don't want "an AI-powered inbox." They want their inbox handled. Frame your product around the work it removes.
- **Measure outcomes from day one.** If you can't show a resolution rate, accuracy, or time saved, you can't price on value, and you can't earn trust.
- **Design for human-in-the-loop.** The best Service as Software products make it easy to review, approve, and correct the agent. Autonomy should grow over time instead of being assumed on day one.
- **Own a narrow workflow end to end.** Doing one job completely beats doing ten jobs halfway. Vertical focus also makes outcomes easier to define.
- **Watch your margins.** When you sell outcomes, you carry the cost of failed attempts and model usage. Unit economics matter more than they did with seat-based SaaS.

## What this means for buyers

- **Compare against labor cost, not software cost.** The right benchmark is what the work costs today with people or an outsourcing partner.
- **Define "done" in the contract.** Outcome pricing only works if both sides agree on what counts as a successful outcome.
- **Keep oversight.** Decide which decisions need a human sign-off, and audit the agent's work regularly.
- **Plan for the people side.** Service as Software changes roles more than it simply removes them. Teams shift from doing the work to supervising, handling exceptions, and improving the system.

## The bottom line

Service as Software is the idea that software can deliver finished work instead of just tools for doing it. In 2026 it has moved from a venture-capital thesis to a real, if uneven, market. Customer support is leading, pricing is still being worked out, and SaaS isn't going away so much as becoming the layer that agents work on.

The open questions are about trust, accountability, and economics: Who is responsible when the agent gets it wrong? How do you price work that is hard to measure? And how fast will organizations let agents move from assisting to acting? The companies that answer those questions well will define the next era of software, or more precisely, of services.

---

### Sources and further reading

- [A New Frontier: Service-as-Software, powered by AI Agents](https://dannguyenhuu.substack.com/p/a-new-frontier-service-as-software)
- [Service as Software powered by AI agents (Decibel)](https://www.decibel.vc/articles/service-as-software-powered-by-ai-agents)
- [The dawn of Agents as a Service (Citi Ventures)](https://www.citi.com/ventures/perspectives/opinion/agents-as-a-service-evolution.html)
- [2026 Technology Trends (SADA)](https://sada.com/?p=82931)
- [SaaS and AI agents (Deloitte 2026 TMT Predictions)](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/saas-ai-agents.html)
- [Belitsoft report: 2026 AI agent trends](https://www.barchart.com/story/news/1163379/belitsoft-report-2026-ai-agent-trends-enterprises-run-12-ai-agents-on-average-but-half-work-alone)
- [Propel identifies 2026 business and technology trends](https://www.propelsoftware.com/news/propel-identifies-2026-business-and-technology-trends)
- [HubSpot moves to outcome-based pricing for some Breeze AI agents (MarTech)](https://martech.org/hubspot-moves-to-outcome-based-pricing-for-some-breeze-ai-agents/)
- [Zendesk offers outcome-based pricing for AI agents](https://futurecio.tech/zendesk-first-in-the-cx-industry-to-offer-outcome-based-pricing-for-ai-agents/)
- [2026 state of AI agent pricing models (Orb)](https://www.withorb.com/blog/2026-state-of-ai-agent-pricing-models-trends-and-whats-working)
- [AI customer service agent pricing comparison (Intercom)](https://www.intercom.com/learning-center/ai-customer-service-agent-pricing-comparison)
