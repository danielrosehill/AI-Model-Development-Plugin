---
name: complementary-plugins
description: List and install plugins that complement ai-model-development: synthetic-data. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `ai-model-development` or hand work to and from it. Data annotation
used to be a separate plugin (`data-annotation`); since 2026-12-06 its skills ship inside this one, so
it is no longer listed here.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `synthetic-data` | `danielrosehill` | General-purpose synthetic data generation: varied LLM-written text (training pairs, eval inputs, personas, records, read-aloud sentences) on any… | https://github.com/danielrosehill/Synthetic-Data-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install synthetic-data@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- synthetic-data generates training pairs; this plugin's annotation skills label them, and its planning and
  training skills fine-tune on them.
- `data-utils` (cleaning and packaging datasets) and `ai-eval` (eval suites) are listed in
  `references/delegation.md`.
