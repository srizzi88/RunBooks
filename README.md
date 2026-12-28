# RunBooks

Personal setup guides and operational recipes for my work machines.

## What's Inside

- [`macspack.md`](macspack.md) — Step-by-step instructions to install and manage a minimal GNU & CLI developer toolchain on macOS via an isolated Spack checkout (`spack isolate --self`) without modifying Apple system tools or bloating `.zshrc`. Includes a Troubleshooting addendum covering Apple M5 / `apple-clang@21.0.0`, MDM `patch` shadowing, and coexisting `openssl@3` / `openssl@4` versions.
- [`DGXSpark.md`](DGXSpark.md) — Build and run the bundled Open WebUI + Ollama container on NVIDIA DGX Spark. Includes an unpinned Ollama Dockerfile, remote Open WebUI access over SSH, Qwen 4 and Muse Glimmer 1.5 setup, GPU and 64K context verification, and local coding-agent configuration.

## Provenance

### `DGXSpark.md`

1. **December 28, 2026** — Documented a clean-slate Docker reset separately from the guide: remove containers, images, volumes, and unused custom networks without pruning the build cache. The reset was provided as instructions, not executed.
2. **December 28, 2026** — Revised with Perplexity. Removed the Ollama version pin from the Dockerfile and image tag. Added a Qwen command-line smoke test before the Open WebUI check, remote browser access over an SSH tunnel, and the 12-character minimum for the initial admin password. Put the Muse Glimmer 1.5 pull and launch instructions before the subjective Qwen–Muse comparison, documented the `xhigh` default and the `medium` and `low` thinking options, and left Sections 5–7 unchanged.
3. **December 28, 2026** — Revised with GPT-6.2 Sol on Perplexity. Documented the pinned Ollama 0.40.26 Dockerfile and how to build a newer image separately. Added `qwen4:35b-a3b` and recorded the observed `100% GPU`, `65536` context, and `llamacpp` runner. Updated the coding-agent examples, removed the full-deletion recipe, and kept the guide free of private network details.
4. **December 27, 2026** — Revised with GPT-6.2 Sol on Perplexity. Clarified Ollama’s container bind and Docker’s localhost-only port mappings for local access, added a 64K context verification command and the default model-blob path, clarified session and cleanup instructions, and removed the optional existing-container replacement note.
5. **December 27, 2026** — Created with Gemini on Android.

### `macspack.md`

Drafted and refined over four passes across December 26–27, 2026:

1. **December 27, 2026** — Followed sections 1 to 5 successfully, with some hiccups now documented in Section 9 Troubleshooting, verified Section 6 by adding `screen` on macOS (Apple M5), resolved OpenSSL 3/4 coexistence (`wget` pinned to `openssl@3.5.10`, `tmux`/`libevent` on `openssl@4.1.1`) with `concretizer: unify: when_possible` and a view excluding `openssl`, and added the Section 9 Troubleshooting addendum covering all five issues encountered.
2. `24b4648` (22:40 CST, Dec 26) — Verified markdown with Gemini Helium on Perplexity.
3. `004f67c` (22:33 CST, Dec 26) — Edited markdown GPT-6.2 Sol on Perplexity.
4. `07c4ffa` (22:02 CST, Dec 26) — First version started with Gemini on Android, followed by a few passes with Sonnet 5.5.

> **Note:** This repository is public purely for convenience and personal access. It is not maintained for a general audience—treat anything here as as-is reference notes tailored to my own hardware and workflows.
