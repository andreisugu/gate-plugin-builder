<div align="center">

# 🔨 Gate Plugin Builder (`build.sh` + Pelican Egg)

**Zero-config static compiler for Minekube Gate proxies, bundling local folders and remote Git/Go plugins with Pelican & Pterodactyl panel support.**

<p>
  <a href="https://github.com/andreisugu/gate-plugin-builder/actions/workflows/ci.yml"><img src="https://github.com/andreisugu/gate-plugin-builder/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Platform-Linux_%7C_macOS_%7C_Windows-lightgrey?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Panel-Pelican_%26_Pterodactyl-007acc?style=flat-square" alt="Pelican & Pterodactyl Ready" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=flat-square" alt="Apache 2.0" /></a>
  <a href="https://discord.gg/hMpK3QpXKn"><img src="https://img.shields.io/badge/Discord-Join_the_Suite-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" /></a>
</p>

<p>
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-plugin-input-formats">Plugin Formats</a> •
  <a href="#-pelican--pterodactyl-egg">Pelican Egg</a> •
  <a href="#-cli--environment">CLI & Env</a> •
  <a href="#-minekube-gate-extensions-suite">Gate Suite</a>
</p>

</div>

---

## ✨ Key Capabilities

- **Universal Plugin Discovery:** Automatically resolves local plugins in `../gate-*`, `./plugins/*/`, `plugins.txt`, `-p` CLI flags, or `GATE_PLUGINS`.
- **Remote & Pinned Modules:** Pulls Go module paths, HTTPS/SSH Git URLs, `@tag`, or `@branch` cleanly with deduplication, and reports the revision it resolved for each plugin — warning when one floats rather than pins.
- **Pelican / Pterodactyl Native (`egg-gate.json`):** Ships a ready-to-import [`egg-gate.json`](egg-gate.json) supporting both prebuilt Gate downloads and on-panel source compilation from `GATE_PLUGINS`.
- **Pure Static Cross-Compiled Binaries:** Builds `CGO_ENABLED=0 -ldflags="-s -w"` binaries for Linux AMD64/ARM64, macOS Apple Silicon/Intel, and Windows.

---

## 🚀 Quick Start

### 1. Auto-Discover or Use `plugins.txt`
Create `plugins.txt` next to `build.sh`:

```text
# Gate Extensions Suite
# Pinned to a revision: the same build every time.
github.com/andreisugu/stonyperms-gate@97e6162
github.com/andreisugu/gate-bettertab@v0.2.0

# Unpinned: these have no release tag yet, so each build resolves @latest.
# Add '@vX.Y.Z' once a tag exists to make the build reproducible.
github.com/andreisugu/gate-simplewhitelist
github.com/andreisugu/gate-hybridforwarding
github.com/andreisugu/gate-smartlimbo
github.com/andreisugu/gate-discord4gate
github.com/andreisugu/gate-skinschanger
```

Then run:
```bash
chmod +x ./build.sh && ./build.sh
```

Entries ending in `@<tag>` are pinned. `build.sh` prints the revision it resolved for
every plugin and warns — without failing — about each entry that floats: no version,
a branch such as `@main`, or `@latest`. See
[Plugin Input Formats](#-plugin-input-formats).

### 2. Pass Plugins via CLI Flags or Cross-Compile
```bash
./build.sh -p "../stonyperms-gate, github.com/andreisugu/gate-bettertab@v0.2.0"
./build.sh --target linux/arm64 -o gate-arm64
```

---

## 🧩 Plugin Input Formats

| Format | Example | Resolution Behavior |
| :--- | :--- | :--- |
| **Relative Path** | `../gate-bettertab` | Reads local `go.mod` and wires a local `replace` directive |
| **Subdirectory** | `./plugins/my-custom-plugin` | Bundles subdirectory module directly into `gate.go` |
| **Go Module Path** | `github.com/andreisugu/gate-discord4gate` | Fetches module via `go get` |
| **HTTPS / SSH Git URL** | `https://github.com/andreisugu/gate-hybridforwarding.git` | Normalizes `.git` / SSH form into Go module path |
| **Pinned Tag / Commit** | `github.com/andreisugu/stonyperms-gate@97e6162` | Fetches that exact revision; a branch name floats |

Pin with a release tag, not a branch. `@main` resolves to whatever `main` is at build
time, so the same `plugins.txt` can produce two different permission systems a week
apart, and older output cannot be reproduced from the file that made it. A tag names
one revision forever; a commit id (`@a1b2c3d`) does too. `build.sh` prints the
revision it resolved for every plugin and warns — without failing — about any entry
that floats: no version, a branch, or `@latest`.

`stonyperms-gate` is pinned by commit because its only tag, `v0.3.0`, was cut under the
repository's former name and still declares the old module path, so `@v0.3.0` fails to
resolve under the new one. Swap the commit id for `@v0.4.0` — or whatever the next tag
is called — as soon as it is cut.

---

## 🦅 Pelican & Pterodactyl Egg

Import the bundled [`egg-gate.json`](egg-gate.json) into Pelican or Pterodactyl:

- **Prebuilt Mode:** Leave `GATE_PLUGINS` empty to download the official static `minekube/gate` release for `amd64`/`arm64`.
- **Custom Plugin Mode:** Set `GATE_PLUGINS` (comma, space, or newline separated) — the installer compiles your custom static `./gate` binary inside the container with `--low-ram` safeguards while preserving existing `config.yml` and plugin configs.

```bash
SERVER_BINARY="gate" \
GATE_PLUGINS="github.com/andreisugu/stonyperms-gate@97e6162, github.com/andreisugu/gate-bettertab@v0.2.0, github.com/andreisugu/gate-simplewhitelist" \
LOW_RAM=1 ./build.sh --low-ram
```

`gate-simplewhitelist` has no release tag yet, so it floats on `@latest`; pin it the
same way once it is tagged.

---

## 📖 CLI & Environment

<details>
<summary><strong>Command-Line Options & Environment Variables Reference</strong></summary>

```text
Usage: ./build.sh [OPTIONS]

OPTIONS:
    -p, --plugins <list>     Comma/space-separated local paths, Go modules, or Git URLs
    -f, --file <path>        Plugin manifest path (default: plugins.txt if present)
    -o, --output <path>      Output binary path (default: ./gate or $SERVER_BINARY)
    -v, --version <tag>      Upstream Gate version or tag (default: latest)
    -t, --target <os/arch>   Target platform (e.g. linux/amd64, linux/arm64, darwin/arm64)
    -d, --debug              Preserve symbol tables and DWARF debug info
    -c, --clean              Clean build artifacts and Go caches
    --low-ram                Reduce build concurrency for low-memory containers
    --no-patch               Skip ELF interpreter patching on Linux
    --dry-run                Generate gate.go and go.mod without compiling
    -h, --help               Show help
```

| Variable | Description | Default |
| :--- | :--- | :--- |
| `GATE_PLUGINS` | Comma/space/newline plugin list | `""` |
| `PLUGIN_FILE` | Path to plugin manifest file | `plugins.txt` |
| `SERVER_BINARY` / `OUTPUT_BINARY` | Target compiled binary path | `gate` |
| `GATE_VERSION` | Upstream Gate version to pin | `latest` |
| `TARGET_OS` / `TARGET_ARCH` | Cross-compile OS and architecture | Host |
| `GOPROXY` | Go module proxy URL | `https://proxy.golang.org,direct` |

</details>

---

## 🔄 Build Flow & Docker Example

```mermaid
flowchart TD
    A["Run ./build.sh"] --> B{"Toolchain Check (go)"}
    B -->|"Missing (Container)"| C["Install via apk / apt-get"]
    B -->|"Missing (NixOS)"| D["Wrap in nix shell"]
    B -->|"Present"| E["Resolve Inputs (-p, GATE_PLUGINS, plugins.txt, ../gate-*)"]
    C --> E
    D --> E
    E --> F["Deduplicate & Generate gate.go"]
    F --> G["go mod tidy / get & Static Build (CGO=0)"]
    G --> H["Static Gate Binary (./gate)"]
```

```dockerfile
FROM golang:1.26-alpine AS builder
WORKDIR /src
RUN apk add --no-cache bash git ca-certificates
COPY . .
RUN chmod +x ./build.sh && ./build.sh

FROM alpine:latest
WORKDIR /app
COPY --from=builder /src/gate /app/gate
COPY --from=builder /src/config /app/config/
EXPOSE 25565
CMD ["./gate"]
```

---

## 🌐 Minekube Gate Extensions Suite

| Project | Role | Stack |
| :--- | :--- | :--- |
| [`stonyperms-gate`](https://github.com/andreisugu/stonyperms-gate) | LuckPerms-style permissions: contexts, tracks, weights, inheritance & wildcards, plus a scoped read/write HTTP + SSE API for cross-server sync | `Go 1.26` |
| [`stonyperms-java`](https://github.com/andreisugu/stonyperms-java) | Paper & Fabric backend adapters, live SSE, `/stonyperms` commands (`/sp` in standalone mode), Vault & PlaceholderAPI on Paper | `Java 25` |
| [`gate-bettertab`](https://github.com/andreisugu/gate-bettertab) | Animated RGB / MiniMessage TAB lists, server groups, weights & placeholders | `Go 1.26` |
| [`gate-discord4gate`](https://github.com/andreisugu/gate-discord4gate) | Bidirectional Discord <> Minecraft chat, slash commands & webhook avatars | `Go 1.26` |
| [`gate-hybridforwarding`](https://github.com/andreisugu/gate-hybridforwarding) | Per-backend Velocity Modern, Legacy BungeeCord, BungeeGuard & None forwarding | `Go 1.26` |
| [`gate-simplewhitelist`](https://github.com/andreisugu/gate-simplewhitelist) | Lock-free `atomic.Pointer` whitelist by username, UUID, IP & CIDR | `Go 1.26` |
| [`gate-skinschanger`](https://github.com/andreisugu/gate-skinschanger) | Resilient multi-provider & Mineskin URL skin switcher with live backend refresh | `Go 1.26` |
| [`gate-smartlimbo`](https://github.com/andreisugu/gate-smartlimbo) | Limbo failover, protected sandbox & batched backend auto-reconnect queues | `Go 1.26` |
| **[`gate-plugin-builder`](https://github.com/andreisugu/gate-plugin-builder)** *(this repo)* | Zero-config static Gate bundler (`build.sh`) + Pelican / Pterodactyl egg | `Shell` |

**Questions or setup help?** Join the shared Discord for the whole Gate extensions suite: **[discord.gg/hMpK3QpXKn](https://discord.gg/hMpK3QpXKn)**

---

## 📄 License

Licensed under the [Apache License 2.0](LICENSE) © Andrei.
