# Changelog

Versions are dates. Each release is built and checked against the GoHighLevel API as published on that date.

## 2026.12.8

GHL's public spec repo still has not changed since 2026-06-19, so this release was also checked against the official [API changelog](https://marketplace.gohighlevel.com/docs/Changelog/index.html) for everything GHL changed since, then run live against two sub-accounts. The fixes come from two months of real use: every `ghl` call in the maintainer's agent sessions since 2026-10-07 was read back and the failures sorted into bugs and user errors.

Fixed
- A mistyped or unsupported option (`--emial`, `--qeury`) used to be dropped without a word, so a write could go out missing a field. The command now stops before sending anything and names the option. Pass extra API fields on purpose with `--set key=value` or `-q key=value`.
- `--json` failed with "needs a value". Output is always JSON, so `--json` is now accepted and does nothing.
- `--data path/to/file.json` was read as inline JSON and failed. A plain path to a file that exists now works the same as `@file.json`.
- `ghl api POST .../search` was blocked by the `--yes` gate, and the message never mentioned `--read`. POSTs to paths ending in `/search` or `/list` now count as reads, and the gate message for `ghl api` points to `--read`.
- Requests now send `User-Agent: ghl-cli/<version>`. GHL sits behind Cloudflare, which has started blocking some default client user agents.

Added
- `ghl profiles` and `ghl profile list`, the command people guessed most often, as aliases for `ghl auth list`.
- `contacts count`: how many contacts match a search (GHL added `POST /contacts/search/count` on 2026-11-05).
- `contacts lookup --email | --phone`: exact match by email or phone (v3, added 2026-08-12).
- `contacts search --search-after`: paging past 10,000 results. GHL now accepts only strings here, which the flag sends.
- `conversations message <id>`, `conversations email <emailMessageId>` and `conversations email-cancel <emailMessageId>` (needs `--yes`), which agents had been calling through `ghl api`.
- `locations custom-field-create`, `custom-field-update` and `custom-field-delete` (needs `--yes`).

Not changed, on purpose
- `opportunities search --query` still sends `q`. GHL's changelog deprecates `q` in favour of `query` (2026-11-13), but on 2026-12-08 the live API answered `query` with 422 "property query should not exist".
- The new v3 workflows API (2026-10-19: definitions, logs, status) answers 403 "only available to selected sub-accounts and agencies", so it has no commands yet. `ghl api ... --api-version v3` reaches it where it is enabled.
- `contacts list`, `users list` and `emails templates` still use v2 endpoints that v3 dropped. They work on `2021-07-28`, which GHL lists as supported "until TBD".

## 2026.11.11

Checked against the same GHL spec commit as 2026.10.7 (HighLevel has not changed the v2 files since 2026-06-19), now including the v3 spec files that commit added, and run live against a sub-account.

Fixed
- `payments orders` and `payments order` failed with 422 "altType should not be empty". GHL now requires `altType=location` on both, although the spec still leaves it out.
- A dropped connection (`fetch failed`) ended the command with no detail. Reads now retry it with backoff like a 5xx; writes do not retry, and the error names the cause and says the write may or may not have landed.

Added
- v3 support. `--api-version <v>` now works on every command, not only `ghl api`. New v3-only commands: `emails template`, `template-update`, `template-delete`, `campaigns`, `campaign`, `campaign-stats`.
- `media` group: `list`, `upload` (a local file, or `--url` to import one), `folder-create`, `delete`. Uploads are multipart and still honour `--dry-run`.
- Custom values: `locations custom-values`, `custom-value-create`, `custom-value-update` (needs `--yes`, since live templates change with it), `custom-value-delete`.
- `objects` group for custom objects: `list`, `get`, `search`, `record`, `record-create`, `record-update`, `record-delete`, with `--prop key=value` for record fields.
- `voice` group for Voice AI: `agents`, `agent`, `calls`, `call`.
- `ai` group: Conversation AI `agents`, `knowledge-bases`, `faqs`.

Changed
- `npm run spec-check` now loads every spec file GHL publishes (41 v2, 42 v3) instead of 14, checks v3 commands against the v3 spec, prefers literal paths over `{param}` paths when matching, and lists the v2 endpoints in use that v3 no longer has (`GET /contacts/`, `GET /users/`, `/emails/builder`).
- `contacts list` is labelled as deprecated by GHL; `contacts search` is the replacement.

## 2026.10.7

First public release.

- Checked against the GHL API snapshot of 2026-10-07 ([highlevel-api-docs@0af86a4](https://github.com/GoHighLevel/highlevel-api-docs/tree/0af86a4cbd48c66a4071c7e509d1079f9f10ed17), last changed 2026-06-19).
- 61 commands across locations, contacts, opportunities, conversations, calendars, payments, email templates, blogs, social posting, users, workflows and forms, plus `ghl api` for any other endpoint.
- Covers all 36 tools of the official hosted HighLevel MCP server.
- Named profiles for any number of sub-account and agency tokens, with multi-account read queries (`--profiles`, `--all-profiles`).
- Tokens kept in the macOS Keychain, libsecret on Linux, or an owner-only file.
- Claude Code plugin (`/plugin marketplace add WianB/ghl-cli`, then `/plugin install ghl@ghl-cli`) with a `ghl` skill, a generated command reference and recipes.
- `--yes` gate on anything that messages contacts, publishes, enrols workflows, books appointments or deletes; `--dry-run` on every write.
