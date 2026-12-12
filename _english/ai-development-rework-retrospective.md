---
source_sha256: c6745fb7d18728d4272a52ed7dbacd140df5eed30d766c0f5150739b117b22c5
title: "Why Did Integration Still Require Rework After a Day and a Half of Planning with AI?"
date: 2026-10-28
lang: en
translation_key: ai-development-rework-retrospective
permalink: /en/2026/10/28/ai-development-rework-retrospective/
description: "After a day and a half of planning with AI, why did integration still need repeated rework? A plain-language account of assumptions about following existing workflows."
tags: [AI, Engineering practice, Requirements analysis, Software testing]
---

A complex feature I recently developed with AI has now been released. Several systems had to work together. Discussing and agreeing on the technical design alone took about a day and a half.

The code initially looked reasonable, and plenty of tests passed. After spending so much time clarifying the design, I expected the rest to go fairly smoothly.

But once the pieces were connected, small problems started appearing. Fix one, then find another. Following some of them further revealed that adding a condition was not enough: earlier decisions needed changing too.

Here are a few things from that process that I think are worth examining.
<!--break-->

<img src="/assets/images/2026/ai-development-rework-bridge.png" alt="A developer inspecting two misaligned bridge sections on a workbench" style="display:block;max-width:100%;height:auto;" />

*AI-generated conceptual illustration: separately built parts that do not quite fit.*

## A long discussion did not mean we were aligned

Looking back, much of my attention during planning went to feature completeness, how the screens should work and what users should see in different situations.

Those things needed discussion. But I asked fewer questions about implementation and which existing approaches the new feature should follow.

I assumed AI understood those conventions. This was an existing system, not a new one. Many responsibilities already had established ways of being handled, and development rules were available. The feature should connect to those mechanisms and add whatever differences it needed.

That was not consistently what happened.

In some places, AI used existing code and then wrapped its own handling around it. Each step had a plausible explanation. But when placed back into the system, some of that work already belonged to an existing workflow.

Adding a feature then required time to remove the extra handling and reconnect it to the established approach.

I expected us to continue along the existing road. In places, AI built another stretch of road. The mismatch became visible when we tried to join them.

## What does “follow the existing feature” mean?

Looking back at the requirements I received, some descriptions did read like a wish list.

We needed this and that, interactions should follow an existing feature, and everything else should work as before. That can look clear to someone familiar with the system. Handing it to AI is less straightforward.

For example, does “follow the existing feature” mean a similar screen, or the same process from start to finish? Matching only the result leaves room for a completely different implementation.

The requirements contained plenty of detail, including diagrams and explanations of different situations. Their length was not the issue. Some conventions remained in the heads of people who knew the system rather than being made explicit.

I carried that habit into planning. I spent more attention on the feature AI intended to produce than on asking how the system already handled each step and why another implementation was necessary.

My current interpretation is therefore not simply that AI made too many independent choices. I treated implementation conventions as implicit, leaving AI room to design where we had not actually aligned.

Requirements also genuinely changed during development. Those changes should be distinguished from avoidable rework rather than counted as AI mistakes.

## Some parts were too thorough

Another interesting problem involved doing too much rather than too little.

For example, a missing display name did not affect the main content. Other information could still have been shown. Instead, the program rejected the request and the whole operation stopped. That check was later relaxed.

Elsewhere, preventing duplicates and exceptional cases led to another record or another check. Each layer addressed a possible concern, but some concerns were already covered by the existing workflow.

I could follow the same reasoning while reviewing the design: if that risk exists, add a little more protection. Eventually, the surrounding safeguards had grown before the feature itself was properly connected.

Exceptions still need handling. Identity and amounts, for example, need checking. But whether a particular concern justified another mechanism had not necessarily been thought through.

Some of those designs were later removed. To me, that is a reminder that an apparently comprehensive design does not necessarily fit the current system.

## A simple ordering issue added another maintenance task

An export feature in another project had a similar problem. The frontend sent fields to display in the file as JSON, but processing did not preserve their order. They ended up out of order in the export.

I asked AI to fix it. Its proposal was to maintain a separate ordered list of fields and follow that list when generating the file.

That would work. But adding or removing a field would mean updating both the original field information and the ordering list. Forget one side, and another problem could appear. Fixing the order had introduced another thing to maintain over time.

The project already depended on Jackson. When parsing the JSON, using `TypeReference` to specify a `LinkedHashMap<String, String>` preserves the incoming field order. The file can then be written in that order.

Using the existing dependency and a suitable data structure removes the need for a separate ordering list. The order must be preserved during parsing, though; it cannot be recovered later if an earlier step has already lost it.

If I checked only the exported file, the corrected order would look like a completed fix. But maintaining the two approaches later would be quite different. Without examining the proposed implementation, AI could take the more complicated route, solving the immediate problem while leaving extra maintenance behind.

## Why did passing tests still leave me uncertain?

One development record reported more than a hundred passing tests. It also said that the systems had not yet been connected for real integration testing.

Those tests were useful. Their coverage was simply narrower than the confidence I felt on seeing the long list of passes.

Code that ran locally could still fail against the test environment's older database. Complete test data could leave an unexpected branch undiscovered until real data arrived with something missing.

There is another issue: if code and tests share the same interpretation, both may pass even when that interpretation is mistaken.

I became more interested in what the tests actually established. Showing that a piece of code behaves as designed still leaves a gap before showing that it meets the requirements and works within the whole system.

## Writing down rules did not mean I could just wait for results

I had already prepared Skills for AI: rules and explanations for different development situations. They included instructions to follow existing approaches and were not added only after problems appeared.

My failure to repeat every instruction in chat therefore does not make those rules optional. AI should find and understand them.

I have wondered whether insufficient context contributed. Across long conversations and multiple projects, were earlier rules forgotten? Another possibility is that repeated revisions kept patching an early design without returning to examine the whole.

These remain possible explanations, not answers to every problem.

Now that the feature is live, my clearest impression is that we spent considerable time planning, but paid unequal attention to the intended result and the actual implementation path.

For a similar feature, I will ask one more question: how is this step already handled, and why do we need another layer? At least then, AI and I can explicitly agree on what I had assumed was understood.

**Do not turn vibe coding into wish coding.**

Having AI does not mean I can walk away, check only the result and ignore the process. A working feature does not guarantee a suitable implementation. Extra complexity may cause no obvious problem today, yet require more work every time the feature changes.

AI can do a lot of the work for me. I still need to examine design choices and how the code fits into the existing system. Otherwise, a little effort saved now may cost much more later.
