---
source_sha256: 9ba7329367518bdef3558d6a6d6e8c604c51ae85f02fbe5012a072ffdc9d6aee
title: "Another Release at 2 a.m. Time to Set a Readiness Cutoff"
date: 2026-12-05
lang: en
translation_key: ai-release-readiness-cutoff
permalink: /en/2026/12/05/ai-release-readiness-cutoff/
description: "Another 9 p.m. release ran until 2 a.m. AI-driven changes span more of the system, making their impact harder for developers and testers to anticipate. Planned testing barely fits before release, yet extra scenarios still reveal problems. A suggested decision point could leave room to postpone."
tags: [AI, Engineering practice, Teamwork, Software testing]
---

Another release finished at two in the morning.

I thought starting around 9 p.m. would leave enough time to finish before midnight. But checking a few additional scenarios during deployment revealed more problems, and bugs were still being fixed during the release. Several hours had gone by before everything was done.

Recently, our weekly releases have kept running until two or three in the morning. It is getting hard to take.

Looking back, AI has increased both the number of features in each release and the breadth of changes. Testing tends to finish most of its planned scope just before the release date. A few additional checks during deployment can still expose scenarios that were never covered.

My suggestion is to set a decision point before an evening release, perhaps at 7 p.m. If fixes and additional regression checks are still recurring, consider moving the release to the next day instead of leaving all the remaining uncertainty for the evening.
<!--break-->

<img src="/assets/images/2026/ai-release-readiness-cutoff.png" alt="A tired developer in a late-night office faces an unfinished release checklist, with a wall clock showing two in the morning" style="display:block;max-width:100%;height:auto;" />

*AI-generated conceptual illustration.*

## More features make the impact harder to anticipate

AI really has made development faster. Features that used to take considerable time can now be built sooner. Over time, that also means more changes waiting to go live.

But adding features changes more than the requirements list. One feature can touch screens, APIs, permissions and data handling, while several features can modify the same shared logic. The scope to verify extends beyond the newly added entry points.

For example, a shared query condition may be adjusted for a new scenario. The new feature looks correct, but other existing entry points, roles and data states may also be affected. Following only the flow described in the new requirement can miss those cases.

At this development pace, even developers find it increasingly difficult to describe the full impact of a batch of changes. The testing scope is therefore hard to identify completely at handoff. Testers design cases from the available understanding. Both developers and testers keep filling gaps, but some combinations can still go unanticipated.

I previously wrote [“We Have AI Now. Why Is Testing Still Left to Pick Up the Pieces?”](/en/2026/12/01/ai-workflow-testing-backstop/), about unresolved requirements making their way into testing. This time, the stronger impression is that even clear requirements do not prevent broad changes from having effects beyond what developers and testers initially anticipated.

Code arrives quickly, while our understanding of those changes still needs time to catch up.

## Planned testing is mostly done, yet a few more checks reveal problems

The pattern now is often continuous feature work and bug fixing, with testing following along until most of the planned scope is finally covered close to the release date.

Passing the planned cases provides evidence for those scenarios. Effects that were never identified do not disappear just because release day has arrived.

During deployment, trying a different sequence of operations, another kind of data or an existing alternative entry point can reveal a problem. Investigating it may lead back to a seemingly small change in this release.

Asking only why testing missed it narrows the issue too much. Development's understanding of the affected scope was already incomplete, while testing was working right up to the release date. There was little room to add scenarios and reconsider those relationships.

That is what concerns me: feature volume and the breadth of changes have grown, and developers and testers both struggle to anticipate and cover the impact using the old approach. Any additional discovery then becomes work to absorb on release night.

## Fixing bugs during a release makes the finish harder to predict

The hardest part to estimate, I think, is a release that still involves fixing bugs.

If we are following confirmed deployment steps and checking a few defined flows, we can at least estimate the time. A newly discovered problem means investigating its cause, changing code and checking what else that change might affect.

AI may produce a fix quickly. But we still need to reconsider how much of the earlier test evidence remains applicable.

Suppose a fix changes a shared condition. The immediate scenario works now, but do other flows using it still behave correctly? If the fix produces a new release package, did the checks just completed run against the old package or the new one? Faster code generation does not answer those questions automatically.

Development and testing get squeezed into time originally reserved for production verification. The planned finish becomes increasingly difficult to trust.

At nine, “we have three hours” may have meant three hours to deploy this version smoothly. If the version itself is still changing, the amount of work those hours must contain has not really been settled.

## If it is not ready at seven, release tomorrow

For this situation, my suggestion is to leave a clear decision point before an evening release.

**For a release planned at 9 p.m., for example, assess readiness at seven. If release-affecting fixes and additional regression checks are still recurring, or the impact of important changes remains unclear, consider postponing until the next day.**

Seven is a suggested time, not an established team rule. The actual time can be discussed around the release window and the team's circumstances. What matters is making the decision early enough to leave room for discovering additional effects and doing further verification.

The question extends beyond whether the test cases have all been executed. Has the version changed frequently? Could the latest fix affect other flows? Are additional scenarios still emerging? If those things have not settled, an almost fully checked list may still be a poor basis for estimating the evening's work.

If postponement is appropriate, use the time to reconsider the affected scope and confirm test evidence and release arrangements. A newly landed fix alone should not make tonight's release ready again. Its possible effects still need verification.

An early decision helps interrupt the habit of making one final push. Otherwise, everyone may think the evening will end with just a little more effort, while nobody can accurately say what else will turn up.

## When requirements arrive on release day, where does the extra time go?

Another change keeps squeezing the time available for verification: with AI making development faster, managers are more inclined to add requirements on release day, expecting them to be finished quickly and included in the same release.

Some requests really can be implemented quickly. But after the code is written, the new functionality still needs verification, affected existing flows need checking, and necessary regression tests must run. Those activities take time too. Scheduling cannot be based only on how long AI spends writing the code.

Testing was already completing most of its planned scope close to release. Adding a requirement that day changes the release candidate again. Which earlier test results still apply, and which scenarios need rerunning, must be reconsidered.

If requirements are added while the release time stays fixed, the extra work must somehow fit the original schedule. Whatever cannot fit during the day often ends up on release night.

I think both requirements discussions and release planning need to account for that time. Asking how quickly AI can finish implementation is not enough. We also need to consider the time for verification and regression testing, and the additional impact on the current version.

When several features touch the same shared logic, their effects cannot be assessed only requirement by requirement. We also need to consider what changes when they are combined.

That is another reason I suggest agreeing on scope earlier. Routine requirements added on release day should preferably go into the next version. If they genuinely need to be included now, reassess impact analysis, testing, regression work and release arrangements together. Adding requirements should not leave tonight's release treated as an unchanged commitment.

Where possible, changes with fewer dependencies and clearer effects can also be verified and released in separate batches. A completed feature can wait; it does not have to catch the very next release.

Nor is the evening a good time to decide to extract a few features and ship those instead. That still changes the release candidate and requires renewed confirmation. Whether changes can be separated, and what must be tested afterwards, should be discussed earlier.

An actual production incident that must be handled that night needs incident-specific arrangements: what we are fixing, how we will verify it and when we stop trying further changes. A routine feature release should not become urgent evening work simply because it was scheduled for today.

## Let AI help define the verification scope

This experience also makes me think we could use AI more in the later stages.

Alongside implementing features, it can help organize a verification checklist from the proposed changes: what changed, which existing flows are affected, what has been verified and what has not.

Product staff, developers and testers need to review that list together, especially the relationships outside the requirements list: which shared logic changed, which old entry points also use it, and whether existing cases cover different roles and data states.

After a late fix, AI can also help locate affected callers and scenarios, pointing out which results need to be checked again. But its impact analysis must be compared with the code, business and actual verification. Generating a list is not evidence that every effect has been found.

Before a release, I would like us to be able to explain where the changes are concentrated, which effects have verification evidence and where uncertainty remains. That would provide a concrete basis for discussing whether to release tonight.

## I do not want weekly releases to keep ending at two or three

An occasional exceptional late finish is understandable. If it happens every week, the arrangements need to change.

Planned testing is mostly completed close to release, extra scenarios reveal more problems, then fixes, rebuilds and regression checks follow. If this repeats every week, we need to reconsider how much change each version contains and whether our impact analysis and verification arrangements can still keep up.

AI lets us build more features, and I certainly want to keep that benefit. The evening time available to verify them and handle problems has not grown along with it.

My suggestion has two parts: control the breadth of each release and allow time for impact analysis and additional verification; then decide ahead of time whether an evening release is appropriate. If fixes are still recurring at seven, for example, stop gambling that the evening will go smoothly.

Rather than finally finishing at two in the morning again, I would much rather decide at seven whether tonight's release is ready to happen.
