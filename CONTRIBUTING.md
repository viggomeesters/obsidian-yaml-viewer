# Contributing

Thanks for considering a contribution.

## Development setup

```bash
npm install
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, Obsidian lint, bundle and privacy scans, and the type check. Run it once per clone to make it the pre-push hook:

```bash
git config core.hooksPath .githooks
```

Before a release, `./scripts/check.sh --release` also checks the GitHub release for the current version.

For manual testing, copy or symlink this repository into an Obsidian vault:

```text
.obsidian/plugins/yaml-viewer/
```

Reload Obsidian and enable **YAML Viewer** in **Settings -> Community plugins**.

## Design constraints

- Keep the plugin read-only.
- Do not write YAML back to disk.
- Avoid editor-level dependencies unless they are clearly needed.
- Prefer Obsidian-native DOM APIs and small, focused changes.
- Preserve comments and surface parser errors clearly.

## Pull requests

Please include:

- what changed
- why it changed
- screenshots for visible UI changes
- the result of `./scripts/check.sh`
