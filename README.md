# homelab

The setup behind **[Self Host Compass](https://selfhostcompass.com)** — a real, self-hosted stack my
household actually depends on, plus the sanitized configs and notes behind it.

I'm James. I've been self-hosting since 2010 — from services on a spare PC, to a Synology (that I lost to a
ransomware wave in 2019 and rebuilt from scratch), to what's below. I write it up at
**[selfhostcompass.com](https://selfhostcompass.com)** and **[itsjamesbrooks.com](https://itsjamesbrooks.com)**.

> **Sanitized on purpose.** Everything here is scrubbed of secrets, real IPs, and internal hostnames — these
> are the *patterns* I run, written to be reused, not my live config dumps. Bring your own `.env`.

## The hardware

| Box | Hardware | Role |
|---|---|---|
| **kratos** | Minisforum N5 Pro — Ryzen AI 9 HX 370, 96 GB, ~13 TB + external RTX 3060 Ti (OcuLink) | Proxmox host — local AI (a 33B model on the iGPU) + the NAS / backup target |
| **pve7** | HP EliteDesk 600 G3 Mini — i5-6500T | Core services: reverse proxy, SSO, vault, git, docs |
| **bee7 · trigkey · krumi** | Fanless N-series / GK3Plus minis | Always-on core — DNS, dashboards, monitoring, small apps |
| **media** | Minisforum N5 Air | Plex + Audiobookshelf |
| **TerraMaster F4-212** | 4-bay NAS | Backup target (Proxmox Backup Server) |
| **the Pi swarm** | Raspberry Pi 4 fleet | Automation nodes + dev containers |
| **network** | UniFi UDM Pro + 16-port PoE | Gateway, VLANs, firewall/IPS |
| **power** | 2× APC 1500 + CyberPower CP1500 | UPS backup for the whole stack |

## The stack
- **Virtualization / backup:** Proxmox VE (LXC + VMs) + Proxmox Backup Server (nightly, off-host)
- **Edge / access:** Traefik reverse proxy · Authentik SSO (forward-auth) · Pi-hole DNS · Cloudflare tunnel
- **Apps:** Vaultwarden · Gitea · Paperless · Plane · Firefly III · self-hosted Supabase · GlitchTip ·
  Uptime Kuma + Grafana · Plex · Audiobookshelf
- **Local AI:** Ollama running a 33B model on kratos's integrated GPU —
  [~71 GB of VRAM off an APU](https://selfhostcompass.com/guides/apu-igpu-71gb-vram/)

## What's in here
- **[`traefik-authentik/`](traefik-authentik/)** — the reverse-proxy + single-sign-on pattern I put in front
  of every app (Traefik forward-auth → Authentik).
- **[`proxmox-apu-gpu/`](proxmox-apu-gpu/)** — freeing an AMD APU iGPU for ROCm/Ollama, the ~71 GB-VRAM trick.
- **[`compose-examples/`](compose-examples/)** — sanitized `docker-compose` examples for services behind the proxy.

## License
[MIT](LICENSE) — take what's useful.
