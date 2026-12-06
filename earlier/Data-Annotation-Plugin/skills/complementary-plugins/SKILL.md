---
name: complementary-plugins
description: List and install plugins that complement data-annotation: custom-model-planning, synthetic-data. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `data-annotation` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `custom-model-planning` | `danielrosehill` | Plan small custom models and fine-tunes, then save training recipes privately and run them on Modal, RunPod or local Unsloth | https://github.com/danielrosehill/Claude-Custom-Model-Planning-Plugin |
| `synthetic-data` | `danielrosehill` | General-purpose synthetic data generation: varied LLM-written text (training pairs, eval inputs, personas, records, read-aloud sentences) on any… | https://github.com/danielrosehill/Synthetic-Data-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install custom-model-planning@danielrosehill
   claude plugins install synthetic-data@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- synthetic-data generates training pairs, data-annotation labels them, custom-model-planning fine-tunes on them.
