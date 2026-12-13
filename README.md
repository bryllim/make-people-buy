# Make People Buy

## The product landing page conversion skill for AI agents

Turn a landing page that gets visits into one that gives the right visitors a clear, credible reason to buy.

Most pages don't lose buyers because they need another clever headline. They lose them because the offer is vague, the proof is thin, the decision feels risky, or the next step takes too much effort. This skill gives your AI agent a disciplined way to find those leaks—and recommend specific, testable fixes.

**Audit. Diagnose. Rewrite. Test.** No fake urgency. No invented testimonials. No promises of magic conversion lifts.

> Inspired by the seven levers requested from Logan Gott's “The Psychology Behind Why People Buy.” This is an independent implementation, not affiliated with or endorsed by Logan Gott. Source: https://x.com/logantgott/status/2131426266070856146?s=46

## What your agent does

Give it a product landing page and useful context. It will:

1. **Inspect** the page in visitor order, from first impression through the buying decision.
2. **Score** seven conversion levers with evidence from the page—not vibes.
3. **Find the friction**: unclear value, weak proof, unanswered objections, confusing choices, or a risky-feeling CTA.
4. **Recommend or draft** sharper copy and page changes tied to the actual product and audience.
5. **Prioritize tests** by likely impact, confidence, and effort, with metrics to validate the hypothesis.

The audit is a decision aid, not a conversion guarantee. Validate changes with customer research and real experiments.

## The seven buying levers

| Lever | The question your page must answer |
|---|---|
| **Trust** | “Do I believe this company and feel safe taking the next step?” |
| **Familiarity** | “Do I understand what this is and how it works?” |
| **Identity** | “Is this for someone like me—and the outcome I want?” |
| **Proof** | “What credible evidence shows this can deliver?” |
| **Simplicity** | “Can I understand the offer and act without unnecessary work?” |
| **Justification** | “Can I explain why this is worth the money, time, and risk?” |
| **Urgency** | “Is there a real reason to act now?” |

Each lever gets a 0–5 evidence-based score, a concrete diagnosis, and actionable next steps. Missing context is called out instead of made up.

## Quickstart

1. Open [`SKILL.md`](SKILL.md) and add it to your agent's project instructions or skills directory.
2. Provide the agent with the page URL, or paste the page copy / attach screenshots if it cannot browse.
3. Tell it what you sell, who buys it, the desired action, traffic source, and any constraints or analytics you have.
4. Ask for an audit, then ask it to rewrite the highest-priority section or propose an A/B test.

### Claude Code

Copy `SKILL.md` into the skills/instructions location used by your Claude Code setup, or paste its contents into the project-level instructions file you already use. Then ask: “Use the landing page conversion skill to audit [URL]. Our product is [product], our buyer is [audience], and the goal is [purchase action].” Follow your installed Claude Code version's skill conventions.

### Cursor or Windsurf

Add the contents of `SKILL.md` to your project's agent rules/instructions using the location supported by your installed version. Ask the agent to audit the URL or supplied page content, with the product, target buyer, and conversion goal.

### Custom agent

Provide `SKILL.md` as the agent's system/developer instructions. Pass page content and context as the task input. No runtime, package, or MCP server is required. If an agent uses browsing or other tools, grant only the access needed and require approval before external actions.

## Example: from vague to buyer-clear

**Before**

> Work better, together.
>
> A smarter way to manage projects.
>
> Get started

**What the audit might flag**

- The headline doesn't identify the buyer, the job, or the result.
- “Smarter” is an unsupported claim; no proof is visible.
- “Get started” doesn't explain what happens next or whether payment is required.

**Illustrative rewrite**

> Keep client projects on schedule—without chasing updates across five tools.
>
> Bring tasks, approvals, and client conversations into one workspace. See a sample project before you start.
>
> **Explore the workspace** · No account required

This is a copywriting illustration, not a verified product claim. Replace the audience, capabilities, and CTA with facts that are true for your product; add evidence before making measurable promises.

## Fast buyer-readiness checklist

- Can a first-time visitor say what the product is and who it is for?
- Does the first screen make one clear, relevant promise?
- Is each important claim backed by proof the visitor can evaluate?
- Are pricing, terms, limitations, and the next step clear before commitment?
- Does the page answer the buyer's biggest “why this?” and “why now?” questions honestly?
- Is there one obvious next action, with avoidable form and navigation friction removed?
- Is urgency factual and time-bound—or absent when there is no real deadline?
- Are recommendations grounded in page evidence and framed as hypotheses to test?

## What’s inside

- `SKILL.md` — complete agent workflow, seven lever checks, scoring and prioritization rubrics, output template, and sample audit.
- `LICENSE` — MIT.

No dependencies. No proprietary framework lock-in. Use with any agent that can follow project instructions.

## Contribute

Issues and pull requests are welcome. Keep recommendations evidence-aware, testable, and honest: never invent customer quotes, results, endorsements, guarantees, or scarcity.

## License

MIT. See [`LICENSE`](LICENSE).
