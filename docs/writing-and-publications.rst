Writing and publications
========================

I write about how technology, marketing, and analytical systems work in
practice: documentation as a product model, marketing strategy as a system,
and why AI products and tools behave the way they do in the market.

Each article stays with its publisher. This page is the complete, up-to-date
record. Every entry lists its publication, date, argument, and the kind of
piece it is. When an article is about one of my open-source projects, the
entry links to it.

Open-source projects
--------------------

`second-read <https://github.com/C-Kapsalis/second-read>`__
   Reader-first editing and proofreading skill for Claude, ChatGPT, Codex,
   and other Agent Skills clients.

`devils-analyst <https://github.com/C-Kapsalis/devils-analyst>`__
   Marketing analytics skills and plugins that check definitions, evidence,
   drivers, and action recommendations.

`swift-pbi <https://github.com/C-Kapsalis/swift-pbi>`__
   Power BI as code for teams: prototype a model, lint and fix TMDL, keep
   client models in line with one template.

`value-pricing <https://github.com/C-Kapsalis/value-pricing>`__
   Open-source agent skill and plugins for evidence-led value-based pricing,
   buyer research, and package design.

Technical writing and documentation
-----------------------------------

`Product Documentation Should Be Treated Like a Data Model <https://hackernoon.com/product-documentation-should-be-treated-like-a-data-model>`_
   *HackerNoon* · 13 November 2026 · Opinion and guide

   A passing docs build only proves the pages link together, not that they
   are still true. The article models a product as a versioned set of
   capabilities, dependencies, constraints, and configuration, treats each
   page as a view of that model for a given audience and task, and uses Git
   history and AI agents to flag drift for human editorial review.

Business Intelligence Practice
------------------------------

`I Built an Open-Source Toolkit for Safer, More Reproducible AI-Assisted Power BI Development <https://hackernoon.com/i-built-an-open-source-toolkit-for-safer-more-reproducible-ai-assisted-power-bi-development>`_
   *HackerNoon* · 3 December 2026 · Opinion and guide

   swift-pbi is an open-source toolkit that lets business teams prototype Power BI
   semantic models in conversation. I install it in Claude Code, turn a
   monthly-active-customers request into a validated PBIP model and hand-off document
   in four prompts, then break the model the way people do and show preflight diagnose
   and repair it with consent.

   Project: `swift-pbi <https://github.com/C-Kapsalis/swift-pbi>`__

`The Devil's Analyst: Why a Correct Metric Is Not Yet a Defensible Business Decision <TODO-paste-full-URL: medium.com/microsoft-power-bi/the-devils-analyst-why-a-correct-metric-is-not-yet-a-de...>`_
   *Power BI* (Medium) · 31 October 2026 · Essay and framework

   Business reporting often compresses calculation, interpretation, and
   recommendation into one narrative. The essay keeps them apart: it proposes
   a metric contract (identity, owner, numerator, denominator, grain, scope,
   time, source, interpretation, action), separates observation, validation,
   hypothesis, evidence, and action, and argues that confidence should match
   the evidence at each step from semantic knowledge to a decision.

   Project: `devils-analyst <https://github.com/C-Kapsalis/devils-analyst>`__

Marketing strategy and analytics
--------------------------------

`I Built an AI Marketing Analyst. Then I Tested Whether It Actually Helped (Mostly, It Didn't) <TODO-paste-full-URL: pub.towardsai.net/i-built-an-ai-marketing-analyst-then-i-tested-whether-it-actually-helped-mo...>`_
   *Towards AI* · 15 November 2026 · Project report and evaluation

   An evaluation of my own agent skills, reported with its limits. Across 36
   draft-report cases and 216 runs, the agent with Devil's Analyst scored 0.94
   and the agent without it 0.93, too small a gap to claim an improvement. A
   smaller, author-graded check of 17 cases passed 44 of 48 graders against 35,
   with the largest gap in audits and reviews. The article closes with five
   lessons for anyone building and testing agent skills.

   Project: `devils-analyst <https://github.com/C-Kapsalis/devils-analyst>`__

`Your Content Calendar Isn't a Marketing Strategy <https://pub.aeosoup.com/your-content-calendar-isnt-a-marketing-strategy-building-a-system-that-connects-goals-to-112e7bc4ac53>`_
   *AEO Soup* · 2 November 2026 · Framework

   A calendar says when content ships, not why. The article lays out a
   layered system that connects business objectives, strategy, tactics,
   workflows, and performance, so marketing teams can see how each task
   serves a goal and what to change after reviewing results.

`Stop A/B Testing Your Way Out of a Strategy Problem <https://blog.venturemagazine.net/stop-a-b-testing-your-way-out-of-a-strategy-problem-6284c3c7b525>`_
   *Venture* · 27 March 2026 · Opinion

   Experimentation works inside product development but cannot replace
   marketing strategy. A/B testing is the last step of strategic planning,
   not the whole process, and growth-led teams risk optimizing a narrow
   slice of a much older discipline.

`AI Tools Do Not Make You a Marketer. They Just Help You Fail More Conveniently. <https://blog.venturemagazine.net/ai-tools-do-not-make-you-a-marketer-they-just-help-you-fail-more-conveniently-785cedd9df39>`_
   *Venture* · 26 March 2026 · Opinion

   Starting from Ipsos research showing that most marketers overrate their
   own knowledge, the article argues that AI tools let founders and small
   teams without marketing training act faster and more confidently, but not
   better, and that SaaS vendors are building for the wrong problem.

Product strategy and positioning
--------------------------------

`Every Price Is a Hypothesis. I Built an Open-Source AI Agent Workflow to Test It <TODO-paste-full-URL: pub.towardsai.net/every-price-is-a-hypothesis-i-built-an-open-source-ai-agent-workflow-to-te...>`_
   *Towards AI* · 15 November 2026 · Project walkthrough

   Competitor prices, customer value, buyer research, demand data, and
   delivery costs each answer a different pricing question. The article
   keeps them as separate evidence streams and shows where they conflict. A
   walkthrough prices a fictional invoice tool in three prompts: the agent
   asks seven questions before modelling anything, and a reviewer panel
   challenges the tiers it drafts. Self-tests check that each statistical
   method recovers known values from synthetic data.

   Project: `value-pricing <https://github.com/C-Kapsalis/value-pricing>`__

`The Commodity Magnet Matrix: Why Your AI Product Has Already Become Salesforce <https://medium.com/startup-insider-edge/the-commodity-magnet-matrix-why-your-ai-product-has-already-become-salesforce-8bf0c82f371b>`_
   *StartupInsider* · 21 September 2025 · Framework analysis

   Applies the Commodity Magnet Matrix, a marketing-science model of pricing
   power against cost to serve, to the post-ChatGPT wave of AI startups, and
   shows why most of them are on a predictable path from specialty product
   to commodity feature.

On this site
------------

Longer essays on Power BI data models and product design are published here
as :doc:`blog posts <blog-posts>`.
