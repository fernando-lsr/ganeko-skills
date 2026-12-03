# Contributing

Open an issue to discuss a new skill or a change in its workflow. Keep the plugin structure and catalogs consistent with [AGENTS.md](AGENTS.md).

## Test a local plugin

From the checkout, use a temporary Codex home to test the marketplace. Replace `quiz` with the plugin you changed.

```sh
export CODEX_HOME="$(mktemp -d)"
codex plugin marketplace add "$PWD"
codex plugin add quiz@ganeko-skills
codex plugin list --marketplace ganeko-skills
```

Try the skill on a real example and include the result in the pull request. For README image changes, run `docs/render.sh` and inspect both PNGs.
