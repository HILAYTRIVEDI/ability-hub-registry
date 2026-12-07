# AbilityHub Registry

The reviewed catalog that AbilityHub's **Registry** tab reads (`index.json`).

- Only entries a person has reviewed are listed. Every entry carries a `review` record (reviewer and date) and the SHA-256 of its package; AbilityHub drops anything without both.
- AbilityHub downloads packages only from allowlisted HTTPS hosts (WordPress.org, GitHub), verifies the checksum before installing, and never installs or activates anything without an admin's confirmation.
- Nothing is promoted here automatically.

## Entries

| Slug | Type | What it is |
| --- | --- | --- |
| `editorial-assistant` | Skill Pack | Summaries, meta descriptions, tone and internal links |
| `store-support` | Skill Pack | Product copy, upsells, review replies, moderation advice |
| `developer-toolkit` | Skill Pack | PHP errors, hook docs, block patterns, media |
| `ai` | Plugin | WordPress.org's AI plugin 1.5.0 |

## Adding an entry

1. Add the pack under `packs/` (format: `abilityhub-pack.json`, schema in the plugin's `schemas/`), or point to a plugin zip on WordPress.org or GitHub.
2. Compute `shasum -a 256 <file>` and add the entry to `index.json` with a `review` record.
3. Open a pull request. A reviewer checks the pack or plugin before merging.

AbilityHub caches the index for 12 hours; use **Refresh catalog** in the Registry tab to fetch it at once.
