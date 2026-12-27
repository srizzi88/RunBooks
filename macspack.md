# Low-Footprint GNU & CLI Developer Toolchain on macOS via Spack

This guide shows how to add a set of modern command-line tools to a Mac, without touching the tools Apple provides, using the Spack package manager. The result is a single self-contained directory you can inspect, update, or delete.

## 1. Introduction & Motivation

### The problem

macOS ships a BSD-derived userland and leaves out several tools that are standard on Linux workstations and HPC clusters, such as `wget`, `cmake`, `ninja`, `ripgrep`, `tmux`, and `htop`. Most people fill the gap with a general-purpose package manager. That approach tends to scatter files across shared system paths and can replace tools that macOS scripts depend on, such as `ls`, `sed`, or `tar`, which expect BSD behavior.

### The approach

This guide uses **Spack**, a source-based package manager designed for scientific computing that runs on both macOS and Linux. It is configured so that:

1. **Everything lives in user space.** No root privileges and no background daemons. The install is one directory you own.
2. **Apple's tools stay in charge.** Spack's tools are added to the *end* of `PATH`, so anything in `/usr/bin` takes precedence in your normal shell. Spack only supplies commands macOS lacks.
3. **One manifest defines the toolchain.** The package list lives in a single `spack.yaml` file. It works on macOS and Linux, although compiled binaries do not transfer between machines.
4. **Shell startup stays fast.** Your `~/.zshrc` only sets environment variables. It does not load Spack on every new terminal. You load Spack explicitly when you want to add or update packages.

### What you need

- A Mac with Xcode Command Line Tools. The full Xcode IDE is not required.
- Patience on the first install, because everything is compiled from source.
- Comfort with a recent Spack. This guide tracks Spack's `develop` branch, and commands such as `spack repo update` and `--fresh-roots` may not exist in older releases.

### How this guide is organized

Section 2 covers prerequisites. Section 3 installs and loads Spack, and Section 4 lets it discover the compilers and tools already on your Mac. Section 5 builds the toolchain and configures your shell. Sections 6 and 7 cover adding tools and updating, and Section 8 covers backups.

## 2. Prerequisites

```bash
xcode-select --install
```

## 3. Install Spack

Run these snippets manually in the same `zsh` terminal. Nothing here modifies `~/.zshrc` automatically.

### 3.1 Set your paths

Change this if you want Spack in a different location. If you do, use the same value in step 5.4.

```zsh
export SPACK_ROOT="$HOME/Documents/spack"          # where Spack is cloned
```

### 3.2 Clone Spack (develop) and load it

```zsh
git clone -c feature.manyFiles=true --depth=2 --branch develop \
    https://github.com/spack/spack.git "$SPACK_ROOT"
source "$SPACK_ROOT/share/spack/setup-env.sh"
```

The clone is shallow (`--depth=2`): it fetches only the latest commits, which is faster and smaller. This suits tracking the newest `develop`, and `git pull` still works for updates. The trade-off is that you cannot browse Spack's history or check out older commits. Your rollback path is the saved `spack.lock` (Section 7), not git.

Spack commands only work in a shell where `setup-env.sh` has been sourced. The last line does this for the current terminal. In any new terminal, run that `source` line again before using `spack` (Section 7 covers this for updates).

## 4. Reuse What Your System Already Has

Spack is now cloned and loaded, so you can tell it what already exists on your Mac before it builds anything. Do this in two steps, in this order.

### 4.1 Detect local compilers

```bash
spack compiler find
spack compiler list      # confirm Apple Clang appears
```

### 4.2 Detect system tools

Registered *externals* (for example Apple's `perl`) are used as dependencies instead of being compiled again.

```bash
spack external find          # by default this may only detect build-tool packages
spack external find --all    # optional: detect everything Spack can recognize
spack config get packages    # review what was registered
```

Run both steps once, before the first `spack install`, and again after upgrading macOS or Xcode CLT.

## 5. Build the Toolchain

These steps create the environment, build it, and wire up your shell. Step 5.4 is the only one that touches `~/.zshrc`, and you do it by hand.

### 5.1 Create the environment and add packages

An environment groups your packages and gives you one directory (the *view*) that contains all of their binaries. That directory is what you put on `PATH`. Edit the package list below first, then run it. The environment is named `macspack` and lives inside Spack's own directory tree, at `$SPACK_ROOT/var/spack/environments/macspack`. Spack records the list in `spack.yaml` there for you, so you never write that file by hand.

```zsh
spack env create macspack
spack env activate macspack
spack add wget git-lfs cmake ninja pkgconf autoconf automake libtool \
          ripgrep fd tree tmux htop unrar
```

### 5.2 Build

The environment stays active from 5.1. If a package fails to build, `spack install` stops so you can read the error and fix it. Packages that already finished stay installed, so rerunning the same command resumes where it left off.

```zsh
spack install
spack env deactivate
```

### 5.3 Check what was installed

```zsh
ls "$SPACK_ROOT/var/spack/environments/macspack/.spack-env/view/bin"
```

### 5.4 Add the shell configuration (manual)

Append this block to `~/.zshrc` with your editor (for example `open -e ~/.zshrc`), then run `source ~/.zshrc`. It adds the view to the end of `PATH`, so system tools win.

```zsh
# --- Spack CLI tools view (appended to PATH so system tools always win) ---
export SPACK_ROOT="$HOME/Documents/spack"
export SPACK_CLI_VIEW="$SPACK_ROOT/var/spack/environments/macspack/.spack-env/view"
typeset -U path
export PATH="$PATH:$SPACK_CLI_VIEW/bin"
export MANPATH="${MANPATH:+$MANPATH:}$SPACK_CLI_VIEW/share/man:"

# Load the Spack CLI only when you want to add or update packages
spack-load() {
    command -v spack >/dev/null 2>&1 || source "$SPACK_ROOT/share/spack/setup-env.sh"
    spack env activate macspack
}
```

## 6. Adding or Removing Tools

Add or remove the package in the environment, then rebuild.

```bash
source "$SPACK_ROOT/share/spack/setup-env.sh"
spack env activate macspack
spack add <package>                # or: spack remove <package>
spack concretize -f
spack install
spack gc --except-any-environment  # after removing packages
```

You can also open the environment's `spack.yaml` with `spack config edit` while the environment is active.

## 7. Updating Spack and Packages

Spack has no single "upgrade" command. An update means refreshing Spack and its recipes, re-solving the environment, and rebuilding what changed.

```bash
source "$SPACK_ROOT/share/spack/setup-env.sh"
spack env activate macspack
cp "$SPACK_ENV/spack.lock" "$SPACK_ENV/spack.lock.$(date +%Y%m%d)"   # rollback point
git -C "$SPACK_ROOT" pull          # update Spack (develop)
spack repo update                  # refresh package recipes
spack concretize --fresh-roots --force
spack install
spack gc --except-any-environment
spack env deactivate
```

The first two lines load Spack's settings and then activate the environment. Both are required, and the order matters. The `spack-load` helper in your `.zshrc` runs the same two steps.

* `--fresh-roots` prefers the newest versions of the packages you listed and keeps existing dependencies where possible.
* `--fresh` instead prefers the newest of everything, including dependencies. It can trigger many more rebuilds.
* `--force` lets Spack overwrite the previously solved dependencies.
* Preview with `spack spec -I <package>` and list what is installed with `spack find -l`.
* Optionally clear caches with `spack clean -a`.

To update one package, make sure it is listed in `spack.yaml`, then run the concretize and install steps above.

### Rolling back

`develop` can break between pulls. If an update fails, restore the saved lock and reinstall from it (with Spack loaded and the environment active, as above):

```bash
cp "$SPACK_ENV/spack.lock.<date>" "$SPACK_ENV/spack.lock"
spack install
```

## 8. Backups

* **What defines your toolchain:** `spack.yaml` and `spack.lock*` in `$SPACK_ROOT/var/spack/environments/macspack/`. This is the portable part, and it sits inside the Spack directory.
* **Restoring elsewhere:** Installed binaries contain absolute paths and are macOS-specific, so they do not transfer between machines. On a new machine, follow Sections 3 and 4, then run `spack env create macspack <path-to-saved-spack.yaml>` instead of creating an empty environment in 5.1, and continue at 5.2.
