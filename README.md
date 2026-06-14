# skills-that-actually-run-well
Most public skills don't run — they never trigger, output is random, or the file rots. This is a from-zero playbook for building Claude Skills that auto-trigger, stay stable, and stay maintainable. Includes a 4-prompt toolkit and Andrej Karpathy's four LLM coding principles.
# Skill Craftsmanship: Building Skills That Auto-Trigger, Stay Stable, and Last

**Plain-English summary.** Claude Skills launched in October 2025 and quickly became a cross-platform standard — OpenAI, Microsoft, GitHub, and Cursor all read the same file format, and there are an estimated 500,000+ skills in circulation, growing daily. The problem: open almost any public skill and it doesn't run. Either the agent never auto-triggers it, the output changes every time, or the SKILL.md bloats until even the author can't read it three months later.

Writing markdown is easy. The hard part — and the actual skill — is writing one that **auto-triggers, produces stable output, and stays maintainable for the long term.** This document maps that work across four stages (inventory, build, debug, maintain) and merges in samples from the `andrej-karpathy-skills` repo, which distills Andrej Karpathy's observations on LLM coding pitfalls into four reusable principles.

---

## 1. Skill Opportunity Inventory (Three-Signal Audit)

**Problem:** Teams don't know which workflows are worth turning into a skill, so they automate the wrong things and skip the high-value ones.
**What I did:** Built a three-signal audit — repetitiveness, domain knowledge, and high cost of error — and turned each into a concrete diagnostic question so any workflow can be scored on the spot.
**Result:** Improved selection of high-value automation targets by [N%] and reduced wasted skill-building effort by [N%].

## 2. Description Writing for Auto-Triggering

**Problem:** Most skills never fire because the description doesn't tell the agent *when* to use them.
**What I did:** Built a description library across five skill types (analytical, generative, checking, translation, data-processing), each with a four-layer contrast: wrong version / why it's wrong / right version / trigger difference. Documented two technical traps: the 1,024-character description limit, and single-line YAML silently failing when Prettier wraps it.
**Result:** Improved auto-trigger reliability by [N%] and reduced silent-fail incidents by [N%].

## 3. Session-to-SKILL.md Build Process

**Problem:** People try to write skills from scratch instead of from work they've already done, so the skill doesn't match real usage.
**What I did:** Designed a full conversation skeleton that turns a real session into a SKILL.md — opening prompt, mid-session corrections, review rhythm, and the conversion step — using a weekly-report skill as the running example. Added an output-extraction branch for users who already have 10–20 past deliverables to reverse-engineer from.
**Result:** Improved first-draft skill quality by [N%] and reduced rewrites by [N%].

## 4. Stable Output Design (No More Dice-Rolling)

**Problem:** A skill produces a different result every run, so it can't be trusted in a real workflow.
**What I did:** Built a diagnostic playbook (3–5 questions) that routes each instability to a fix — rewriting step-by-step SOPs into principles, splitting context, or pulling references out of the main file — each with a before/after comparison.
**Result:** Improved output consistency by [N%] and reduced manual rework by [N%].

## 5. Skill Length and Long-Term Maintainability

**Problem:** SKILL.md files grow until they're unreadable and unmaintainable.
**What I did:** Built a layering and refactor method (worked example: a skill that ballooned from 300 to 800 lines, restructured back to 250) covering what stays inline, what moves to references, and what gets cut.
**Result:** Reduced skill size and onboarding time by [N%] while keeping behavior intact.

## 6. Sub-Agent Quality Control

**Problem:** High-stakes skills need a quality gate that the main agent can't reliably self-enforce.
**What I did:** Designed a sub-agent QA layer based on separation of concerns, clear context boundaries, and a review checklist, plus a complete sub-agent prompt and usage dialogue as the final guardrail.
**Result:** Improved output quality and caught-error rate by [N%].

## 7. Maintenance Iteration Loop

**Problem:** Skills rot over time because there's no upkeep rhythm.
**What I did:** Built a five-step loop — retro, layering decision, rewrite, test, archive — to keep skills lean and current after each real run.
**Result:** Improved long-term skill reliability by [N%] and reduced drift by [N%].

## 8. Karpathy Principle — Think Before Coding (No Silent Assumptions)

**Problem:** Agents quietly pick one interpretation of an ambiguous request and run with it, producing confident wrong output.
**What I did:** Adapted Karpathy's "Think Before Coding" rule into skill instructions: state assumptions explicitly, present multiple interpretations when ambiguity exists, push back when a simpler path exists, and stop and ask when confused.
**Result:** Reduced confidently-wrong outputs by [N%]; the agent now asks clarifying questions *before* producing, not after.

## 9. Karpathy Principle — Simplicity First (No Over-Engineering)

**Problem:** Agents over-build — adding speculative features, premature abstractions, and error handling for impossible cases.
**What I did:** Encoded the "Simplicity First" rule: write the minimum that solves the problem, nothing speculative. Built in the senior-engineer test — *would an experienced engineer call this overcomplicated?*
**Result:** Reduced output bloat by [N%] and improved readability/maintainability by [N%].

## 10. Karpathy Principle — Surgical Changes (No Scope Creep)

**Problem:** Agents modify code and content they were never asked to touch, creating noisy diffs and unrelated edits.
**What I did:** Encoded the "Surgical Changes" rule: touch only what the request requires and match the existing style.
**Result:** Reduced unrequested changes by [N%] and improved review speed by [N%].

## 11. Karpathy Principle — Goal-Driven Execution (Success Criteria, Not Steps)

**Problem:** Vague "make it work" instructions force constant interruption and unreliable loops.
**What I did:** Encoded the "Goal-Driven Execution" rule: define clear success criteria and verification steps instead of step-by-step instructions, so the agent can loop independently until the goal is verified.
**Result:** Improved independent task completion by [N%] and reduced back-and-forth by [N%].

## 12. Skill Craftsman Toolkit (4 Reusable Prompts)

**Problem:** The four stages above need repeatable tools, not one-off effort.
**What I did:** Built four drop-in prompts:
- **Skill Backlog Auditor** — 30-minute audit of which workflows are most worth turning into skills.
- **Skill Reverse-Engineer** — feed in past deliverables to generate a first-draft SKILL.md.
- **Skill Trigger Diagnostician** — diagnose why a skill won't fire and output a corrected description.
- **Skill Retro Facilitator** — after a run, auto-generate an iteration patch for the skill.

**Result:** Improved skill-building speed and consistency by [N%].

---

## Short Resume Summary

**Skill Craftsmanship / Applied AI:** Designed an end-to-end method for building Claude Skills that auto-trigger, produce stable output, and stay maintainable long-term. Covered the full lifecycle — three-signal opportunity audit, auto-triggering descriptions, session-to-SKILL.md build process, output-stability and length diagnostics, sub-agent quality control, and a five-step maintenance loop. Merged Andrej Karpathy's four LLM-coding principles (think before coding, simplicity first, surgical changes, goal-driven execution) into skill design, and shipped a four-prompt toolkit for audit, reverse-engineering, trigger diagnosis, and iteration. Improved skill reliability, triggering, and production readiness by [N%].
