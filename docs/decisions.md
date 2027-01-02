# Decisions

Each entry is a decision and why it was made. Open entries keep their number when they're settled.
A settled decision the owner changes is rewritten in place with the date; git keeps the old text.
The stack entries are the stack every edbfi rewrite app shares
([Shared groundwork](../AGENTS.md#shared-groundwork)), cut down to what applies to zondarr.
Versions live in `package.json` and `bun.lock`.

## Decided

### D1. SvelteKit on one origin

Svelte 5 and SvelteKit 3, with TypeScript for browser and server code. SvelteKit serves pages, form
actions, API endpoints and assets on one origin, with server rendering on and interactive components
in the browser. Backend work happens in server routes, server `load` functions and form actions,
which call application services.

Why: one framework and one origin for both surfaces (the public join flow and the admin console)
keeps sessions, origin checks and deployment simple without the legacy app's separate web layer
relaying to a backend, and all five apps share it.

### D2. TypeScript 6, strict

The newest stable TypeScript 6.x (D26); TypeScript 7 waits until the Svelte tooling supports it.
Strict type checking, run explicitly (the `check` script): running TypeScript under Bun doesn't
type-check it. External input is validated at runtime.

Dependabot's TypeScript 7 PR stays open even while its checks fail (owner decision). Never close
it or tell Dependabot to ignore the major version: it brings the upgrade once the Svelte tooling
supports 7.

Why: [SvelteKit 3 requires TypeScript 6](https://svelte.dev/docs/kit/migrating-to-sveltekit-3#Updated-dependencies).

### D3. Bun everywhere, no Node

Bun is the runtime and package manager in development, CI and production. Tools run with `--bun`
(`bun run --bun`, `bunx --bun`) so their Node shebangs don't apply; no `node`, `npm` or `npx`.
Packages still come from the npm registry. `bun.lock` is committed and CI installs with
`bun install --frozen-lockfile`.

Why: one runtime for every step, and the official Bun adapter needs it.

### D4. One container, one process, one port

[`@sveltejs/adapter-bun`](https://svelte.dev/docs/kit/adapter-bun) builds a Bun server. zondarr runs
as one application process with one HTTP port in one container; container packaging lives in the
separate `zondarr-docker` repository. Secrets are configured separately from the database and used
only in server-only code.

Why: a single self-hosted instance for one owner's servers and up to a few thousand members doesn't
need more, and in-memory state (sign-in handshakes, rate limits, sync circuit breakers, the log
buffer, the scheduler lock) can assume one process (see D17).

### D5. Embedded Turso through Drizzle

The database is embedded Turso (`@tursodatabase/database`) through Drizzle
(`drizzle-orm/tursodatabase/database`), with the database file on a persistent data volume. Drizzle
Kit generates SQL migrations, which are reviewed and committed. Migrations run before the app
accepts requests or starts jobs, with one migration owner per database. The legacy app's optional
client-server store isn't carried over.

Drizzle must be the plain `1.0.0-rc.5` or a later `rc`-tagged or stable release (D26; validated
in D15) that keeps its Turso transaction fix (Drizzle
[`25abe07`](https://github.com/drizzle-team/drizzle-orm/commit/25abe0785e09cb562d999c9b6b8d92d85e3e7053),
using the API from [Turso #7898](https://github.com/tursodatabase/turso/pull/7898)). Never
`1.0.0-rc.4`: it can roll back unrelated writes that share the connection, and upgrading Turso alone
doesn't fix it.

Why: one file on one volume matches the one-process deployment and keeps backup simple; the
rollback-isolation check passed with the fixed adapter and no application-level write queue.

### D6. Transactions and data access

Database access sits behind named operations (reserve an invitation use, claim a due job).
Application services own the business rules and the transaction boundaries. Every statement in a
transaction goes through the callback's transaction object; transactions stay short, and network
calls (account creation on a media server, sync) happen outside them. No generic layer that promises
interchangeable SQL dialects.

Why: Turso transactions use async callbacks, and a statement outside the transaction handle escapes
it. zondarr targets one engine, so a dialect abstraction would be cost without benefit.

### D7. In-process background jobs

Jobs (invitation expiry, media server sync, session and sign-in cleanup) belong to application
startup and shutdown, never to page requests. Job state is persisted so work recovers after a
restart, runs never overlap, and retries are safe.

Why: SvelteKit and Drizzle provide none of this lifecycle, and sync must stay safe to run unattended
across restarts.

### D8. SSRF-safe outbound HTTP

Every outbound call goes through server-side `fetch` with explicit address validation and a redirect
policy.

Why: Plex and Jellyfin server addresses are admin-supplied, so the server must not become a proxy to
arbitrary hosts. Which address ranges are allowed is product behaviour (`servers` in
[SPEC.md](SPEC.md)'s Module notes).

### D9. Generated HTTP API clients

Typed HTTP API clients come from `@hey-api/openapi-ts`, generated from the app's own OpenAPI
document during the build. Generated files are never edited by hand. Page loads and form actions use
SvelteKit's generated types instead; services call database operations directly.

Why: one typed contract for the JSON endpoints, without hand-written client code drifting from it.

### D10. Panda CSS and Ark UI only

Styling is Panda CSS 2 through its Vite plugin, with build-time transforms on. Accessible primitives
come from Ark UI for Svelte, unstyled and styled with Panda tokens. Design tokens are defined once,
in Panda's configuration, which loads only `@pandacss/preset-base` (utilities and conditions, no
preset palette) and sets `strictTokens`, so a raw value in a component fails type checking. No
second styling tool or primitive library.

Why: one token source and one primitive library keep the design system (DESIGN.md) enforceable.

### D11. Structured logs to standard output

Logs are structured, one JSON entry per line, written to standard output. The app writes them
with its own small logger in `logging/`, with no library, and redacts each entry before it is
written; the entry's shape and the redaction rules are in SPEC-setup.md, "Logging". SvelteKit's
`handleError` hook writes unexpected errors through the same logger. This closes D14's logging
half.

Why: the container runtime collects stdout; structured lines can be filtered without parsing prose.
The redaction rules replace any key that looks like a credential at any depth, which path-based
redaction in logging libraries doesn't do, and the entry's shape is fixed by the spec, so a library
would add a dependency while doing neither.

### D12. Plex through `@ctrl/plex` behind a provider

zondarr uses [`@ctrl/plex`](https://github.com/scttcper/plex) wherever it supports the needed
behaviour, and Bun's `fetch` only for missing endpoints or app-specific variations, after checking the
library's implementation. Both sit behind one server-only Plex provider: services call methods such
as `listLibraries()` or `updateLibraryAccess()`, never build Plex requests. The provider applies
consistent timeouts, error handling and runtime response validation. Each custom method documents the
missing library behaviour beside it and is revisited when the library gains it. The
[official Plex API specification](https://developer.plex.tv/) is the reference for Media Server
operations, and `@hey-api/openapi-ts` may generate types or calls from a pinned copy; there's only
ever one implementation of an operation.

zondarr's Plex scope is sharing, invitation acceptance, managed users, permissions and access
removal. It preserves sharing without friendship, matching invitations to the intended server, and
the mapping from local to cloud library ids. The working v2 invitation flow is kept; direct updates
to an accepted server share for library and permission changes are evaluated, with
[Wizarr's custom Plex methods](https://github.com/Wizarrrr/wizarr/blob/main/app/services/media/plex_custom.py)
as a reference, preserving unrelated settings and verifying the resulting access. A Plex friendship
and a server share are different relationships.

Why: a maintained library covers most operations, and one provider boundary keeps the access rules
(share, friendship, home user) explicit and testable.

### D15. The Turso and Drizzle pair

`@tursodatabase/database` 0.8.3 with `drizzle-orm` and `drizzle-kit` 1.0.0-rc.5 passed D5's
validation in `setup`, on Linux arm64 and x64 with no `node`, `npm` or `npx` on `PATH`.
`package.json` holds the current versions, and the tests below rerun on every update:
- **Migrations:** Drizzle Kit generates them into `drizzle/`. The built server applies them from
  its own bundle (Vite imports each `migration.sql` as text) through Drizzle's record migrator for
  Turso, `drizzle-orm/tursodatabase/wasm-migrator`, and a second start applies nothing. It records
  each migration's folder name and time as Drizzle Kit's file migrator does, but leaves the `hash`
  empty; Drizzle reads the hash only to upgrade a migrations table from before 1.0, which no
  zondarr database has. `db/migrate.test.ts` compares the two on every run.
- **Type checking** passes with the schema, client and migrator.
- **The production build** opens the database through Turso's native binding. The binding can't
  be bundled, because Turso's loader finds it with a runtime `require`, so the platform's package
  (`@tursodatabase/database-linux-x64-gnu` or `-linux-arm64-gnu`) ships beside `build/`. Without
  any `node_modules`, Bun would quietly download the package when the server starts, so start
  the built server with `bun --no-install ./build` there: without the package it then stops with
  "Cannot find native binding".
- **Rollback isolation:** a transaction that rolls back leaves a concurrent write on the same
  connection in place (`db/client.test.ts`, which fails on `1.0.0-rc.4`).

Why: the plain release candidate carries the Turso transaction fix D5 needs, and every check D5
named passed with it, as obzorarr found first. Shipping one platform package is the fallback for a
binding that can't be bundled; bundling it would mean copying a native file into wherever the
bundler places Turso's loader, which breaks silently when the chunks move.

### D20. Shared opening modules and owner sign-in, in the same shape in every app

Every edbfi rewrite app builds five modules before any feature module, in this order: `secrets`,
`i18n`, `setup`, `sign-in`, then `two-factor`. Each app also gets `oidc-sign-in` later. These
modules have the same shape in all five apps, so signing in works the same way everywhere; each app
keeps its own copy ([Shared groundwork](../AGENTS.md#shared-groundwork)).

- **One owner.** Each instance has exactly one owner account, with no other roles: no co-admins,
  viewers or operators, and none planned for later.
- **`secrets`.** Secret values are encrypted in the app before they reach the database, with
  AES-256-GCM through WebCrypto, so this works on any database engine:
  - The key is 32 random bytes from an environment variable or a secret file. It is never derived
    from a password, and a missing or malformed key stops the app at startup.
  - Every encryption uses a fresh random 12-byte nonce.
  - Associated data ties each value to its record and field, so a value copied to another row or
    field fails to decrypt.
  - Every stored value carries its key ID, so a value written under another key fails with its
    own error (D25).
- **`i18n`.** The translation groundwork (D21), in place before the first screen.
- **`setup`.** If nobody has claimed the instance yet, the app prints a one-time bootstrap token to
  the console at startup, outside the structured logs (D11). Whoever types that token claims the
  instance and creates the owner account. After that, the claim no longer exists: its page answers
  "not found". `sign-in` adds signing the new owner in at the claim, as `two-factor` adds its offer,
  so the rest of first run, the steps later modules add, happens signed in.
- **`sign-in`.** The owner signs in with the username and password created in `setup`. Sessions
  are server-side, and only a hash of each session token is stored.
- **`two-factor`.** Optional, but strongly recommended: first-run setup offers it right after the
  owner account is created, before any connection step, and the admin shell keeps reminding the
  owner until it is on. It uses authenticator-app codes (TOTP), with
  the secret encrypted by `secrets`, single-use backup codes stored only as hashes, each code
  accepted once and a limit on failed attempts. When it is on, every way of signing in passes
  through it, with one optional exception for OIDC (below).
- **Recovery.** An owner who loses their password, or their authenticator and backup codes, turns on
  a recovery setting in the environment and restarts the app. It then prints a one-time recovery
  token to the console, outside the structured logs, as `setup` does. Typing the token lets the
  owner set a new password; it also turns two-factor off, so they can set it up again, and signs out
  every session. The token expires after 15 minutes (a restart prints a new one), failed attempts
  are limited per address, and once it is used the app prints no new one while the setting stays on,
  and warns at startup that the setting should be cleared. `sign-in` builds it, and `two-factor`
  adds turning itself off.
- **Plex for the owner is an option.** In the apps that use Plex (all of them except comradarr and
  zimuarr), the owner can link their account to their own Plex account in the admin settings once
  setup is done. After that, "Sign in with Plex" also signs them in as the owner. The password
  keeps working, and Plex sign-in for the owner stays off until they link. Where an app has users
  besides the owner, those users sign in with Plex; in zondarr, also with Jellyfin (below).
- **`oidc-sign-in`.** The owner can also link their account to one OpenID Connect provider, such as
  Authentik, Authelia, Pocket ID or Tinyauth, which then signs them in as the owner. It uses
  discovery and the authorization code flow with PKCE, and keys the link on the provider's issuer
  and subject. As with Plex, linking never creates an owner, and the password keeps working.
  Signing in through a reverse proxy's headers isn't supported.
  - **The provider's own second factor can replace the app's, if the owner chooses.** When the ID
    token's `amr` claim (RFC 8176) reports that the owner used a second factor at the provider,
    such as Authentik's or Authelia's TOTP or a passkey, the app offers to skip its own two-factor
    for OIDC sign-ins. It stays on until the owner accepts. Every OIDC sign-in checks the claim
    again, and one that reports no second factor goes through the app's two-factor. Password and
    Plex sign-ins always do. A provider that doesn't send `amr` never gets the offer.

Each app's connection modules add their own first-run steps after `setup`, such as adding the first
media server here. Members sign in to zondarr with their Plex account or their Jellyfin one, to see
their account's live status (owner decision, 2026-11-19; [PRODUCT.md](../PRODUCT.md), Product
Purpose). How a Jellyfin member signs in is for the spec of the module that adds member sign-in;
zondarr still never stores a member's password (PRODUCT.md). On the join page, Plex sign-in only
proves which Plex account gets the share.
The owner can't sign in with a Jellyfin account (owner decision: Jellyfin is a local server, while
Plex sign-in runs on Plex's own site).

Why: the owner wants the five apps to look and work alike, and everything else depends on these
modules: every app stores upstream secrets, shows text that must be translatable, needs a safe first
claim and has to know who its owner is. Encrypting in the app (D4: secrets are configured apart from
the database) keeps stolen database files unreadable without the key. Two-factor and OIDC sign-in
were the owner's call for every app, and so was letting a provider's own second factor stand in for
the app's, optionally; one standard OIDC flow covers the self-hosted identity providers without a
client for each, and `amr` is the standard way to see the provider's factor. Recovery was the
owner's call for every app too, after comradarr's legacy recovery mode showed that the opening had
no way back in. A random key with key IDs replaces the legacy app's keys derived from one
application secret, whose rotation broke every stored key.

### D21. Every interface is translatable, in English and Danish

Every edbfi app is built for translation from its first screen. No user-facing text is written into
components or services: it comes from message files, one per language. English is the source
language and the default, and Danish is the second language. Each request uses the viewer's own
choice, then the browser's preferred languages, then English. Dates, times and numbers are formatted
for the viewer's language through `Intl`, never in a fixed format. The message files use a format
Weblate reads, plurals included, so a Weblate project can be connected later without changing code.
Connecting Weblate is later work and belongs to no module yet. Text the owner writes, such as
zondarr's wizard steps, is content, translated per step as in the legacy app (`wizards` in
[SPEC.md](SPEC.md)'s Module notes), not through the message files.

Why: the owner wants full translation support in every app, with Weblate as the translation tool,
and English and Danish now. Adding translation afterwards touches every screen; building it in from
the first one costs little. This fixes the legacy app's English-only interface and fixed US dates.

### D22. Paraglide JS with i18next JSON v4 messages

Translation (D21) uses Paraglide JS 3 (`@inlang/paraglide-js`) through its Vite plugin, SvelteKit's
official i18n integration. Messages live in `messages/en.json` and `messages/da.json` in i18next
JSON v4, through `@inlang/plugin-i18next` 6.2.0 or later (which fixed its plural handling), with
plurals under CLDR suffixes. Weblate reads that format as "i18next JSON v4" (`i18nextv4`),
monolingual, with `messages/en.json` as the base file.

- Components and services call the typed message functions Paraglide compiles, so a missing
  message is a type error. The compiled output is generated and gitignored.
- On the server, `paraglideMiddleware` in `hooks.server.ts` picks each request's language (the
  viewer's cookie, then the browser's preferred languages, then English) and keeps it in
  AsyncLocalStorage, so concurrent requests can't mix languages. Under SvelteKit 3 it passes the
  translated request on a copy of the event, because `event.request` is read-only.
- Dates, times and numbers stay with `Intl` (D21).

Why: it is the integration SvelteKit itself points to. Compiled, tree-shaken message functions add
almost nothing to the bundle and are checked by strict TypeScript. A language per request through
AsyncLocalStorage is safe for server rendering. i18next JSON v4 is a native Weblate format with
correct plurals for English and Danish. gettext PO (through wuchale or Lingui) would also carry
notes for translators, which i18next JSON v4 can't, but those integrations are younger and keep the
language in stores, which need care when the server renders concurrent requests; svelte-i18n
resolves messages at runtime, without typed messages. The owner left the choice to the agents.

### D23. Member expiry: a default policy, with an override per invitation

When a member's access period ends, zondarr applies the expiry policy: disable or delete. The owner
sets the default in the settings, disable unless they choose otherwise, and each invitation can
override it. The invitation shows which policy applies to the people who join with it
(PRODUCT.md). The policy in force when a member's access ends decides what happens to them.

- **Disable** is reversible. On Jellyfin it sets the account's disabled flag. Plex has no disabled
  state, so a disabled Plex member keeps their share of the server, and so stays a member, but with
  no libraries. Enabling them gives back the libraries they had, which zondarr keeps for that.
- **Delete** removes the account on the server and the local record, as deleting a member by hand
  does.
- Disabling and enabling a Plex member by hand mean the same thing, so the members list offers them
  for Plex too, where the legacy app refused.

Whether Plex keeps a share that has no libraries is verified in the Plex library audit (D18). If it
doesn't, the `member-expiry` spec takes that back to the owner.

Why: the owner chose both a default and a per-invitation override, and Plex's "disabled" as a
membership with no libraries. Keeping the share means enabling a member again needs no new
invitation or friend request. Deleting only by the owner's explicit choice keeps unattended work
safe (PRODUCT.md, principle 4). This fixes the legacy app's expiry, which was never enforced.

### D24. Other software: the latest stable release only

Each edbfi app works with the latest stable release of every service it talks to, and with nothing
older. Its contract tests run against that release; when a new stable release ships, the tests and
the app move to it in the app's next release, and support for the one before goes. The app adds no
code for older versions and no workarounds for upstream bugs that a later release may fix: a bug
that harms users is reported upstream and named in the app's docs. A service on any other version
(older, newer than the one tested, a prerelease, or a version the app can't read) keeps working, and
the app tells the owner plainly which version it is tested with, in setup and on the owner's own
status screens; the public health endpoint never shows a version. Responses are still validated, so
a real difference in the API shows up as an error, not as wrong data.

In zondarr the services are Plex Media Server and Jellyfin, each held to its latest stable release
(the latest public release for Plex), and the Jellyfin client (D19) is written for the latest stable
Jellyfin. Plex's account service has no version to check. The warning shows where a server is added
and on its detail (`servers`), and in the server health on `/admin` (`overview`).

Why: the owner doesn't want a backlog of backwards compatibility in any app (owner decision). Code
for old versions and for upstream bugs is seldom removed once it's in, and each workaround outlives
the upstream fix as code to maintain. Warning instead of refusing keeps users who update a week
late working.

### D25. The master key: its format, its checks, and when it's required

`secrets` (D20) takes one master key, exactly 32 bytes in canonical standard base64, from
`ZONDARR_SECRET_KEY` or `ZONDARR_SECRET_KEY_FILE`; setting both is an error, and an empty variable
counts as unset. Startup refuses a key whose bytes have at most 4.0 bits of Shannon entropy per
byte, step by one constant amount, or are all printable ASCII; there is no denylist. The key is
imported only as HKDF input, and each use derives its own key under its own label: the AES-256-GCM
key and a 16-byte key ID. A stored value is one text value, `v1.<key id>.<nonce>.<ciphertext and
tag>`, with `NULL` for none, and decrypts only under the table, field, row and app it was written
for. The `Secret` wrapper keeps plaintext out of logs, errors and JSON, and `reveal()` is the only
way to read it. There is no rotation: the key ID D20 asks for makes a value written under another
key fail with its own clear error, and a new key means entering the stored secrets again. `secrets`
checks the key in SvelteKit's `init` hook from its first version, so every way of running the app,
dev and CI included, needs one. The key is restored with the database file (D16). The legacy app's
application secret (at least 32 characters, with purpose-separated keys derived from it) goes with
it, and so does the legacy app's idea of rotating it with re-encryption: a key change is handled by
entering the secrets again, not by rotation. A missing, malformed or weak key's error puts the key
the app ran with before a new one, because a lost variable or a typo in a key in use fails the same
checks, and the key loads before any database could say whether anything is stored (owner decision,
2026-10-31). The details are in [SPEC-secrets.md](SPEC-secrets.md). The design is the same in all
five edbfi apps; only the variable prefix, the app name and the stored secrets differ.

Why: the shared opening keeps `secrets` the same in every app (D20), and comradarr settled its
design first, with safety first (owner decision, after a council of three models and a review). Each
check catches a real mistake (a padded or doubled short secret, a counter, a passphrase), and
together they refuse a random key about once in 62 billion. A denylist adds upkeep without safety
once no key is ever written in the repo. One encoding and an error when both variables are set leave
nothing ambiguous at startup. An empty variable can't hold a key or a path, and Compose writes one
for every `${VAR}` that isn't defined, so counting it as set would only break the usual secret-file
setup (owner decision). HKDF keeps the master key out of every primitive but one, so later
uses can derive their own keys safely. One self-describing column can't come apart. The wrapper
joins every app, not only comradarr (owner decision). Rotation is left out because the apps are
rewritten from scratch with no stored data to carry over, and a key change is rare enough to handle
by entering a few secrets again (owner decision). Checking the key from the first version makes it
part of installing zondarr from the start, rather than a surprise when a later module first stores a
secret.

### D26. Dependencies: the newest stable release

Every dependency stays on its newest stable release, majors included: the packages, Bun, the GitHub
Actions and the prek hooks. No prereleases. A new dependency joins at its newest stable release.
[edbfi-ci](https://github.com/edbfi/edbfi-ci) does the updating, for every edbfi repo:
- Dependabot's updates, majors included, merge on their own once CI passes;
- its daily maintenance bumps Bun and applies audit fixes, which Dependabot can't;
- nothing is held back: no Dependabot `ignore:` entries and no pinned-back versions.

Changes to how dependencies are updated go to edbfi-ci, not to this repo.

The one exception to the newest release is a major that another part of the stack doesn't support
yet: it waits, on the newest release of the major before, until that part does (TypeScript 7 until
the Svelte tooling supports it, D2).

The one exception to "no prereleases" is Drizzle ORM and Drizzle Kit with embedded Turso: they
follow the `rc` dist-tag until 1.0.0 is stable, because the stable 0.x line has no
`tursodatabase/database` driver (D5). Never a build whose version carries a commit hash, which sorts
above the plain release candidate. Turso itself stays on its newest stable release.

Why: the owner wants every app on the newest stable release of everything (owner decision). Small,
frequent updates are cheaper than a backlog of skipped majors, and D24 holds the services the apps
talk to to the same rule.

### D27. A failed submit answers with an error summary, not field focus

A failed submit follows the GOV.UK error-summary pattern (WCAG techniques G139 and G83), on the claim
(`/setup`), the one form before sign-in, and every later form. It is obzorarr's D29, the reference
(AGENTS.md's Shared groundwork):
- **The title** starts with "Error: ", through one message for the whole template
  (`error_page_title`, "Error: {{title}}", Danish "Fejl: {{title}}"), so the word order can be
  translated.
- **The summary,** `components/forms/ErrorSummary.svelte`, is the first thing in the form: the
  heading "There is a problem", then the problems in field order. A field's problem links to its
  field (`#token`); a page-level one (wrong credentials, busy, too many attempts, a server failure)
  is text, without a link, and marks no field invalid. Nothing failed, nothing rendered. Its links
  are `danger`, not `secondary`, as the pattern's are.
- **Field messages** stay beside their fields, with `aria-invalid` and `aria-describedby`, and
  clear as their field is edited. The summary and the title keep the last answer until the next,
  so nothing moves while someone types or while the form is sent. Page-level messages are only in
  the summary, with no `role="alert"`.
- **With JavaScript,** the enhance callback applies the answer (`reset: false` and each page's rules
  for clearing credentials), waits a tick, then focuses the summary (`tabindex="-1"`), after every
  failure, an identical repeat too. Nothing takes focus on mount or hydration, so a late script
  never moves it.
- **Without JavaScript,** nothing is focused: no `autofocus` anywhere and no lint exception for it.
- **Not used:** `action="#…"` fragment tricks, native validation (forms keep `novalidate`) and form
  libraries.

The same in every edbfi app, with obzorarr's component, tests and wording the reference.

Why: focusing the first invalid field skipped the page's heading and the reason it failed, and a
page-level failure has no field to focus. Without JavaScript, `autofocus` was the only way to move
focus, and it does the same skipping on every load. An alert already in the page when it loads isn't
read out, so `role="alert"` did nothing for the no-JavaScript reload. One summary, focused only by
the enhanced form and found by the "Error: " title and the Tab key otherwise, says every problem
once, in order, in both cases. The owner approved it on 2026-11-17, after a council review.

### D28. One kind of server per invitation

An invitation covers one or several servers of one kind, Plex or Jellyfin, with chosen libraries;
someone who should get both receives two links (owner decision, 2026-11-19). Nothing should prevent
invitations that mix the two being added later.

Why: the owner judged mixed invitations brittle. The legacy app's were broken: the join page showed
the Jellyfin form and the server then required Plex sign-in. Undoing a Plex share after a Jellyfin
failure is only best effort.

## Open

### D13. Producing the OpenAPI document

How the OpenAPI document is generated from SvelteKit endpoints isn't chosen. The generator must be
validated with the pinned TypeScript 6 and Bun versions. Closes when the first JSON endpoint needs a
generated client.

### D14. Job lifecycle

The concrete job lifecycle implementation (D7) isn't chosen. Close before the first background job
lands. (Its logging half closed in D11.)

### D16. Runtime validation gaps

Not yet validated for this stack: production containers, realistic load, and job recovery after a
restart. Hydration is validated: the e2e smoke test waits for the hydrated app in Chromium against
the built server, with no console errors. So is browser interaction with a real component:
`i18n.test.ts` presses the language switcher and follows the reload it causes.
A crash test doesn't prove recovery from power loss or storage faults. The backup and restore
procedure is in [setup.md](setup.md#database), tested by hand on a small database; a restore after
an upgrade is still to be tested. The master key is restored with the database file (D25). Each
closes with the work that first depends on it.

### D17. One process

The deployment assumes one application process per database. Horizontal scaling and job
coordination across processes would need a new design. Stays open as an accepted limit.

### D18. Plex library audit

The Plex operations zondarr needs (D12) still have to be audited against a pinned `@ctrl/plex`
version, checked for Bun and TypeScript 6 compatibility, and tested for request payloads and
response parsing. Sign-in, sharing and permission changes must be verified against Plex before they
replace a working flow. Closes with the Plex provider.

### D19. Jellyfin client

The stack the edbfi apps share ([Shared groundwork](../AGENTS.md#shared-groundwork)) covers Plex
only. How the Jellyfin provider talks to Jellyfin (a maintained library or focused `fetch` methods,
as D12 does for Plex) isn't chosen; either way it sits behind the same server-only provider contract
as Plex (`plex-provider` in [SPEC.md](SPEC.md)'s Module notes) and uses the SSRF-safe fetch (D8).
Closes with the Jellyfin provider.
