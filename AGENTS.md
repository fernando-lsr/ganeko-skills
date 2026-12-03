# Ganeko Skills for Codex

## Installation

Use the marketplace commands in [README.md](README.md). Each plugin contains one independently installable skill.

## Working on the skills

- Edit the skill in `plugins/<name>/skills/<name>/`; keep instructions short and link to detailed references.
- Keep each plugin manifest in `.codex-plugin/plugin.json` inside its plugin directory. Update its version when releasing changes.
- Register new plugins in `.agents/plugins/marketplace.json` and in both README catalogs. Update the catalog in `docs/assets/build.py` and regenerate its images with `docs/render.sh`.
- Smoke-test changes by installing the plugin from the local marketplace in a temporary Codex home, then exercise its workflow.
