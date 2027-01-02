<p align="center">
  <img src="static/zondarr-logo.svg" alt="zondarr logo" width="160" height="156">
</p>

<h1 align="center">zondarr</h1>

<p align="center">
  <strong>Invitations and user management for Plex and Jellyfin</strong>
</p>

<p align="center">
  <a href="https://github.com/edbfi/zondarr/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/zondarr/ci.yml?branch=main&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
  <a href="https://github.com/oven-sh/bun" title="Bun source"><img src="https://img.shields.io/badge/Bun-000000?style=flat&amp;logo=bun&amp;logoColor=white" alt="Bun"></a>
  <a href="https://github.com/microsoft/TypeScript" title="TypeScript source"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&amp;logo=typescript&amp;logoColor=white" alt="TypeScript"></a>
  <a href="https://github.com/sveltejs/kit" title="SvelteKit source"><img src="https://img.shields.io/badge/SvelteKit-FF3E00?style=flat&amp;logo=svelte&amp;logoColor=white" alt="SvelteKit"></a>
  <br>
  <a href="https://github.com/edbfi/zondarr/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--or--later-blue?style=flat" alt="License: AGPL-3.0-or-later"></a>
</p>

Zondarr will let you invite people to your Plex and Jellyfin servers with a link, guide them through joining, and manage their access. You host it yourself.

> [!IMPORTANT]
> **Rewrite in progress.** You can create the owner account, but not sign in, connect a server or invite anyone yet.
> The [previous version](https://github.com/edbfi/zondarr/tree/legacy-old/v1) is on its own branch.

## Quick start

You need [Bun](https://bun.com) 1.5, Git and OpenSSL.

```sh
git clone https://github.com/edbfi/zondarr
cd zondarr
bun ci
bun run --bun build
(umask 077; set -C; echo "ZONDARR_SECRET_KEY=$(openssl rand -base64 32)" > .env)
bun run --bun preview
```

The console prints a setup token. Open <http://localhost:3000/setup>, enter the token, and choose the owner's username and password.

> [!WARNING]
> Your master key is in `.env`. Keep a copy somewhere else, apart from the database. Secrets that Zondarr stores can't be read without it. Never replace it to get past an error.

## Configuration

| Variable | What to set |
| --- | --- |
| `ZONDARR_SECRET_KEY` | The [master key](docs/setup.md#master-key). Required, unless `ZONDARR_SECRET_KEY_FILE` names a file that holds it. |
| `ZONDARR_DATABASE_PATH` | Where the [database](docs/setup.md#database) goes, if not `data/zondarr.db`. |
| `ORIGIN` | The [address browsers use](docs/setup.md#reverse-proxy), if a reverse proxy changes the `Host` header. |

[Setup and operation](docs/setup.md) also covers backups, health checks, logs and server limits.

## License

[AGPL-3.0-or-later](LICENSE). Third-party components keep their own licenses and notices, and earlier license grants still apply.
