# Connect Skill

Guidelines for AI agents contributing to this repository.

## Overview

This plugin provides a Copilot CLI skill for building evidence-based Annual Connect documents. It does not include MCP servers or runtime code — it's a set of instructions that guide Copilot CLI through the document creation workflow.

## Structure

```
connect-skill/
├── plugin.json                          # Plugin manifest
├── README.md                            # User-facing documentation
├── AGENTS.md                            # This file
└── skills/
    └── connect-builder/
        ├── SKILL.md                     # Main skill instructions
        └── references/
            ├── VISUAL_REFERENCE.md      # CSS, colors, component patterns
            └── FORM_FIELDS.md           # Connect form field limits & tips
```

## Skill Design Principles

- The skill is instruction-only — no runtime code, no MCP servers
- It guides Copilot CLI to generate Python build scripts that produce PDFs
- Every impact claim must be traceable to a real artifact
- The workflow is incremental — users add evidence over multiple sessions
