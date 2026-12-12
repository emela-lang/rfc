# AGENTS.md

The entry point for coding agents (Claude Code, Codex, Copilot, Cursor and others) and people working on proposals to change the specification of Emela.

- The process is in `README.md`. The template of a proposal is `TEMPLATE.md`.
- `spec/` is a copy of `spec/` of [emela-lang/emela](https://github.com/emela-lang/emela). Change it only in a pull request that adds a proposal; anything else is changed in emela-lang/emela.
- Look things up with the spec tool of emela-lang/emela: `emela run ../emela/tools/spec -- --root . <index|show|refs|proposals|check|ready> ...`, with a clone of emela-lang/emela next to this one.
- Proposals and changes to `spec/` are in English. Discussions (local drafts, pull request descriptions, reviews and comments) may be in Japanese.
- Do not explain behavior by analogy with other languages or implementations ("the same as X", "like X"). Name the concept and state the rule.
- An agent does not approve, reject, veto or merge a proposal, and opens a pull request only when asked.

## Skills

Skills are in `.agents/skills/` in the [Agent Skills](https://agentskills.io/specification) format. The directories of the same names in `.claude/skills/` are links to them.

| Skill | When to use it |
|---|---|
| `emela-proposal` | To refine a proposal draft with its author, open its draft pull request, and review a proposal's pull request |

Looking up the specification (`emela-spec`) and implementing an adopted proposal (`emela-implement`) are skills of emela-lang/emela.
