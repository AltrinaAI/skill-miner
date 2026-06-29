# Skill Miner

**Turn the signal buried in your past coding-agent sessions into [Agent Skills](https://agentskills.io/home).**

Skill Miner reads your existing transcripts (Claude Code, Codex, opencode), finds the
work that's worth capturing, and drafts or updates skills from it — so the next session
starts ahead of the last one. A session earns a skill only when it clears a deliberate
gate: **repeatable AND (room to do it better OR a repeated ask)**.

Pure Python, standard library only — no dependencies to install. It runs under any agent
or in CI, and uses whatever LLM you already have (OpenAI / Gemini / OpenRouter key, or a
`claude` / `codex` / `gemini` CLI on your PATH).

## ▶ Best run inside Skill Studio

Skill Miner runs anywhere, but the **recommended environment is [Skill Studio][studio]** —
a desktop app built around exactly this loop. In Skill Studio you don't touch the command
line: it launches the miner for you, streams live progress, and turns the output into a
review you can act on:

- **One click to run** — no `python3 scripts/...`; secrets are injected for you.
- **Live progress** — watch discovery and distillation as they happen.
- **Proposed-skill review** — new drafts land staged; **Accept** to promote or **Discard**,
  never dropped straight into a live skills home.
- **Git-tracked edits** — every skill is versioned, so an in-place change to an existing
  skill is a diff you review and save (or revert) — not a silent overwrite.
- **Edit, version, and run** the resulting skills in the same place.

> Get Skill Studio → **[github.com/AltrinaAI/skill-studio][studio]**

## Install

```bash
npx skills add AltrinaAI/skill-miner
```

This installs the skill into your agent's skills directory. Then just ask your agent to
*"mine my recent sessions for skills."*

## Quickstart (standalone)

```bash
# 1. Confirm an LLM backend is reachable
python3 scripts/llm.py --check

# 2. Discover transcripts across your agents (last 35 days)
python3 scripts/discover.py --since 35 --out ./out/inventory.jsonl

# 3. Distill each conversation with a cheap LLM
python3 scripts/extract.py --inventory ./out/inventory.jsonl --out ./out/conversations.jsonl --workers 10
```

Then read `./out/conversations.jsonl`, apply the gate in
[`references/quality-bar.md`](skills/skill-miner/references/quality-bar.md), and generate or
extend up to a handful of skills. The full agent-facing playbook lives in
[`SKILL.md`](skills/skill-miner/SKILL.md).

## Supported agents

| Agent        | Source                                            |
| ------------ | ------------------------------------------------- |
| Claude Code  | `~/.claude/projects/*.jsonl`                      |
| Codex        | `~/.codex/sessions/**/*.jsonl`                    |
| opencode     | `~/.local/share/opencode/opencode.db` (SQLite)    |

Adding another agent is a single `(discover_fn, parse_fn)` pair in `common.py:ADAPTERS` —
the rest of the pipeline is unchanged.

## How it works

`discover → distill (cheap LLM, per conversation) → group, judge & generate`. It's
**read-only** over your transcripts; the only writes are the `./out` artifacts and the
skills you choose to create or improve. Sub-agent / review threads are filtered out — only
real user conversations are mined.

## License

MIT © 2026 Altrina. See [LICENSE](LICENSE).

[studio]: https://github.com/AltrinaAI/skill-studio
