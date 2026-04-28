# Connect Skill

A GitHub Copilot CLI skill for building evidence-based Annual Connect documents.

## What It Does

This skill guides you through building a polished Connect impact document using an evidence-first workflow. Every impact claim is grounded in real artifacts — feedback screenshots, MSX pipeline data, or exported account data.

### What Gets Generated

- **Impact PDF** — Executive document with embedded evidence screenshots, quote boxes, and quantified impact table
- **Connect Form Text** — Copy-paste-ready text for all 4 web form fields, optimized to character limits
- **Growth & Priorities PDF** — Forward-looking strategy document

## Install

```
/plugin install willabrans1/connect-skill
```

## Usage

After installing, just tell Copilot CLI what you want:

- *"Help me start my Connect document"* — kicks off the workflow
- *"Add this feedback screenshot to my Connect"* — attach a screenshot and it gets embedded
- *"Pull my pipeline data from MSX and update my impact numbers"* — uses MSX MCP for real data
- *"Generate my Connect form text optimized for character limits"* — produces copy-paste-ready text

## Recommended MCP Servers

For the best experience, also install:

```
/plugin install mcaps-microsoft/MSX-MCP       # CRM pipeline data
/plugin install mcaps-microsoft/Work-IQ-MCP   # Internal knowledge
```

## How It Works

1. **Start with one piece of evidence** — a screenshot, an email, a deal close
2. **Build incrementally** — add evidence over time across sessions
3. **Ground every claim** — every impact statement maps to a real artifact
4. **Refine with natural language** — restructure, tighten, optimize through conversation
5. **Generate multiple formats** — PDF, plain text, markdown from the same source

## Prerequisites

- GitHub Copilot CLI
- Python 3.10+ with WeasyPrint (`pip install weasyprint`)
- MSX MCP (optional but recommended for pipeline data)
