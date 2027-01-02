# Setup and operation

Set variables in the environment or in a `.env` file in the working directory, then restart Zondarr.

## Master key

Generate a key once, with `openssl rand -base64 32`. Set it in one of these, never both:

| Variable | Holds |
| --- | --- |
| `ZONDARR_SECRET_KEY` | the key itself |
| `ZONDARR_SECRET_KEY_FILE` | the path of a file with the key, such as a Docker secret |

> [!WARNING]
> On an existing install, never generate a new key to get past an error. Zondarr would start, but it could no longer read the secrets it has stored.

If the key is missing or refused, set it again exactly as you saved it. Look for a variable lost in an upgrade, a stray space, a missing character or quotes that became part of the key.

If you changed the key by mistake, set the old one back. If you must change it, enter every stored secret again afterwards.

## Database

Give the database a folder of its own, on a persistent volume. The database is `data/zondarr.db` in the working directory, unless `ZONDARR_DATABASE_PATH` names another file.

To back up, stop Zondarr and copy the whole folder. The `.db` file alone is not a backup: some or all of the data, even the owner account, can be in the files beside it. Keep a copy of the master key too, but not in the same place.

To restore, stop Zondarr, replace the whole folder with the copy, and use the same master key. After a bad upgrade, also go back to the version the backup was made with.

## Reverse proxy

Pass the browser's `Host` header on to Zondarr. In nginx, use `proxy_set_header Host $http_host;`. If your proxy can't do that, set the address yourself:

| Variable | Holds | Default |
| --- | --- | --- |
| `ORIGIN` | the address browsers use, such as `https://zondarr.example`, without a path; leave it out rather than empty | none |

If you see "Access denied" when you submit a form, `ORIGIN` doesn't match the address in the browser exactly, or it isn't set and the proxy changes the `Host` header.

> [!WARNING]
> Once someone opens Zondarr over HTTPS, their browser uses only HTTPS for that host name, on every port, for a year. Before you turn on HTTPS, give Zondarr its own host name if other apps there use plain HTTP.

## Server

Change these only if the defaults don't suit you:

| Variable | Holds | Default |
| --- | --- | --- |
| `HOST` | the address to listen on | all interfaces |
| `PORT` | the port to listen on | `3000` |
| `SHUTDOWN_TIMEOUT` | seconds that open requests get to finish when stopping | `30` |
| `CONNECTION_IDLE_TIMEOUT` | seconds before an idle connection closes, at most 255 | `10` |
| `BODY_SIZE_LIMIT` | the largest request body | `512K` |

In a container, allow more than 5 seconds on top of `SHUTDOWN_TIMEOUT` for stopping. With the default, set `stop_grace_period: 40s` in Compose. Docker's own 10 seconds can end Zondarr before it closes the database.

## Health checks

Use `/healthz/live` for a container's health check, so a database fault doesn't restart Zondarr over and over. Use `/healthz` for monitoring.

| Path | Answers 200 while |
| --- | --- |
| `/healthz/live` | Zondarr serves requests |
| `/healthz/ready` | the database answers, otherwise 503 |
| `/healthz` | the database answers, otherwise 503; the response names the failed check |

## Logs

Read the logs from standard output, one JSON entry per line.

Passwords, tokens and keys are removed from log entries. Until you create the owner account, setup tokens are printed beside them in plain text, so keep the output private: whoever reads a valid token can claim Zondarr.
