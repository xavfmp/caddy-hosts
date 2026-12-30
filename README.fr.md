<!-- translated-from: README.md 5c123fedd46066264320b6171da7b6d047645171 -->
# caddy-hosts

[English](README.md) · **Français**

Un tout petit outil Bash en ligne de commande pour gérer les hôtes virtuels de [Caddy](https://caddyserver.com/), avec **un fichier par site**, en toute sécurité.

Plus de gros Caddyfile à modifier à la main : ajoutez, retirez ou modifiez un site en une commande. Chaque changement est vérifié par `caddy validate` **avant** le rechargement de Caddy, et annulé en cas d'échec : une faute de frappe ne fait jamais tomber votre reverse proxy.

```
caddy-hosts add <domaine> <cible> [--http-only] [--protect] [commentaire]
caddy-hosts del <domaine>
caddy-hosts list
caddy-hosts show <domaine>
caddy-hosts edit <domaine>     # ouvre $EDITOR, puis vérifie et recharge
caddy-hosts reload             # vérifie et recharge seulement
```

```console
$ caddy-hosts add app.example.com 10.0.0.5:8080 "my app"
Caddy reloaded.
Added: app.example.com -> 10.0.0.5:8080 (my app)

$ caddy-hosts add admin.example.com 10.0.0.7:3000 --protect "behind Authelia"
```

## Ce que l'outil génère

`/etc/caddy/sites/app.example.com.caddy` :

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

- **Un journal d'accès JSON par site**, toujours présent. Pratique pour les outils qui lisent les journaux, comme [CrowdSec](https://www.crowdsec.net/), et qui demandent un journal par hôte.
- `--http-only` sert `http://domaine` sans TLS.
- `--protect` ajoute un bloc `forward_auth` [Authelia](https://www.authelia.com/) (voir plus bas).

## Installation

```sh
sudo install -m 755 caddy-hosts /usr/local/bin/caddy-hosts
```

Votre `/etc/caddy/Caddyfile` doit importer le dossier des sites :

```caddy
import sites/*.caddy
```

Prérequis : Bash, Caddy, systemd (`systemctl reload caddy`) et un utilisateur système `caddy` (la vérification se fait sous cet utilisateur, voir Remarques).

## Authelia (`--protect`)

```sh
# Authelia local, sur le même réseau (défaut : 127.0.0.1:9091)
AUTHELIA_UPSTREAM=10.0.0.2:9091 caddy-hosts add app.example.com 10.0.0.5:8080 --protect

# instance distante en HTTPS : l'en-tête Host est remplacé automatiquement
AUTHELIA_UPSTREAM=https://auth.example.com caddy-hosts add app.example.com 10.0.0.5:8080 --protect
```

À savoir :

- Sans `--protect`, un nouvel hôte n'est **pas** derrière Authelia, même si une règle `access_control` correspond à son domaine. Les règles ne s'appliquent qu'aux requêtes qui atteignent réellement le point d'accès forward-auth d'Authelia.
- N'utilisez jamais `--protect` sur le portail Authelia lui-même.
- Avec un Authelia **distant**, le Caddy placé devant lui doit faire confiance à l'IP de votre proxy. Sinon, il écrase `X-Forwarded-Host` et Authelia évalue le mauvais domaine (la redirection `rd=` pointe vers le portail lui-même) :
  ```caddy
  {
  	servers {
  		trusted_proxies static <ip-publique-de-votre-proxy>
  	}
  }
  ```
- Authelia doit aussi avoir des règles `access_control` pour les domaines protégés, et un `domain` de cookie de session qui les couvre.

## Configuration

Variables d'environnement, toutes facultatives :

| Variable | Défaut |
|---|---|
| `SITES_DIR` | `/etc/caddy/sites` |
| `CADDYFILE` | `/etc/caddy/Caddyfile` |
| `LOG_DIR` | `/var/log/caddy` |
| `AUTHELIA_UPSTREAM` | `127.0.0.1:9091` |

## Remarques

- `caddy validate` ouvre au passage les fichiers de journaux configurés. Lancé en root, il laisserait des fichiers appartenant à root, dans lesquels l'utilisateur `caddy` du service ne peut pas écrire : le rechargement échouerait alors. Le script vérifie donc sous l'utilisateur `caddy` (`runuser -u caddy`) et corrige le propriétaire de `LOG_DIR` après une vérification réussie.
- Lancez-le en root (il recharge le service et écrit dans `/etc/caddy`).

## Licence

MIT
