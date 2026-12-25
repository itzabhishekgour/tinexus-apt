# Tinexus OS APT Repository

Signed APT package archive for **Tinexus OS**, served via HTTPS at
`https://apt.tinexus.in/`.

## Suites

| Suite | Audience |
|---|---|
| `stable` | End users (default in ISO) |
| `testing` | Pre-release validation |

## Archive Signing Key (Public)

- **Fingerprint:** `1037 20E5 21A2 AB0B 579E  6D5D 6CD4 D215 C251 00DF`
- **UID:** `Tinexus OS Archive Signing Key <tinexuscore@gmail.com>`
- **Key:** RSA 4096, expires `2028-12-24`
- **Keyring:** `https://apt.tinexus.in/tinexus-archive-keyring.gpg`

## Setup

```bash
sudo curl -fsSL https://apt.tinexus.in/tinexus-archive-keyring.gpg \
  -o /usr/share/keyrings/tinexus-archive-keyring.gpg
gpg --show-keys --with-fingerprint /usr/share/keyrings/tinexus-archive-keyring.gpg

sudo tee /etc/apt/sources.list.d/tinexus.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.tinexus.in/
Suites: stable
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/tinexus-archive-keyring.gpg
EOF

sudo apt update
```
