# Landing Page Conversion Audit Skill

## Purpose
Audit a landing page using seven decision levers: Trust, Familiarity, Identity, Proof, Simplicity, Justification, and Urgency. Produce evidence-linked, prioritized recommendations. This framework is inspired by Logan Gott's article, “The Psychology Behind Why People Buy” (https://x.com/logantgott/status/2131426266070856146?s=46); it is an independent implementation, not affiliated with or endorsed by the author.

## Use
Give the agent a URL or page copy/screenshots, product and audience context, desired action, traffic source, and known constraints. If the page cannot be accessed, request the relevant copy/screenshots rather than inventing observations. Do not submit forms, make purchases, or change production pages.

## Audit procedure
1. Establish context: identify audience, problem, offer, conversion action, acquisition source, device, geography, and evidence provided. Separate observed facts from assumptions; flag missing context.
2. Review the page in visitor order: first screen, offer explanation, benefits, evidence, objections/pricing, CTA, and footer. Note navigation and mobile friction where visible.
3. Score each of the seven levers from 0–5 using the rubric below. For each score, cite a page observation or mark “insufficient evidence.”
4. Identify the weakest conversion barriers and distinguish a missing element from a poorly executed one. Avoid treating any psychology principle as a guaranteed causal effect.
5. Recommend testable changes. Each recommendation must name the observed issue, proposed change, rationale, expected direction, effort, confidence, and a measurable experiment. Preserve truthful claims; never fabricate testimonials, scarcity, customer counts, endorsements, guarantees, or performance data.
6. Rank recommendations by impact × confidence ÷ effort. Use qualitative estimates if no analytics are supplied; label them estimates. Do not promise lifts.
7. Return the output template below, including open questions and an experiment plan.

## Seven-lever checks

### Trust
Can a first-time visitor tell who is behind the offer and why it is safe to proceed? Check clear business identity/contact, transparent terms and pricing, privacy/security signals appropriate to the transaction, coherent design, working links, and risk-reversal claims that are specific and substantiated. Do not equate badges or polished design with actual safety.

### Familiarity
Does the page make the product/category and next steps legible using recognizable language, conventions, examples, and consistent terminology? Check jargon, unfamiliar interaction patterns, and whether a visitor can quickly recognize what is being offered. Repetition should aid recognition, not become noise.

### Identity
Does the message help the intended audience recognize their situation and desired outcome without stereotyping? Check audience specificity, use cases, language, imagery, and whether visitors can see themselves using the offer. Separate evidence about the audience from assumptions.

### Proof
Are the most important claims supported by relevant, specific, verifiable evidence? Check customer quotes/case studies, quantified outcomes with context, product demonstrations, credentials, independent validation, and source/date where material. Assess relevance and credibility; flag unsupported or vague claims. Never propose invented proof.

### Simplicity
Can a visitor understand the value proposition, compare options, and take the next step with low cognitive and interaction cost? Check message hierarchy, competing CTAs, choice overload, form fields, readability, pricing clarity, and mobile usability. Do not assume fewer choices always improve outcomes; test in context.

### Justification
Can a buyer explain the decision to themselves or others? Check concrete outcomes, feature-to-benefit links, total cost, comparison framing, inclusions, trade-offs, and answers to likely objections. Comparisons must be fair and accurate; do not recommend misleading decoys or false reference prices.

### Urgency
Is there a legitimate reason to act now, clearly explained and supported? Check real deadlines, capacity limits, expiring terms, or time-sensitive use cases and whether those facts are verifiable. If no genuine urgency exists, say so; never add fake countdowns, resetting timers, or false scarcity.

## Scoring rubric (each lever, 0–5)
0 = absent or actively undermines the decision; 1 = major barrier; 2 = weak/unclear; 3 = adequate but has a notable gap; 4 = strong with a minor opportunity; 5 = unusually clear, credible, relevant, and well-supported. Score the observed page, not the hypothetical potential. Use “N/A” only when the lever genuinely does not apply; otherwise use “Insufficient evidence” if inaccessible. Do not average N/A or unknown values into a total. A numeric total is optional and must be presented as a diagnostic, not a conversion prediction.

## Prioritization rubric
Impact: 1 low, 2 moderate, 3 high likely relevance to the primary action. Confidence: 1 speculative, 2 plausible, 3 directly supported by observed friction or supplied data. Effort: 1 small, 2 moderate, 3 substantial. Priority index = impact × confidence ÷ effort. Ties should favor the clearest observed barrier and easiest valid test. Without analytics, explicitly label impact/confidence as qualitative hypotheses.

## Output template
# Landing page audit: [page/product]
Context and evidence reviewed: [audience, goal, source/device, materials; unknowns]
Executive read: [1–3 sentences]

| Lever | Score | Evidence observed | Main barrier/opportunity |
|---|---:|---|---|
| Trust | | | |
| Familiarity | | | |
| Identity | | | |
| Proof | | | |
| Simplicity | | | |
| Justification | | | |
| Urgency | | | |

## Ranked recommendations
For each: Priority; observed evidence; proposed change; rationale; expected direction (hypothesis); effort; confidence; success metric; test design and guardrails.

## Suggested experiment plan
Primary hypothesis; control vs variant; audience/traffic allocation (if known); primary metric; guardrail metrics; instrumentation needed; stopping/decision rule to be chosen with the experiment owner. Do not invent sample sizes or declare significance without data and a valid method.

## Questions / limitations
[List missing evidence, assumptions, access issues, and claims requiring substantiation.]

## Example
Input: “A project-management app page says ‘Work better, together’ above a generic screenshot. One CTA says ‘Start free’; no audience, pricing, customer proof, or analytics supplied.”

Example output excerpt: “Identity 1/5: the headline does not name a user or use case; audience context was not supplied. Recommendation: test a headline that names one validated target segment and its concrete job, keeping the rest unchanged. Hypothesis: qualified visitors will better recognize relevance. Confidence: 1/3 until segment research confirms wording. Measure CTA-start rate and downstream activation; do not infer a lift from the audit alone.”

## Compatibility
This file is a portable agent skill specification. Cursor, Claude Code, and other skill-aware agents can use it as the instruction file. For generic agents, provide SKILL.md as the system/developer instruction and supply the page context as user input. It is advisory and does not require tools or MCP. Tool-using agents must obtain authorization before interacting with external systems and must not alter production pages without explicit approval.
