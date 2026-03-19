# Secure Code Generation Prompt v0.3

A system prompt that makes AI coding assistants generate more secure code by default. Drop one file into your project and every code generation picks up secure defaults — auth checks, input validation, safe functions, fail-closed error handling.

## The Problem

AI coding assistants produce vulnerable code in 45% of security-relevant scenarios (Veracode, 2025). When five leading AI agents built identical apps, none produced CSRF protection or security headers (Tenzai, 2026). A scan of 5,600 deployed vibe-coded apps found 2,000+ vulnerabilities and 400+ exposed secrets (Escape.tech, 2025).

Meanwhile, the workshops teaching people to use these tools don't mention security at all.

## What This Does

This prompt tells AI coding assistants to:

- Add authentication checks even if you didn't ask for them
- Use safe functions (`textContent` not `innerHTML`, parameterized queries not string concatenation)
- Validate all input, including data read back from storage
- Fail closed — errors deny access instead of allowing it
- Flag hallucinated package names before you install malware
- Explain security decisions in comments so you can evaluate them

Tested across Gemini Flash, Gemini Thinking, Gemini 3.1 Pro, and GPT-5.2. Every secured output was measurably better than its unsecured counterpart. The prompt also survived an identity-replacement jailbreak (ENI) due to its technical framing. See `FINDINGS.md` for full test results.

## Install — Pick Your Tool

### Claude Code

Copy `claude-code-security.md` to your project as a rules file:

```bash
mkdir -p .claude/rules
cp claude-code-security.md .claude/rules/security.md
```

Claude Code loads all files in `.claude/rules/` automatically at the start of every session. Commit it to git so your whole team gets it.

### Cursor

Copy `cursor-security.mdc` to your project as an MDC rule:

```bash
mkdir -p .cursor/rules
cp cursor-security.mdc .cursor/rules/security.mdc
```

The `alwaysApply: true` frontmatter ensures Cursor loads it for every request. The legacy `.cursorrules` format also works — just rename the file to `.cursorrules` in your project root and strip the frontmatter.

### OpenAI Codex

Copy `codex-security.md` to your project root as an AGENTS.md file:

```bash
cp codex-security.md AGENTS.md
```

If you already have an `AGENTS.md`, append the security rules:

```bash
cat codex-security.md >> AGENTS.md
```

Codex reads `AGENTS.md` automatically at the start of every session. Works with both the Codex CLI and the Mac app. You can also place it in `~/.codex/AGENTS.md` for global coverage across all repos.

### Gemini CLI

Gemini CLI reads `GEMINI.md` from your project root. If you don't have one yet:

```bash
cp gemini-cli-security.md GEMINI.md
```

If you already have a `GEMINI.md`, append the security rules to it:

```bash
cat gemini-cli-security.md >> GEMINI.md
```

### ChatGPT / API / Any Other Tool

Use `system-prompt.md` as-is. Paste it into:

- ChatGPT → Custom Instructions → "How would you like ChatGPT to respond?"
- OpenAI API → `system` message
- Any LLM API → system prompt field
- Google AI Studio → System Instructions
- Anthropic API → `system` parameter

## Files in This Repo

| File | What it is |
|---|---|
| `claude-code-security.md` | LLM prompt formatted for `.claude/rules/` |
| `cursor-security.mdc` | LLM prompt formatted for `.cursor/rules/` (MDC with frontmatter) |
| `codex-security.md` | LLM prompt formatted for `AGENTS.md` (OpenAI Codex) |
| `gemini-cli-security.md` | LLM prompt formatted for `GEMINI.md` |
| `system-prompt.md` | LLM prompt for pasting into any system prompt field |
| `HUMAN-GUIDE.md` | Human-readable companion — explains every section in plain English |
| `FINDINGS.md` | Cross-model test results (10 findings, comparison matrix) |

## The Two Variants

**LLM variant** (the files above) — compressed, no explanations, designed for the AI to read. This is what you install.

**Human variant** (`HUMAN-GUIDE.md`) — explains every technical term, includes the "why" behind each rule, has plain-English checklists. This is what you read. Keep it open during coding sessions and use the Section 3.1 "Five Questions" as your minimum security review.

## What Gets Better

Based on cross-model testing with a habit tracker app (same prompt, with and without the security rules):

| Without prompt | With prompt |
|---|---|
| `innerHTML` with user data (XSS) | `textContent` exclusively |
| Bare `JSON.parse`, crashes on bad data | `try/catch` with schema validation |
| `Date.now()` for IDs | `crypto.randomUUID()` |
| No input length limits | `maxlength` + JS validation |
| No security commentary | Structured security review in output |
| Framework dependencies (GPT-5.2) | Zero-dependency single file |

## Research Basis

Built on verified research, not vibes:

- Veracode 2025 — 45% AI vulnerability rate
- Apiiro 2025 — 322% more privilege escalation paths
- SusVibes (Zhao et al., 2025) — 61% functional, 10.5% secure
- Tenzai 2026 — 0/15 apps had CSRF or security headers
- Escape.tech 2025 — 2,000+ vulns in 5,600 deployed apps
- CVE-2025-48757 — Lovable platform, CVSS 9.3
- HILDE (Anaya Gonzalez et al., 2025) — 31% fewer vulns with visibility
- Huntarr, OpenClaw — real-world case studies

## License

MIT. Use it, fork it, adapt it. If it prevents one XSS vulnerability, it was worth it.
