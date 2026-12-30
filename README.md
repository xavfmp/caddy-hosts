# caddy-hosts

**English** · [Français](README.fr.md)

A tiny Bash CLI to manage [Caddy](https://caddyserver.com/) virtual hosts as **one file per site**, safely.

No hand-editing of a big Caddyfile: add, remove or edit a vhost with one command. Every change is validated with `caddy validate` **before** Caddy is reloaded, and rolled back if it fails, so a typo never takes your reverse proxy down.

```
caddy-hosts add <domain> <upstream> [--http-only] [--protect] [comment]
caddy-hosts del <domain>
caddy-hosts list
caddy-hosts show <domain>
caddy-hosts edit <domain>      # opens $EDITOR, validates + reloads after
caddy-hosts reload             # validate + reload only
```

```console
$ caddy-hosts add app.example.com 10.0.0.5:8080 "my app"
Caddy reloaded.
Added: app.example.com -> 10.0.0.5:8080 (my app)

$ caddy-hosts add admin.example.com 10.0.0.7:3000 --protect "behind Authelia"
```

## What it generates

`/etc/caddy/sites/app.example.com.caddy`:

```caddy
app.example.com {
	encode zstd gzip
	log {
		output file /var/log/caddy/app.example.com.log {
			roll_size 10mb
			roll_keep 5
		}
		format json
	}
	reverse_proxy 10.0.0.5:8080
}
```

- **Per-site JSON access log**, always included. Handy for log-based tools such as [CrowdSec](https://www.crowdsec.net/) that need one log per host.
- `--http-only` serves `http://domain` without TLS.
- `--protect` adds an [Authelia](https://www.authelia.com/) `forward_auth` block (see below).

## Install

```sh
sudo install -m 755 caddy-hosts /usr/local/bin/caddy-hosts
```

Your `/etc/caddy/Caddyfile` must import the sites directory:

```caddy
import sites/*.caddy
```

Requirements: Bash, Caddy, systemd (`systemctl reload caddy`), and a `caddy` system user (validation runs as that user, see Notes).

## Authelia (`--protect`)

```sh
# local Authelia on the same network (default: 127.0.0.1:9091)
AUTHELIA_UPSTREAM=10.0.0.2:9091 caddy-hosts add app.example.com 10.0.0.5:8080 --protect

# remote instance over HTTPS: a Host header override is added automatically
AUTHELIA_UPSTREAM=https://auth.example.com caddy-hosts add app.example.com 10.0.0.5:8080 --protect
```

Things worth knowing:

- Without `--protect` a new host is **not** behind Authelia, even if an `access_control` rule matches its domain. Rules only fire for requests that actually reach Authelia's forward-auth endpoint.
- Never use `--protect` on the Authelia portal itself.
- With a **remote** Authelia, the Caddy in front of it must trust your proxy's IP, otherwise it overwrites `X-Forwarded-Host` and Authelia evaluates the wrong domain (the `rd=` redirect points to the portal itself):
  ```caddy
  {
  	servers {
  		trusted_proxies static <your-proxy-public-ip>
  	}
  }
  ```
- Authelia must also have `access_control` rules for the protected domains, and a session cookie `domain` covering them.

## Configuration

Environment variables (all optional):

| Variable | Default |
|---|---|
| `SITES_DIR` | `/etc/caddy/sites` |
| `CADDYFILE` | `/etc/caddy/Caddyfile` |
| `LOG_DIR` | `/var/log/caddy` |
| `AUTHELIA_UPSTREAM` | `127.0.0.1:9091` |

## Notes

- `caddy validate` opens the configured log files as a side effect. Run as root it would leave root-owned log files that the `caddy` service user can't write to, and the reload would then fail. The script therefore validates as the `caddy` user (`runuser -u caddy`) and fixes ownership of `LOG_DIR` after a successful check.
- Run it as root (it reloads the service and writes in `/etc/caddy`).

## License

MIT
