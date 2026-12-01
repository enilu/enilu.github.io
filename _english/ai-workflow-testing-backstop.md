---
source_sha256: 014e588d72bcce83332c9e847e878a4cd2b9f6206d785e987d3fc34c95b9606c
title: "We Have AI Now. Why Is Testing Still Left to Pick Up the Pieces?"
date: 2026-12-01
lang: en
translation_key: ai-workflow-testing-backstop
permalink: /en/2026/12/01/ai-workflow-testing-backstop/
description: "Requirements and code arrive faster, yet projects get busier near the finish. How unresolved business rules turn into repeated changes, extra testing and unpredictable delivery dates."
tags: [AI, Teamwork, Requirements analysis, Software testing]
---

With AI now used extensively at work, I have noticed an increasingly obvious problem: things seem to move quickly at the start, but the further we get, the more work there is to deal with.

A product manager quickly drafts requirements with AI. Development begins, and some details turn out to be unclear or some rules conflict. The requirements get expanded and the implementation changes. During testing, more scenarios reveal questions that require another requirements discussion and further development changes.

Eventually, everyone is waiting for testing to give an answer. But before testing can do that, someone has to settle the questions left open earlier.

What initially seemed to save so much time becomes increasingly difficult to estimate near the finish: how much longer will this actually take?
<!--break-->

<img src="/assets/images/2026/ai-workflow-testing-backstop.png" alt="Three colleagues share a workbench; unresolved threads from early blueprints pass through development modules and accumulate beside the tester" style="display:block;max-width:100%;height:auto;" />

*AI-generated conceptual illustration: loose ends left earlier travel downstream.*

## The requirements are written, but some decisions are still open

AI is good at turning an idea into a requirements document. Background, goals, workflows and exception handling can quickly look quite convincing.

But a complete-looking document is still some distance from confirmed business rules.

Consider a hypothetical example: adding order cancellation.

“The user clicks Cancel on the order details page, confirms, and the order status updates.” That is easy to write and easy to turn into a working demo. But can a paid order be cancelled? What about a partially shipped order? Is the coupon returned? If the warehouse starts shipping at the moment the user cancels, which action takes precedence?

Some of these questions require checking the existing system. Others require a decision from the business. AI can propose a plausible answer, but whether it fits the actual business still needs confirmation.

If requirements research gets less time, and the time saved is not spent on those checks, default answers in the document can be mistaken for decisions that have already been discussed.

Development follows them, testing follows them, and only a concrete scenario reveals that people understood different things.

I think one source of confusion is that an unfinished requirement used to have visibly missing pieces. Now the wording can look complete, and it takes careful questioning to identify what is still an assumption.

## The requirements discussion gets busy after testing starts

Returning to order cancellation, development might first get cancellation working for unpaid orders, with a page ready to demonstrate. Testing then covers paid orders, partial shipments and repeated clicks, and has to ask: what should each of these cases actually produce?

Some answers are in the requirements. Others need the product manager to confirm them. Once confirmed, code may need to change, along with the test cases. Previously passing flows must be tested again if they are affected.

Several kinds of work are now happening during the testing phase: verifying the implementation, defining additional business rules, waiting for changes and rerunning regression tests. It all appears to be testing, but these are different activities.

Simply asking testers how many cases remain will miss some of the real constraints on progress. A case may already have been executed, yet cannot be judged as passing or failing because the expected outcome is still undecided.

The more thoroughly testing examines the feature, the more questions may need to go back for discussion. It can look as though testing is taking too long to reach a conclusion, when the rules needed for that conclusion are still being filled in upstream.

## Later decisions affect more completed work

A cancellation rule settled during requirements discussion might take a few sentences to update. Once APIs, screens and data handling are built, changing it means checking all those areas for consequences.

If refunds, inventory and coupons are already integrated, their interactions must be checked again too. After the code changes, the earlier test results cannot simply be carried over.

The work involved in adding a rule late is therefore difficult to judge from the rule alone. It can change work that was already considered complete.

AI can update code quickly, and that helps. But product staff still need to explain the change, developers need to understand its impact, and testers need to organize another round of verification. That time belongs to the project too.

Nor do developers always pass an open question directly to testing. They may fill a gap with their own interpretation so the workflow can move forward. When testing later finds that interpretation does not match the business, the implementation has to be taken apart and adjusted.

Everyone may be busy and trying to move things forward. Yet unresolved decisions are entering the next phase along with the documents and code.

## Why a fast start becomes difficult to estimate

At the start of a project, we usually estimate known features. A cancel button, a status update, an API adjustment and testing do not look especially complicated in isolation.

But business questions discovered later may not have been included in the original estimate. More awkwardly, a newly confirmed rule can change parts that were already finished.

The remaining work no longer decreases neatly with every completed task. Resolving one issue can reveal two more areas that need checking.

That also explains why “development is mostly done” can still leave an uncertain amount of time before delivery. The percentage of code completed does not directly indicate the percentage of business questions resolved.

If each stage reports only how quickly it produces its own output, requirements and features can both appear faster than before. The unresolved questions only enter the schedule together during testing and acceptance.

We estimate how long it takes to implement the requirements, but may underestimate how long it still takes to understand them.

## Finding questions earlier need not mean adding more process

I do not think the answer is ever-thicker requirements documents, or expecting every scenario to be understood before development. Some questions only emerge when something is built. Some business feedback only arrives after people try it. That exploration needs time of its own.

But disagreements we already know about should at least be visible. Requirements can be handed over with both confirmed rules and open questions.

For example, cancellation of unpaid orders may be confirmed, while cancellation after partial shipment is awaiting a decision from the business owner. State that clearly, including who will decide and what work depends on it. A broad phrase like “support order cancellation” should not hide the distinction.

Developers and testers can also review a few important scenarios together before implementation. Alongside the normal flow, choose one or two exceptions and check for conflicts with existing features. Finding a disagreement can be more useful than adding several more pages of description.

AI is well suited to helping here. Ask it to compare requirements with existing rules, identify contradictions, list boundary cases and flag expected outcomes that lack support. Product staff, developers and testers can then review those questions together.

There is a catch: requirements and tests generated from the same unconfirmed assumption can reinforce each other. Producing more cases does not necessarily expose the faulty assumption itself. Important rules still need to be checked against the actual business.

## Can some of the time saved go toward confirmation?

I think teams using AI need to reconsider what it means for a stage to be complete.

Finished requirements should make clear which rules are confirmed and which questions remain open. Completed development should identify the scenarios verified and the dependencies still not connected. During testing, software defects and undecided business rules should be recorded separately so the people responsible for decisions can get involved promptly.

Scheduling should include time to settle those open questions. When a rule changes, update the plan to include both the affected development and regression work. Otherwise, the date on the plan stays the same while the work remaining keeps changing.

Confirmation takes time. But resolving a disagreement before code is written may avoid another round of changes later.

I hope some of the time AI saves can go toward checking rules and exposing disagreements, so questions surface earlier. Decisions that must eventually be made should, where possible, happen before everyone is pushing for release.

Testing still needs to look carefully for problems. But when a problem concerns what a business rule should be, product staff, developers and the relevant business people need to resolve it together. It should not remain solely on the testing team's task list.

Otherwise, every earlier step can look faster while someone at the end still has to work through all the things that were never properly settled.
