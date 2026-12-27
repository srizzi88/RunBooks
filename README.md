# MacSpack

Low-footprint macOS CLI toolchain guide using an isolated Spack checkout without modifying Apple system tools or bloating `.zshrc`.

## What's Inside

- [`macspack.md`](macspack.md) — Step-by-step instructions to install and manage a minimal GNU & CLI developer toolchain via Spack (`spack isolate --self`), keeping config, data, state, caches, and the environment inside the checkout and adding only a single `PATH` append line to `~/.zshrc`. Includes a Troubleshooting addendum covering macOS (Apple M5 / `apple-clang@21.0.0`), MDM `patch` shadowing, and coexisting `openssl@3` / `openssl@4` versions.

## Provenance

This guide was drafted and refined over four passes across December 26–27, 2026:

1. **December 27, 2026** — Followed sections 1 to 5 successfully, with some hiccups now documented in Section 9 Troubleshooting, verified Section 6 by adding `screen` on macOS (Apple M5), resolved OpenSSL 3/4 coexistence (`wget` pinned to `openssl@3.5.10`, `tmux`/`libevent` on `openssl@4.1.1`) with `concretizer: unify: when_possible` and a view excluding `openssl`, and added the Section 9 Troubleshooting addendum covering all five issues encountered.
2. `24b4648` (22:40 CST, Dec 26) — Verified markdown with Gemini Helium on Perplexity.
3. `004f67c` (22:33 CST, Dec 26) — Edited markdown GPT-6.2 Sol on Perplexity.
4. `07c4ffa` (22:02 CST, Dec 26) — First version started with Gemini on Android, followed by a few passes with Sonnet 5.5.
