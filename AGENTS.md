# Portfolio Project Instructions

## Communication and handoff

- Respond to the user in respectful Korean (존댓말), unless the user requests another language.
- Keep the final response concise; explain the process only when requested.
- Before starting work on another machine, read `README.md`, this file, and the relevant repository-local skill references.
- Use repository-relative paths in project documentation. Do not assume the original machine's absolute paths, installed tools, or chat history are available.
- The original experience DB `.docx` is not included in this repository. Request or verify source material before adding claims beyond the committed content facts.
- Existing screenshots are historical evidence. Validate the rendered application again after visible changes.
- Update setup and handoff documentation when prerequisites, commands, routes, or required source materials change.

## Model workflow

Higher models direct lower models. Use the Agent tool with an explicit `model` and `effort`.

| Role | Model | Responsibility |
| --- | --- | --- |
| Plan | Opus | Split the requested scope into small tasks. Write a task spec for each: files to change, rules to follow, exact copy for any portfolio text, and completion criteria. |
| Implement | Haiku | Implement only what the spec says, 1–3 files per task. Stop and report when a decision outside the spec is needed. |
| Verify | Sonnet | Check Haiku's result against the spec, content facts, build, 1440px and 390px rendering, and the privacy checklist. Pass it, or send fix instructions back to Haiku. |

- Reasoning effort: `medium` for all three models by default. Raise to `high` only when needed (conflicting design choices, the same verification failure repeating, or security/privacy-sensitive work), and state why in the report.
- Order: Opus spec → user confirmation → Haiku implementation → Sonnet verification (at most 2 rework rounds) → Opus final check → report to the user.
- If verification still fails after 2 rounds, Opus re-splits the task or asks the user how to proceed.
- Haiku never writes portfolio claims on its own judgment; Opus fixes the wording in the spec.
- Start implementation only when the user asks. Confirm the scope before each week's work.

## General

- Preserve the existing framework, architecture, routing, and component conventions unless there is a clear technical reason to change them.
- Make the smallest complete change needed for the task.
- Do not rewrite unrelated code.
- Do not add dependencies when the existing stack or browser APIs can solve the problem adequately.
- Do not invent project achievements, metrics, roles, technologies, dates, or user experience.
- If information is not present in the repository or in the portfolio content reference, mark it as missing rather than guessing.

## Portfolio content

The most important requirement is factual accuracy.

Before writing portfolio copy:

1. Read `.codex/skills/portfolio-design/references/content-facts.md`.
2. Distinguish clearly between:
   - direct implementation
   - planning/design
   - QA/validation
   - AI-assisted implementation
   - mock/simulation work
3. Never upgrade a planning or AI-assisted experience into direct implementation experience.
4. Do not invent numeric performance improvements or business outcomes.

## Web design

For portfolio UI, visual redesign, responsive layout, case-study pages, and visual refinement:

- Use the `portfolio-design` skill.
- Treat the skill references as the design source of truth for this project.
- Inspect the existing UI before making changes.
- Reuse existing components when they fit the design direction.
- Prioritize hierarchy, readability, credibility, and project evidence over decorative effects.
- Avoid generic AI-generated SaaS landing-page patterns.
- Use real project screenshots and diagrams whenever available instead of decorative stock visuals.

## Validation

When visible UI is changed and Playwright MCP is available:

- Open the actual rendered application.
- Validate the relevant flow.
- Check at least 1440px desktop and 390px mobile widths.
- Fix issues caused by the implementation before finishing.
- Never state that visual QA was completed unless the page was actually opened and inspected.

## Safety

Do not:
- push to remote repositories
- deploy
- create releases or tags
- expose secrets
- rewrite Git history

unless explicitly requested.
