# Low-Footprint GNU & CLI Developer Toolchain on macOS via Spack

This guide shows how to add a set of modern command-line tools to a Mac, without touching the tools Apple provides, using the Spack package manager. The install tree and environment live under the Spack checkout. The environment’s view links to installed packages; it is not a standalone copy.

## 1. Introduction & Motivation

### The problem

macOS ships a BSD-derived userland and leaves out several tools that are standard on Linux workstations and HPC clusters, such as `wget`, `cmake`, `ninja`, `ripgrep`, `tmux`, and `htop`. Most people fill the gap with a general-purpose package manager. That approach tends to scatter files across shared system paths and can replace tools that macOS scripts depend on, such as `ls`, `sed`, or `tar`, which expect BSD behavior.

### The approach

This guide uses **Spack**, a source-based package manager designed for scientific computing that runs on both macOS and Linux. It is configured so that:

1. **Everything lives in user space.** Once the system prerequisites are in place, the Spack toolchain installs in a directory you own and does not require background daemons.
2. **Apple's tools stay in charge.** Spack's tools are added to the *end* of `PATH`, so earlier entries such as `/usr/bin` and `/bin` take precedence when they contain the same command.
3. **One manifest defines the toolchain.** The package list lives in a single `spack.yaml` file. It works on macOS and Linux, although compiled binaries do not transfer between machines.
4. **Minimal shell startup.** Your `~/.zshrc` makes the installed tools available without loading Spack.

### What you need

- A Mac with Xcode Command Line Tools. The full Xcode IDE is not required.
- Patience on the first install, especially for packages that need to build from source.
- Comfort with a recent Spack. This guide tracks Spack's `develop` branch, and commands such as `spack repo update` and `--fresh-roots` may not exist in older releases.

### How this guide is organized

Section 2 covers prerequisites. Section 3 installs and loads Spack, and Section 4 lets it discover the compilers and tools already on your Mac. Section 5 builds the toolchain and configures your shell. Sections 6 and 7 cover adding tools and updating, and Section 8 covers backups.

## 2. Prerequisites

If Xcode Command Line Tools are not already installed, run:

```bash
xcode-select --install
```

## 3. Install Spack

Run the initial setup snippets manually in the same `zsh` terminal. Stop if a command fails. Only Section 5.3 asks you to edit `~/.zshrc`.

### 3.1 Set your paths

Choose the checkout path once and use it throughout the guide. `SPACK_ROOT` is needed only in terminals where you manage Spack, not in `.zshrc`.

```zsh
export SPACK_ROOT="$HOME/Documents/spack"
```

### 3.2 Clone, isolate, and load Spack

Run these commands in order and stop if any fails. Isolation must be the first Spack command: it keeps Spack-managed configuration, data, state, and caches within the checkout rather than using their usual home-directory locations.

```zsh
git clone --depth=2 --branch develop https://github.com/spack/spack.git "$SPACK_ROOT"
"$SPACK_ROOT/bin/spack" isolate --self
source "$SPACK_ROOT/share/spack/setup-env.sh"
```

Isolation persists for this checkout; you do not need to rerun it in each terminal. Git and Spack still create internal metadata such as `.git` and `.spack-env` inside the checkout. Isolation is not a sandbox for third-party builds.

The clone is shallow (`--depth=2`): it fetches only the latest commits, which is faster and smaller. This suits tracking the newest `develop`, and `git pull` still works for updates. Older history is not available locally unless you fetch it.

Source `setup-env.sh` to use the Spack shell integration shown in this guide. The last line does this for the current terminal. In any new terminal, set the paths from 3.1, then run that `source` line again before using `spack` (Section 7 covers this for updates).

## 4. Reuse What Your System Already Has

Spack is now cloned and loaded, so you can tell it what already exists on your Mac before it builds anything. Do this in two steps, in this order.

### 4.1 Detect local compilers

```bash
spack compiler find
spack compiler list      # optional: confirm Apple Clang appears
```

### 4.2 Detect system tools

An *external* is a tool already installed outside Spack. Spack can reuse detected externals when they meet the requested specs.

```bash
spack external find
spack config get packages    # review what was registered
```

For broader reuse, substitute `spack external find --all` for `spack external find`. Detection searches your current PATH and can pick up non-Apple tools too. Review the external prefixes shown by `spack config get packages`; if you see an unexpected prefix, correct the registration before building. Run compiler and external detection before the first install, and review both again after upgrading macOS or Xcode CLT.

## 5. Build the Toolchain

These steps create the environment, build it, and wire up your shell. Section 5.3 makes the tools available in new interactive shells.

### 5.1 Create the environment and add packages

An environment groups your packages and gives you a *view*, a directory tree linking to installed files. Its `bin` directory is what you put on `PATH`. Edit the package list below first, then run it. The environment is created at an explicit directory, `$SPACK_ROOT/macspack`. Spack records the list in `spack.yaml` there for you, so you do not need to write it by hand.

```zsh
spack env create --dir "$SPACK_ROOT/macspack"
spack env activate -V "$SPACK_ROOT/macspack"
spack add wget git-lfs cmake ninja pkgconf autoconf automake libtool \
          ripgrep fd tree tmux htop unrar
```

### 5.2 Build

The environment stays active from 5.1. The activation flag `-V` keeps Spack from adding the view to the front of your shell’s search path; Section 5.3 appends it instead. Spack reports build failures and may continue building unrelated packages. Run the deactivation step only after the install succeeds. If the install fails, review the error, fix the cause, and rerun `spack install`. Packages already installed do not need to be rebuilt unless their specs change.

```zsh
spack install
```

After the install succeeds, deactivate the environment:

```zsh
spack env deactivate
```

### 5.3 Make the tools available and verify them

Add this one line to `~/.zshrc`, after any other `PATH` setup. If you chose a different checkout path in Section 3.1, adjust the path here too.

```zsh
export PATH="$PATH:$HOME/Documents/spack/macspack/.spack-env/view/bin"
```

Open a new terminal and run:

```zsh
command -v rg
command -v ls
```

If you installed `ripgrep` and no earlier entry supplies `rg`, its path should be in the Spack view. In a standard macOS shell, `ls` should still show `/bin/ls`. If you omitted `ripgrep`, check a different command you installed. The line appends the view without changing system directories or loading Spack at startup.

## 6. Adding or Removing Tools

In a new terminal, set `SPACK_ROOT` as shown below. Replace `PACKAGE` with the package name. Run either the add or the remove command, then run `spack install`.

```zsh
export SPACK_ROOT="$HOME/Documents/spack"
source "$SPACK_ROOT/share/spack/setup-env.sh"
spack env activate -V "$SPACK_ROOT/macspack"
spack add PACKAGE                  # or: spack remove PACKAGE
spack install
```

After the install succeeds, deactivate the environment:

```zsh
spack env deactivate
```

## 7. Updating Spack and Packages

Updating Spack itself, updating its package recipes, and upgrading your installed tools are separate operations. The sequence below does all three. Use a fresh terminal, run one command at a time, and stop if any command fails.

### 7.1 Set the checkout path and update Spack

Use the same path you chose in Section 3.1. No config, data, or cache exports are needed: the isolation set up in Section 3.2 is stored in this checkout. The `PATH` entry from `.zshrc` is for running installed tools, not for managing the checkout.

```zsh
export SPACK_ROOT="$HOME/Documents/spack"
git -C "$SPACK_ROOT" pull --ff-only
source "$SPACK_ROOT/share/spack/setup-env.sh"
spack repo update
```

The pull updates the Spack code; `--ff-only` stops rather than creating a merge if the checkout has diverged. Source Spack after the pull so the shell loads the updated integration. `spack repo update` refreshes the package recipes. If you only wanted to update Spack and its recipes, stop here.

### 7.2 Upgrade the installed tools

```zsh
spack env activate -V "$SPACK_ROOT/macspack"
spack concretize --fresh-roots --force
spack install
spack find -l
spack env deactivate
```

The concretization step re-selects versions for the packages listed in the environment while allowing dependency reuse. It does not guarantee that each package gets its newest version. It is necessary here because updating recipes does not by itself change the versions already selected for the environment. `spack install` reports build failures and may continue building unrelated packages; if it fails, stop and inspect the error before the verification and deactivation commands. `spack find -l` lists the installed specs for the active environment.

## 8. Backups

Save `spack.yaml` from `$SPACK_ROOT/macspack/`. It records the packages you requested. You can also save `spack.lock` as a record of the versions and dependencies Spack selected on this machine. Do not copy the installed binaries to a new machine.

On the new Mac, follow Sections 2–4 as needed. Then create the environment from your saved manifest, replacing `/path/to/spack.yaml` with its actual path:

```zsh
spack env create --dir "$SPACK_ROOT/macspack" /path/to/spack.yaml
spack env activate -V "$SPACK_ROOT/macspack"
```

Continue at Section 5.2 to build, then follow Section 5.3 to check the installation and make the tools available in new terminals. Skip `spack add`: the saved manifest already lists your packages. Spack selects versions and dependencies for the new Mac, so they may differ from the original installation.

## 9. Troubleshooting

Known issues encountered on macOS (Apple M5, `apple-clang@21.0.0`, `openssl@4.1.1`) and their fixes:

| # | Issue | Cause | Fix |
| - | - | - | - |
| 1 | `compiler-wrapper` failed with `Error: Unknown option '-s' in patch` | MDM-installed Alectrona Patch symlink at `/usr/local/bin/patch` shadowed Apple's `/usr/bin/patch`. | Leave the symlink untouched and run `PATH="/usr/bin:$PATH" spack install`. |
| 2 | All C/C++ packages failed with `unsupported argument 'apple-m5' to option '-mcpu='` | Spack detected the M5 CPU as `m5`, but `apple-clang@21.0.0` does not recognize `-mcpu=apple-m5` yet. | Run `spack config add "packages:all:target:[aarch64]"`, then `spack concretize --force`. |
| 3 | `wget@1.25.0` failed with undeclared function `'SSLv3_client_method'` | `wget@1.25.0` is incompatible with `openssl@4.1.1`, which removed `SSLv3_client_method`. | Pin OpenSSL 3 just for `wget`: `spack remove wget`, `spack add 'wget ^openssl@3'`, `spack concretize --force`, and `PATH="/usr/bin:$PATH" spack install wget`. |
| 4 | Pinning `wget ^openssl@3` rebuilt `libevent` and `tmux` against `openssl@3.5.10` | Default `concretizer: unify: true` forces one shared `openssl` version across the environment. | Run `spack config add "concretizer:unify:when_possible"`, pin `tmux ^openssl@4`, run `spack concretize --force && PATH="/usr/bin:$PATH" spack install`, then `spack gc -y`. |
| 5 | View creation failed because `openssl@4.1.1` and `openssl@3.5.10` project to the same prefix | A default view (`view: true`) cannot symlink two versions of `openssl` into the same directory. | Replace `view: true` in `spack.yaml` with `view: { default: { root: .spack-env/view, exclude: [openssl] } }` and run `spack env view regenerate`. Binaries still find their linked OpenSSL via RPATH. |

To verify which `openssl` version each package uses after applying fixes 3–5:

```zsh
spack find -ld ^openssl
```

Confirm `wget@1.25.0` resolves to `openssl@3.5.10` while `tmux@3.8` and `libevent@2.1.13` resolve to `openssl@4.1.1`.
