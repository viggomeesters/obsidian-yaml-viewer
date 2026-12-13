# Contributing

Thanks for considering a contribution.

## Development setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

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
- The `yaml` package stays bundled. The viewer reads its document tree: comments, aliases, several documents in one file, and parse errors and warnings per document. Obsidian's `parseYaml` returns plain values without any of these, so it cannot replace the package. The shared check warns about the bundled package on every run; cite this reason in the pull request or release report.

## Pull requests

Please include:

- what changed
- why it changed
- screenshots for visible UI changes
- the result of `./scripts/check.sh`
