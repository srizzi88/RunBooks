# RunBooks

Personal setup guides and operational recipes for my work machines.

## What's Inside

- [`macspack.md`](macspack.md) — Step-by-step instructions to install and manage a minimal GNU & CLI developer toolchain on macOS via an isolated Spack checkout (`spack isolate --self`) without modifying Apple system tools or bloating `.zshrc`. Includes a Troubleshooting addendum covering Apple M5 / `apple-clang@21.0.0`, MDM `patch` shadowing, and coexisting `openssl@3` / `openssl@4` versions.
- [`DGXSpark.md`](DGXSpark.md) — Setup and session-management recipes for running the bundled Open WebUI + Ollama Docker container on NVIDIA DGX Spark with localhost-bound ports (`8080` / `11434`), a 64K default context window, `muse-glimmer-1.5`, and coding-agent wiring for Claude Code and OpenCode.

## Provenance

### `DGXSpark.md`

1. **December 27, 2026** — Revised with GPT-6.2 Sol on Perplexity. Clarified Ollama’s container bind and Docker’s localhost-only port mappings for SSH SOCKS access, added a 64K context verification command and the default model-blob path, clarified session and cleanup instructions, and removed the optional existing-container replacement note.
2. **December 27, 2026** — Created with Gemini on Android.

### `macspack.md`

Drafted and refined over four passes across December 26–27, 2026:

1. **December 27, 2026** — Followed sections 1 to 5 successfully, with some hiccups now documented in Section 9 Troubleshooting, verified Section 6 by adding `screen` on macOS (Apple M5), resolved OpenSSL 3/4 coexistence (`wget` pinned to `openssl@3.5.10`, `tmux`/`libevent` on `openssl@4.1.1`) with `concretizer: unify: when_possible` and a view excluding `openssl`, and added the Section 9 Troubleshooting addendum covering all five issues encountered.
2. `24b4648` (22:40 CST, Dec 26) — Verified markdown with Gemini Helium on Perplexity.
3. `004f67c` (22:33 CST, Dec 26) — Edited markdown GPT-6.2 Sol on Perplexity.
4. `07c4ffa` (22:02 CST, Dec 26) — First version started with Gemini on Android, followed by a few passes with Sonnet 5.5.

> **Note:** This repository is public purely for convenience and personal access. It is not maintained for a general audience—treat anything here as as-is reference notes tailored to my own hardware and workflows.
