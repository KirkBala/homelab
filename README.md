# homelab

docker and nginx configs for my home ubuntu server behind [kirkbala.ca](https://kirkbala.ca).

all public traffic comes in through an outbound cloudflare tunnel (no open http/https ports on the router), and private services stay behind tailscale + 2fa.

## stack

| service | role | access |
| --- | --- | --- |
| nginx | serves `kirkbala.ca` and static desk assets | public via cloudflare tunnel |
| 2fa gateway | password + totp gate for admin apps | private |
| pi-hole | lan dns and ad blocking | local network |
| tailscale | remote access to jellyfin and admin tools | vpn only |
| minecraft | java server with daily automated backups | public |

## repo contents

```text
portal/
├── compose.yaml   # read-only nginx container (40m ram / 0.25 cpu cap)
└── nginx.conf     # explicit route allowlist, 404 fallback, security headers
```

run the public portal stack:

```bash
cd portal
docker compose up -d
```

## notes from running this

- **pi-hole vs `systemd-resolved` after a power outage:** the box booted with the clock ~50 days behind and `systemd-resolved` grabbed port 53 before pi-hole started. fixed by resyncing ntp/rtc, setting `DNSStubListener=no` in `/etc/systemd/resolved.conf.d/`, and relinking `/etc/resolv.conf`.
- **docker single-file bind mounts:** replacing `index.html` or `nginx.conf` with `mv` swaps the inode so nginx keeps serving the old file until restarted. updates need to overwrite in place (`cat staged > target`) and reload nginx for config changes.

configs here are sanitized (no secrets, tokens, or private ips).
