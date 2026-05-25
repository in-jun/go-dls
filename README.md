# go-dls

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
[![Go Report Card](https://goreportcard.com/badge/github.com/in-jun/go-dls)](https://goreportcard.com/report/github.com/in-jun/go-dls)

Minimal NVIDIA Delegated License Service (DLS) implementation in Go. Single binary, one external dependency.

## Features

- Full NVIDIA NLS auth and leasing protocol (compatible with vGPU driver 17.x)
- PKCE-based token exchange (RFC 7636)
- RSA-2048 JWT signing with auto-generated self-signed TLS certificate
- SQLite-backed lease and origin persistence
- Web management UI at `/-/manage`
- Client token (`.tok`) download at `/-/client-token`

## Quick Start

```bash
docker run -d \
  -e DLS_URL=your-server-ip \
  -p 443:443 \
  -v dls-cert:/app/cert \
  -v dls-db:/app/db \
  injundev/go-dls
```

Download the client token and place it in the guest VM:

```bash
mkdir -p /etc/nvidia/ClientConfigToken
curl -sk https://your-server-ip/-/client-token -o /etc/nvidia/ClientConfigToken/client_configuration_token.tok
systemctl restart nvidia-gridd
```

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DLS_URL` | `localhost` | Server hostname or IP (embedded in .tok) |
| `DLS_PORT` | `443` | HTTPS listen port |
| `CERT_DIR` | `/app/cert` | Directory for TLS key and certificate |
| `DB_DSN` | `/app/db/db.sqlite` | SQLite database path |
| `LEASE_EXPIRE_DAYS` | `90` | Lease validity in days |
| `LEASE_RENEWAL_PERIOD` | `0.15` | Renewal threshold (ratio of lease duration) |
| `TOKEN_EXPIRE_DAYS` | `1` | Access token validity in days |

## Build

```bash
go build -o dls .
```

```bash
docker build -t go-dls .
```
