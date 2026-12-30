# AgentMaurice Nano

**AgentMaurice Nano** (`nano-maurice`) is a lightweight, standalone Rust edge node for [AgentMaurice](https://agentmaurice.app). It bridges local devices and home/site services (Home Assistant, MQTT, Zigbee2MQTT, Tasmota, Linux GPIO/I2C, and optional opt-in host shell control) to an AgentMaurice instance over mutually authenticated MQTT 5 or relay-only Iroh, using signed offline capabilities and explicit owner mandates.

> This is a **binary-only public distribution repository** (releases, checksums, Minisign signatures, and install scripts).

---

## Supported Platforms

| OS | Architecture | Artifact | Code Signing |
| :--- | :--- | :--- | :--- |
| **Linux** | `amd64` (`x86_64`) | Static musl `.tar.gz` + OCI image | Minisign Ed25519 |
| **Linux** | `arm64` (`aarch64`) | Static musl `.tar.gz` + OCI image | Minisign Ed25519 |
| **macOS** | `arm64` (Apple Silicon) | `.tar.gz` | Apple Developer ID + Apple Notarization + Minisign |
| **macOS** | `amd64` (Intel) | `.tar.gz` | Apple Developer ID + Apple Notarization + Minisign |
| **Windows** | `amd64` (`x86_64`) | `.zip` (`nano-maurice.exe`) | Authenticode (`CN=AgentMaurice`, RFC 3161) + Minisign |

---

## Quick Install

### Linux & macOS

```sh
curl -fsSL https://github.com/agentmaurice/nano/releases/latest/download/install.sh | sh
```

The installer resolves the latest release via `https://get.agentmaurice.app/products/nano-maurice/latest.json`, verifies SHA-256 (mandatory), Minisign signature (when `minisign` is installed), and Apple Developer ID chain on macOS, then runs `--json version` before installing atomically (`/usr/local/bin` as root, otherwise `~/.local/bin`).

Options: `--channel <stable|beta|dev>`, `--version <vX.Y.Z|latest>`, `--dir <path>`, `--dry-run`.

### Windows (PowerShell)

```powershell
irm https://github.com/agentmaurice/nano/releases/latest/download/install.ps1 | iex
```

The installer downloads `windows/amd64` over HTTPS with redirects disabled, verifies SHA-256, Minisign signature (when `minisign` is in `PATH`), Windows Authenticode (`CN=AgentMaurice` + RFC 3161 timestamp), and `--json version`, then installs to `%LOCALAPPDATA%\AgentMaurice\bin\nano-maurice.exe`.

### Docker / OCI (Linux `amd64` & `arm64`)

```sh
docker pull ghcr.io/agentmaurice/nano:latest
docker run --rm ghcr.io/agentmaurice/nano:latest --json version
```

Minimal multi-arch scratch image (~7 MB uncompressed, static musl binary + root CA bundle).

---

## Opt-In Host Shell Control (Disabled by Default)

Starting with **v0.1.2**, `nano-maurice` supports optional host shell execution (`e<id>.am_shell.cmd.exec`). It is **strictly disabled by default** and requires **all three** explicit opt-ins:

1. **Configuration (`nano-maurice.toml`)**:
   ```toml
   [shell]
   enabled = true
   allowed_cwd = ["/srv/work"]   # optional: confine cwd to canonicalized absolute directories
   max_timeout_ms = 9000         # optional: 100..=15000 (bounded by limits.call_timeout_ms)
   max_output_bytes = 8192       # optional: 256..=16384 combined UTF-8 stdout + stderr cap
   env_allowlist = []            # optional: extra env vars (environment is cleared by default)
   # program = "sh"              # Unix: "sh" (default); Windows: "cmd" (default) or "powershell"

   [[endpoint]]
   id = 10
   kind = "shell"
   backend = "local"
   ```
2. **Startup flag**: pass `--enable-shell` explicitly to `run` or `mqtt-server` (starting without `--enable-shell` fails closed with exit code `78`):
   ```sh
   nano-maurice --config /etc/nano-maurice/nano-maurice.toml run --enable-shell
   ```
3. **Owner mandate**: explicitly approve the `nano.e10.am_shell.cmd.exec` mandate during pairing.

Commands run with a cleared environment (`env_clear()` plus a minimal baseline allowlist), `stdin` closed, strict UTF-8 output bounds, and process-tree termination on timeout (Unix `killpg` process groups / Windows Job Objects with `CREATE_SUSPENDED`).

---

## Manual Verification (Minisign & SHA-256)

Every release archive includes a `.sha256` checksum and a prehashed Minisign Ed25519 signature (`.minisig`).

**Pinned Minisign public key:**

```text
RWTsM84NiUxUTEn5RDOtZ/pnx23Z0GnCXWuCk05zgWhtca1uGnRAGISj
```

Example verification (Linux / macOS):

```sh
sha256sum -c nano-maurice_v0.1.2_linux_amd64_musl.tar.gz.sha256
minisign -V -P RWTsM84NiUxUTEn5RDOtZ/pnx23Z0GnCXWuCk05zgWhtca1uGnRAGISj \
  -m nano-maurice_v0.1.2_linux_amd64_musl.tar.gz
```

---

## Signed Updates

`nano-maurice` never updates automatically. Operators check and apply signed updates explicitly:

```sh
nano-maurice --config /path/to/nano-maurice.toml update check --json
nano-maurice --config /path/to/nano-maurice.toml update install --yes
```

Updates verify the release manifest, SHA-256, and Minisign signature against the build-pinned public key before staging, self-checking (`--json version`), and atomically replacing the binary (Linux `.tar.gz`, macOS `.tar.gz`, Windows `.zip`).

---

## Links

- Releases & binaries: https://github.com/agentmaurice/nano/releases
- Release manifest (stable): https://get.agentmaurice.app/products/nano-maurice/latest.json?channel=stable
- Container images: https://github.com/agentmaurice/nano/pkgs/container/nano
