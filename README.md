# Claude Code Field Guide: Context Engineering & Token-Efficient Workflows

Practical engineering notes for running **Claude Code** cleanly on multi-module repositories, research codebases, and AWS Bedrock / CLI setups without burning context budgets on generated build output or cross-task history drag.

## Guides

| Document | Focus |
| --- | --- |
| [`docs/claude-code-efficient-use-guide.md`](docs/claude-code-efficient-use-guide.md) | Mental model of the agentic context loop, layered root + per-module `CLAUDE.md` design, `.claude/settings.json` build-output deny rules, subagent delegation, and `git worktree` parallelism |
| [`docs/claude-code-bedrock-notes.md`](docs/claude-code-bedrock-notes.md) | AWS SSO / Amazon Bedrock inference-profile setup, model & `/effort` tier selection (`Haiku` / `Sonnet` / `Opus`), `/compact` vs `/clear` discipline, and LaTeX / multi-file planning workflows |

## Core Principles

1. **Launch from the scoped repository or module directory** so `CLAUDE.md` and `.claude/settings.json` load deterministically.
2. **Deny build and cache trees explicitly** (`build/`, `dist/`, `.gradle/`, `node_modules/`, `target/`) in `.claude/settings.json` so file searches never pollute context with generated artifacts.
3. **Separate `/clear` from `/compact`:** `/rename` + `/clear` when switching topics; `/compact <focus>` mid-task to retain active state while dropping verbose exploration logs.
4. **Delegate noisy test runs and broad searches to subagents** so only distilled failure/citation summaries enter the primary reasoning window.

## License

Released under [CC-BY-4.0 / MIT](LICENSE).
