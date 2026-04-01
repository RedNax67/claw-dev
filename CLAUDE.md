# Claw Dev — Developer Guide

## Supported Providers

| Provider | Env Key | Default Model |
|----------|---------|---------------|
| Anthropic | `ANTHROPIC_API_KEY` | `claude-sonnet-4-20250514` |
| OpenAI | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Gemini | `GEMINI_API_KEY` | `gemini-2.5-flash` |
| Groq | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| GitHub Copilot | `COPILOT_TOKEN` | `openai/gpt-4.1-mini` |
| z.ai | `ZAI_API_KEY` | `glm-5` |
| Ollama | local | `qwen3` |

Copy `.env.example` to `.env` and fill in your keys.

## Codebase Overview

```bash
tokei src/ shared/    # instant language + line count
```

## Recommended Tools

All cross-platform (Linux / macOS / Windows).

| Tool | Install | Replaces | Gain |
|------|---------|----------|------|
| **rtk** | `curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh \| sh` | — | -60/90% tokens on bash output |
| **rg** | `apt install ripgrep` / `brew install ripgrep` | grep | Fastest content search |
| **fd** | `apt install fd-find` / `brew install fd` | find | -99% output on targeted search |
| **ast-grep** | `npm install -g @ast-grep/cli` | regex grep | Semantic TS/JS code search |
| **jq** | `apt install jq` / `brew install jq` | grep on JSON | Precise JSON queries |
| **sd** | `cargo install sd` / `brew install sd` | sed | Cross-platform safe replace |
| **tokei** | `cargo install tokei` / `brew install tokei` | wc/ls | -75% vs ls for project overview |

## Tool Usage

### Project overview
```bash
tokei src/ shared/                  # language breakdown
```

### Find files — fd over find
```bash
fd -e ts src/                       # all .ts files
fd -g '*.test.mjs' tests/           # test files
# ❌ find src -name "*.ts" generates 43k chars for 1,332 files
```

### Search content — rg
```bash
rg 'provider' src/ -t ts            # search TypeScript
rg 'GEMINI' .env.example            # find env keys
```

### Structural search — ast-grep
```bash
ast-grep run --lang ts --pattern 'import { $A } from "$B"' src/
ast-grep run --lang ts --pattern 'z.string()' src/
```

### Query JSON/config
```bash
jq '.dependencies' package.json
jq 'keys' shared/providerModels.js 2>/dev/null
```

### Safe string replace — sd over sed
```bash
sd 'gemini-2.5-flash' 'gemini-3-flash' src/anthropicCompatProxy.ts
```

## Running Tests

```bash
node --test tests/*.test.mjs
```
