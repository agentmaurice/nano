# AgentMaurice Nano

**AgentMaurice Nano** (`nano-maurice`) is a lightweight Rust edge node for [AgentMaurice](https://agentmaurice.ai). It compiles into a single static musl binary (~6 MB, ~5–20 MB RAM) designed for NAS devices (Synology, etc.), Raspberry Pi, small Linux hosts, and local hardware.

It connects local devices, Home Assistant instances, and sensors to your AgentMaurice agents as MCP tools—without opening inbound ports and with every action governed by cryptographically signed capability grants.

This repository is a **source-free distribution repository**: it publishes the signed release archives, checksums, installer script, and container metadata for AgentMaurice Nano (`linux/amd64` and `linux/arm64`). Source code is proprietary and is not hosted here.

## What AgentMaurice Nano does

- **Governed local execution**: Every tool invocation is verified locally against Ed25519 capability grants, mandates, and revocation snapshots before any physical or local effect runs.
- **Secure edge transports**: Connects to AgentMaurice over Iroh (private relay or direct) or local MQTT 5 with mutual TLS (mTLS) and signed JWS envelopes.
- **Local bridges & hardware**: Exposes Home Assistant entities (lights, switches, sensors, scenes) and Linux GPIO/I2C peripherals as typed MCP tools.
- **Signed, opt-in updates**: Updates are never installed automatically. `nano-maurice update check` checks for new releases, and `nano-maurice update install --yes` verifies SHA-256 and a build-pinned Minisign Ed25519 signature before atomically replacing the binary.

## Install on Linux (`amd64` / `arm64`)

Download and run the installer (resolves releases from `https://get.agentmaurice.app`, verifies SHA-256, and verifies the Minisign signature when `minisign` is installed):

```sh
curl -fsSL https://github.com/agentmaurice/nano/releases/latest/download/install.sh | sh
```

Or inspect the installer before running it:

```sh
install_tmp="$(mktemp -d)"
curl -fsSL https://github.com/agentmaurice/nano/releases/latest/download/install.sh -o "$install_tmp/install.sh"
sh "$install_tmp/install.sh" --dir "$HOME/.local/bin"
```

Verify the installed binary:

```sh
nano-maurice --json version
```

## Run with Docker (NAS / Raspberry Pi / Linux)

A minimal multi-arch OCI image (`linux/amd64` and `linux/arm64`, `scratch` + CA certificates, non-root UID `65532`, ~3.3 MB compressed) is published on GitHub Container Registry:

```sh
docker run --rm ghcr.io/agentmaurice/nano:latest --json version
```

Example `compose.yaml` service:

```yaml
services:
  nano-maurice:
    image: ghcr.io/agentmaurice/nano:latest
    restart: unless-stopped
    user: "65532:65532"
    command: ["run", "--config", "/etc/nano-maurice/nano-maurice.toml"]
    volumes:
      - ./nano-maurice.toml:/etc/nano-maurice/nano-maurice.toml:ro
      - ./data:/var/lib/nano-maurice
```

## Direct downloads & signature verification

- **Release manifest (`stable`)**: `https://get.agentmaurice.app/products/nano-maurice/latest.json?channel=stable`
- **Direct archive download (HTTP 200, no redirect)**:
  - `linux/arm64`: `https://get.agentmaurice.app/products/nano-maurice/download?os=linux&arch=arm64&version=latest&type=archive`
  - `linux/amd64`: `https://get.agentmaurice.app/products/nano-maurice/download?os=linux&arch=amd64&version=latest&type=archive`
- **Detached Minisign signature**: append `&type=signature` (or download `<archive>.minisig` from [Releases](https://github.com/agentmaurice/nano/releases)).

Verify an archive offline with [Minisign](https://jedisct1.github.io/minisign/) using the pinned release public key:

```sh
minisign -V \
  -P RWTsM84NiUxUTEn5RDOtZ/pnx23Z0GnCXWuCk05zgWhtca1uGnRAGISj \
  -m nano-maurice_v0.1.0_linux_arm64_musl.tar.gz \
  -x nano-maurice_v0.1.0_linux_arm64_musl.tar.gz.minisig
```

## Updating an existing installation

```sh
nano-maurice update check --json
nano-maurice update install --yes
```

## Related links

- Website: [agentmaurice.ai](https://agentmaurice.ai)
- AgentMaurice One & CLI releases: [agentmaurice/maurice](https://github.com/agentmaurice/maurice)
- All Nano releases: [agentmaurice/nano/releases](https://github.com/agentmaurice/nano/releases)
