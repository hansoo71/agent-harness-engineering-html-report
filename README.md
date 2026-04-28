# Agent Harness Engineering HTML Report

Korean executive summary and implications based on Addy Osmani's article:

- Source: https://addyosmani.com/blog/agent-harness-engineering/
- Applied design: Claude DESIGN.md (https://getdesign.md/design-md/claude/DESIGN.md)

## Run locally

```bash
cd /opt/data/repos/agent-harness-engineering-html-report
python3 -m http.server 8000 -d src
```

Open <http://localhost:8000>.

## Files

- `src/index.html` — source HTML
- `src/styles.css` — Claude-inspired styling
- `docs/` — GitHub Pages-ready copy
- `docs/source-extract.txt` — extracted article text for reference
- `DESIGN.md` — applied getdesign.md Cursor DESIGN.md
- `AGENT.md` — editing rules
- `SKILLS.md` — natural-language update examples
