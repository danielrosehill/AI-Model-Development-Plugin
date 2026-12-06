# AI-Model-Development-Plugin

Public Claude Code plugin `ai-model-development` (renamed from `custom-model-planning` on 2026-12-06; the GitHub
repo was renamed from Claude-Custom-Model-Planning-Plugin to AI-Model-Development-Plugin): model planning, data annotation, training recipes and runs. The former
`data-annotation` plugin (Data-Annotation-Plugin) was folded in on 2026-12-06; its originals are in
`earlier/Data-Annotation-Plugin/`.

- **Public and generic.** No personal names, hostnames, private domains, tokens or project names in anything committed.
  Say "the user". Particulars go in the user overlays: planning/training uses `scripts/paths.sh` (folder
  `custom-model-planning`), annotation uses `scripts/overlay.py` (folder `data-annotation`). Keep both folder names:
  renaming them would orphan existing user data. Secrets: overlays hold only environment variable NAMES.
- Skill names: no "claude" or "anthropic"; one-line descriptions with trigger phrases; under 500 lines per SKILL.md.
- Label Studio backend: `scripts/labelstudio.py` + `references/label-studio/`. Built-in templates in `templates/label-studio/`
  must be tested and contain no real data. Writes are dry runs until `--confirm`.
- Python via `uv` only.
- Before committing: grep the tree for the user's private terms (instance hostnames, private domains, LAN addresses,
  project and organisation names): nothing may match; the author's handle appears only in repository URLs.
- Bump `.claude-plugin/plugin.json` version with each change; add a History line to the README. Do not edit marketplace
  manifests here.
