# Woodpecker CI on a Raspberry Pi

A Docker Compose setup for a CI server. It runs
[Woodpecker CI](https://woodpecker-ci.org) at home on a Raspberry Pi, with
[Caddy](https://caddyserver.com) in front to handle HTTPS.

This repo only covers the CI server. The pipelines live in the site's own
repo, in its `.woodpecker/` folder.

## What runs

| Container | Job |
| --- | --- |
| `caddy` | Gets the Let's Encrypt certificate and passes traffic to Woodpecker. The only container with a port open to the internet (443). |
| `woodpecker-server` | Web interface, GitHub login, webhooks and the SQLite database. |
| `woodpecker-agent` | Runs the pipelines, one workflow at a time. |

## Files

| File | Purpose |
| --- | --- |
| `docker-compose.yml` | The three containers and their settings. |
| `Caddyfile` | HTTPS and reverse proxy settings. |
| `.env.example` | Template for the secrets file. |
| `.env` | The real secrets. Never committed. |

## Requirements

- A Raspberry Pi running the 64-bit version of Raspberry Pi OS (`uname -m`
  should say `aarch64`).
- Docker Engine with the Compose plugin.
- A hostname that points to your public IP address.
- TCP port 443 forwarded from your router to the Pi. Give the Pi a fixed
  address on your network so the forward keeps working.
- A GitHub OAuth app (**Settings > Developer settings > OAuth Apps**), with:
  - Homepage URL: `https://<your hostname>`
  - Authorization callback URL: `https://<your hostname>/authorize`

Port 80 isn't needed. Caddy proves it controls the hostname over port 443.

## Setup

1. Clone this repo to `~/woodpecker` on the Pi and go into it.

2. Create the secrets file, readable only by you:

   ```bash
   install -m 600 .env.example .env
   openssl rand -hex 32   # Use this for WOODPECKER_AGENT_SECRET.
   nano .env
   ```
3. Set CI_HOSTNAME in .env to your own hostname.

4. Start everything and check that it's running:

   ```bash
   docker compose up -d
   docker compose ps
   docker compose logs caddy | grep -i certificate
   ```

5. Sign in with GitHub at your hostname and enable the repo you want to build.

6. Push a commit, then check **Settings > Webhooks > Recent Deliveries** in
   that repo on GitHub. A 2xx response means GitHub can reach the Pi.

## Upgrading

The two Woodpecker images are pinned, and must stay on the same version.

1. Read the [release notes](https://github.com/woodpecker-ci/woodpecker/releases).
2. Take a backup (see below).
3. Change both version numbers in `docker-compose.yml`.
4. Run `docker compose pull && docker compose up -d`.

Caddy follows the `caddy:2` tag, so step 4 updates it too.

## Backup and restore

The database holds users, build history and the pipeline secrets, including
deploy keys. Treat a backup as you would a password, and store it somewhere
other than the Pi.

The volume name below assumes the folder is called `woodpecker`. Run
`docker volume ls` to check yours.

```bash
# Stop the server first so the database isn't being written to.
mkdir -p -m 700 backups
docker compose stop woodpecker-server
docker run --rm \
  -v woodpecker_woodpecker-server-data:/data:ro \
  -v "$PWD/backups:/backup" \
  alpine tar czf "/backup/woodpecker-$(date +%F).tar.gz" -C /data .
docker compose start woodpecker-server
```

To restore onto a new Pi, follow steps 1 to 3 of the setup, then:

```bash
# Create the containers and volumes without starting them.
docker compose create
docker run --rm \
  -v woodpecker_woodpecker-server-data:/data \
  -v "$PWD/backups:/backup:ro" \
  alpine tar xzf /backup/woodpecker-YYYY-MM-DD.tar.gz -C /data
docker compose up -d
```

Keep a copy of `.env` in a password manager as well. It isn't in the backup.

## Example: Drupal

`examples/drupal/` has a sample CI image and pipeline for a Drupal 11 site.
Copy them into your site's repo rather than using them from here. Build the
image on the Pi before the first run:

```bash
docker build -t drupal-ci:php8.5-1 - < Dockerfile.ci
```

Change the tag whenever you change the Dockerfile, so each run shows which
image it used.

## Security notes

- The agent has access to the Docker socket, which amounts to root access on
  the Pi. Only enable repos whose contributors you trust, and don't approve
  pipelines from forks without reading the changes.
- Registration is closed. Only the GitHub account in `WOODPECKER_ADMIN` can
  sign in.
- `docker compose config` prints the real secrets. Don't paste its output
  anywhere public.
- If `.env` is ever committed, removing it isn't enough. Replace the GitHub
  client secret and the agent secret straight away.

## Licence

Released under the [MIT License](LICENSE).
