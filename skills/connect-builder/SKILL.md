---
name: connect-builder
description: >-
  Build an evidence-based Annual Connect impact document — PDF with embedded
  screenshots, connect form text, and growth strategy. Use when user asks to
  "build my connect", "start my connect document", "help with my annual review",
  "create impact document", "connect form", "add evidence to my connect",
  "update my impact doc", "generate connect PDF", or "prepare for my review".
---

# Connect Document Builder

Build a polished, evidence-based Annual Connect document incrementally over time. Every impact claim is grounded in real artifacts — feedback screenshots, MSX pipeline data, or exported account data. Nothing from memory alone.

## Core Principles

1. **Evidence-first**: Never write an impact claim without a supporting artifact (screenshot, MSX data, email export, Excel data)
2. **Incremental**: The document grows over time. Each session adds new evidence. Don't try to do everything at once.
3. **Verifiable**: Every quote in the body links to an appendix with the original screenshot so leadership can verify claims.

## Document Structure

The final Impact PDF follows this structure — generate all sections:

| Section | Purpose |
|---------|---------|
| **Cover Page** | Name, role, ramp period, key stat cards (accounts, revenue influenced, compete wins) |
| **Year in Review** | Narrative summary — context, headline accomplishments, ramp timeline |
| **Quantified Impact Summary** | One table: Account → Impact → Result → Category. Leadership scans this first. |
| **Account Impact** | Main body. One section per account with color-coded impact blocks and inline stakeholder quotes |
| **Mentoring & Enablement** | Cross-team contributions: methodology shared, mentoring, presentations |
| **Embracing AI & Tools** | How AI tools were used to build replicable workflows |
| **Peer & Leadership Feedback** | Consolidated quote wall with appendix references |
| **Appendix — Evidence** | One appendix per evidence source (A, B, C...) with original screenshots |

## Getting Started

When the user wants to start or continue their Connect document:

### 1. Check What Exists

Look for an existing `output/connect_fy__/` directory in the workspace. If found, read the existing `build_connect.py` to understand current state. If not, create the directory structure:

```
output/connect_fy{year}/
├── build_connect.py          # Main impact PDF build script
├── build_growth_priorities.py # Growth & priorities PDF
├── connect_form_content.md   # Editable markdown source
├── connect_form_ready.txt    # Plain text optimized for form paste
├── images/                   # Evidence screenshots
│   ├── feedback_*.png
│   └── ...
├── FY{year}_Impact_*.html    # Generated HTML (intermediate)
├── FY{year}_Impact_*.pdf     # Final PDF output
└── ...
```

### 2. Gather Evidence

Ask the user what evidence they have available. Evidence types:

| Type | How to Use |
|------|-----------|
| **Feedback screenshots** | User attaches PNG/JPG. Save to `images/` folder. Embed as base64 in PDF. |
| **MSX pipeline data** | Use MSX MCP tool: `get_my_deals`, `get_pipeline_summary`, `get_opportunity_details`. Extract real revenue numbers, opportunity stages, account details. |
| **Email/Teams screenshots** | Same as feedback — save to images, embed as base64. |
| **Excel exports** | User attaches XLSX. Parse and extract key metrics. |
| **Stakeholder quotes** | Extract from screenshots or user-provided text. Always attribute with name, title, date. |

### 3. Build the Python Script

Generate a `build_connect.py` that:

- Defines all colors, styles as CSS in an HTML template
- Uses an `img_b64()` helper to embed screenshots as base64:
  ```python
  def img_b64(filename: str) -> str:
      fpath = IMG_DIR / filename
      if not fpath.exists():
          return ""
      data = fpath.read_bytes()
      ext = fpath.suffix.lstrip(".")
      mime = f"image/{'jpeg' if ext == 'jpg' else ext}"
      return f"data:{mime};base64,{base64.b64encode(data).decode()}"
  ```
- Renders via WeasyPrint: `weasyprint.HTML(filename=str(HTML_PATH)).write_pdf(str(PDF_PATH))`
- Produces a self-contained PDF with no external dependencies

### 4. Run and Verify

After generating or updating the build script:
```bash
python build_connect.py
```
Always run the script and confirm the PDF was generated. Report the file size.

## Adding Evidence Incrementally

When the user returns with new evidence:

1. **Identify what's new** — screenshot? MSX data? email? quote?
2. **Save any images** to the `images/` folder
3. **Update `build_connect.py`** — add the new evidence to the appropriate section
4. **Rebuild the PDF** — run the script and confirm output
5. **Don't touch unrelated sections** — only modify what the new evidence affects

## Impact Block Styling

Use these visual categories for impact items:

| Category | Border Color | Tag Color | Tag Text |
|----------|-------------|-----------|----------|
| Compete Win | Gold (#F7A600) | Orange (#D83B01) | COMPETE WIN |
| Revenue Impact | Green (#107C10) | Green (#107C10) | REVENUE IMPACT |
| Customer Engagement | Blue (#0078D4) | Blue (#0078D4) | CUSTOMER ENGAGEMENT |
| Technical Depth | Purple (#8661C5) | Purple (#8661C5) | TECHNICAL DEPTH |
| Leadership/Mentoring | Gold (#F7A600) | Gold (#F7A600) | LEADERSHIP |

Each impact block has:
- A colored tag (category)
- A bold title
- A body paragraph with **bold** key phrases, `metric` badges for numbers, and `behavior` tags (Collaboration, Customer Obsession, etc.)

## Quote Boxes

Stakeholder quotes use gold left-border styling:
- Italic quote text
- Attribution line: `— Name, Title/Role, Date (See Appendix X)`
- Every quote in the body MUST have a corresponding appendix entry with the screenshot

## Connect Form Text

When generating form-ready text:

- **Field 1** (Impact & Contribution): Max 5,000 chars. Use arrow notation (→) for cause/effect. Remove all filler words.
- **Field 2** (How actions helped goals): Max 1,200 chars per goal. Map specific actions to each goal.
- **Field 3** (Growth areas): Max 1,200 chars. Be specific about what you'll do differently.
- **Field 4** (How manager can help): Max 1,200 chars. Concrete asks, not vague requests.

Always verify character counts after generating. Report counts vs limits.

## Iteration Prompts

The user will refine through natural language. Common patterns:

- **Structural**: "Move X under Y", "Combine A with B", "Split this into two sections"
- **Tone**: "Make this less about me and more about the team outcome"
- **Metrics**: "The actual number is X not Y" — update and rebuild
- **Tightening**: "Make this punchier", "Remove filler" — cut words, use arrow notation
- **Adding evidence**: "Here's a new screenshot" — embed and integrate

After each change, rebuild the PDF automatically.

## Quantified Impact Summary Table

This table goes near the top of the document. Format:

| Account | Impact | Result | Category |
|---------|--------|--------|----------|
| Account Name | What happened (1 line) | Measurable outcome | Compete / Revenue / Technical / etc. |

Keep each row to one line. Leadership uses this as a scan layer before reading the full body.

## Prerequisites Check

Before building, verify the user has:
- [ ] Python 3.10+ installed
- [ ] WeasyPrint installed (`pip install weasyprint`)
- [ ] At least one piece of evidence to start with

Optional but recommended:
- [ ] MSX MCP installed (`/plugin install mcaps-microsoft/MSX-MCP`)
- [ ] Work IQ MCP installed (`/plugin install mcaps-microsoft/Work-IQ-MCP`)
