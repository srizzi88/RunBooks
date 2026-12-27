# MacSpack

Low-footprint macOS CLI toolchain guide using an isolated Spack checkout without modifying Apple system tools or bloating `.zshrc`.

## What's Inside

- [`macspack.md`](macspack.md) — Step-by-step instructions to install and manage a minimal GNU & CLI developer toolchain via Spack (`spack isolate --self`), keeping config, data, state, caches, and the environment inside the checkout and adding only a single `PATH` append line to `~/.zshrc`.

## Provenance

This guide was drafted and refined over three commits on December 26, 2026:

1. `24b4648` (22:40 CST) — Verified with Gamini Helium on Perplexity.
2. `004f67c` (22:33 CST) — Edited with GPT-6.2 Sol on Perplexity.
3. `07c4ffa` (22:02 CST) — First version started with Gemini on Android, followed by a few passes with Sonnet 5.5.
