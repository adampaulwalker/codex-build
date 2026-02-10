# codex-build

A Claude Code skill for pair programming with OpenAI Codex. Codex acts as architect and reviewer while Claude handles implementation - each model used for its strength.

## What It Does

**Codex thinks. Claude builds. Codex reviews.**

This skill creates a structured pair programming workflow between Claude Code and OpenAI Codex:

- **Codex analyzes** the problem from scratch - reading code, diagnosing issues, and proposing implementation plans
- **Claude implements** the plan, following Codex's architectural decisions
- **Codex reviews** the result, catching bugs, edge cases, and integration issues

The cycle repeats until Codex approves the work. This catches things that a single model working alone would miss.

## Why Two Models?

Codex is the better analyzer. Claude is the better implementer. Rather than asking one model to do everything, this skill uses each for its strength. The most valuable outcome is when Codex *reframes the problem entirely* - pointing out you're solving the wrong thing before any code gets written.

## Installation

Copy the skill to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/codex-build
cp SKILL.md ~/.claude/skills/codex-build/
```

Or clone this repo directly:

```bash
git clone https://github.com/adampaulwalker/codex-build.git ~/.claude/skills/codex-build
```

## Dependencies

- **[Codex CLI](https://github.com/openai/codex)** - installed and configured with an API key
- **codex-pair MCP server** - registered in your Claude Code MCP config as `codex-pair`, providing:
  - `mcp__codex-pair__codex` - start a new Codex session
  - `mcp__codex-pair__codex-reply` - continue an existing conversation

## Usage

Trigger the skill with any of these phrases:

- `codex build [task]`
- `codex write [task]`
- `codex implement [task]`
- `codex fix [task]`
- `pair with codex [task]`

### Example

> "codex build a REST API endpoint for user authentication"

Claude will:

1. Load the Codex MCP tools
2. Send the problem to Codex for analysis (without pre-diagnosing)
3. Present Codex's plan to you
4. Implement the plan
5. Send the diff back to Codex for review
6. Report Codex's feedback honestly, including any criticisms
7. Iterate until Codex approves

## The Workflow

```
PHASE 1: CODEX ANALYZES
   Codex reads the code, diagnoses, proposes the approach
                    |
                    v
PHASE 2: CLAUDE BUILDS
   Claude implements Codex's plan
                    |
                    v
PHASE 3: CODEX REVIEWS
   Codex verifies Claude's work, catches issues
                    |
                    v
   (repeat Phase 2-3 until Codex approves)
```

### Key Principles

- **Codex always goes first** - never pre-diagnose or form your own hypothesis before asking Codex
- **One session per task** - use `codex-reply` for all follow-ups; Codex remembers context across replies
- **Point at files, don't paste code** - Codex reads files from the working directory; reference paths instead of pasting source
- **Always include `git diff` for reviews** - diffs are change metadata that Codex needs to see what changed
- **Report feedback honestly** - including Codex's criticisms and suggested improvements

### Fallback

If the MCP tools are unavailable, the skill falls back to the Codex CLI:

```bash
codex exec --sandbox read-only --full-auto "Your prompt here"
```

This is fire-and-forget (no conversation state), so the MCP tools are preferred.

## License

MIT
