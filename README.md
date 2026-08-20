# Claude Code Workflow Setup Prompt

Copy and paste this into Claude Code at the start of a new (or existing) project.

---

## Prompt

I want you to set up a structured, spec-driven agentic workflow for this project, modeled on the following architecture. Please create the full directory structure and files described below.

### 1. `.claude/commands/` — Reusable slash commands

Create the following command files. Each command should be a clear, self-contained instruction set that references the relevant files in `specs/` so behavior stays consistent every time it's invoked.

- **`code-review-comprehensive.md`** — Performs a thorough code review of the current changes or specified files. Must cross-check against `specs/forbidden-patterns.md`, `specs/naming.md`, and `specs/architecture.md`. Should flag violations with evidence (file, line, reasoning) rather than issuing a blanket pass/fail verdict.
- **`qa-task.md`** — Runs the relevant test suite, validates the change against the acceptance criteria of the task/story, and reports gaps rather than assuming success.
- **`squad-plan.md`** — Breaks a feature or task down into small, independently executable steps, identifying which domain(s) and spec files each step touches.
- **`squad-new-story.md`** — Creates a new user story in a standardized format: context, acceptance criteria, affected domain(s), relevant spec references, and open questions.
- **`sync-specs.md`** — Reviews the current state of the codebase and flags any drift between the code and `specs/`, proposing updates rather than silently rewriting them.

### 2. `.claude/skills/` — Encapsulated capabilities

For each recurring, non-trivial capability in this project (for example, adding a new feature page), create a subfolder containing a `SKILL.md` that documents:
- When this skill should be triggered
- Step-by-step process to follow
- Concrete examples from this codebase
- Common mistakes to avoid

Skills should only be loaded when relevant, not kept in constant context.

### 3. `specs/` — Source of truth

Create the following files:

- **`architecture.md`** — High-level system architecture, major layers/modules, and how they interact.
- **`domain-glossary.md`** — Definitions of domain-specific terms and bounded contexts used across the codebase.
- **`naming.md`** — Naming conventions for files, functions, variables, and components.
- **`forbidden-patterns.md`** — Explicitly disallowed patterns, each with a reason and, where possible, a link to the ADR or incident that justified the rule.
- **`enforcement-proposals.md`** — Candidate rules that are under review and not yet enforced — this is the staging area before something graduates into `forbidden-patterns.md`.
- **`spec-mapping.md`** — A map from codebase areas/modules to the spec files that govern them, so any agent working in a given area knows exactly which specs to consult.
- **`adr/`** — Architecture Decision Records folder, containing `0000-template.md` as the template for all future ADRs (context, decision, consequences, alternatives considered).

### 4. Multi-domain memory (only if this project has multiple distinct domains)

If the codebase spans multiple independent domains, create a `CLAUDE.md` inside each domain's root folder containing rules and context specific to that domain only. Keep a single top-level `CLAUDE.md` at the project root that:
- States global rules that apply everywhere
- Points to `specs/spec-mapping.md` so any agent can find the right domain-specific context before starting work

Do not duplicate domain-specific detail in the global file — it should route, not repeat.

### 5. Execution instructions

1. Scaffold the full folder and file structure first, using clear placeholder content where the content depends on analysis.
2. Analyze the existing codebase and populate `architecture.md` and `domain-glossary.md` based on what you find — do not guess at conventions that aren't evident in the code; note them as open questions in `enforcement-proposals.md` instead.
3. Populate `naming.md` and `forbidden-patterns.md` only with patterns you can actually observe or infer with reasonable confidence from the existing code; flag anything uncertain rather than asserting it as settled.
4. Once the structure is in place, summarize what was created and list any assumptions you made so I can review and correct them.

---

*Tip: keep `forbidden-patterns.md` and `enforcement-proposals.md` living documents — review and update them whenever `sync-specs.md` flags drift, so the agent's ground truth doesn't go stale.*
