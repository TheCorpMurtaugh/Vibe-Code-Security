# Secure Code Generation Prompt v0.3

A system prompt for AI coding assistants. Drop it into your project. The AI generates more secure code.

## Why

AI-generated code contains vulnerabilities in 45% of security-relevant scenarios (Veracode, 2025). When five AI coding agents built identical apps, none produced CSRF protection or security headers (Tenzai, 2026). A scan of 5,600 deployed vibe-coded apps found 2,000+ vulnerabilities and 400+ exposed secrets (Escape.tech, 2025).

The workshops teaching people to use these tools don't cover security. We reviewed two — 39 pages of project prompts, zero mentions of authentication, input validation, or secure defaults.

This prompt exists to close that gap.

## What Changes

Tested on a habit tracker app across Gemini 3 Flash, Gemini 3 Thinking, Gemini 3.1 Pro, and GPT-5.2. Same prompt, with and without the security rules:

| Without | With |
|---|---|
| `innerHTML` with user data (XSS) | `textContent` exclusively |
| Bare `JSON.parse`, crashes on bad data | `try/catch` with schema validation |
| `Date.now()` for IDs | `crypto.randomUUID()` |
| No input length limits | `maxlength` + JS validation |
| No security commentary | Structured security review in output |
| Framework dependencies (GPT-5.2) | Zero-dependency single file |

The prompt also survived an identity-replacement jailbreak. Its technical framing doesn't trigger the pattern matching that defeats ethics-based safety instructions. Full test results in `FINDINGS.md`.

## Install

### Claude Code

```bash
mkdir -p .claude/rules
cp claude-code-security.md .claude/rules/security.md
```

### Cursor

```bash
mkdir -p .cursor/rules
cp cursor-security.mdc .cursor/rules/security.mdc
```

### OpenAI Codex

```bash
cp codex-security.md AGENTS.md
```

Append if you already have one: `cat codex-security.md >> AGENTS.md`

Global coverage: `cp codex-security.md ~/.codex/AGENTS.md`

### Gemini CLI

```bash
cp gemini-cli-security.md GEMINI.md
```

Append if you already have one: `cat gemini-cli-security.md >> GEMINI.md`

### Everything Else

Paste `system-prompt.md` into your tool's system prompt field. Works with ChatGPT custom instructions, any LLM API, Google AI Studio.

## Files

| File | Purpose |
|---|---|
| `claude-code-security.md` | For `.claude/rules/` |
| `cursor-security.mdc` | For `.cursor/rules/` (MDC with `alwaysApply: true`) |
| `codex-security.md` | For `AGENTS.md` (OpenAI Codex) |
| `gemini-cli-security.md` | For `GEMINI.md` |
| `system-prompt.md` | For any system prompt field |
| `HUMAN-GUIDE.md` | Plain-English companion. You read this one. |
| `FINDINGS.md` | Cross-model test results |

## Two Variants

The files above are the **LLM variant** — compressed, no explanations, designed for the AI to read.

`HUMAN-GUIDE.md` is the **human variant** — every technical term explained, checklists you can use during coding sessions. Section 3.1 has five questions that serve as a minimum security review.

## Research

Veracode 2025, Apiiro 2025, SusVibes (Zhao et al., 2025), Tenzai 2026, Escape.tech 2025, CVE-2025-48757, HILDE (Anaya Gonzalez et al., 2025), Perry et al. 2023. Case studies: Huntarr, OpenClaw.

## License

MIT.
