# Security

## Reporting a vulnerability

The security contact is unknown.

## Supported versions

Supported versions are unknown. The repository has no release tags.

## Secrets and data handling

- The file explorer shows hidden and gitignored files, and `.env*` files are always visible.
- Over SSH or in a headless herdr terminal, yanked text is sent to the local terminal's clipboard through OSC 52. Deleted and changed text is not sent.
- Plugin commits are pinned in `lazy-lock.json`, and skill sources and hashes are pinned in `skills-lock.json`.
