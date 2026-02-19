# GitHub Copilot & Agentic DevOps — Training Slides

[![GitHub Pages](https://github.com/dbroeglin/ghcp-presentation/actions/workflows/deploy.yml/badge.svg)](https://github.com/dbroeglin/ghcp-presentation/actions/workflows/deploy.yml)

🔗 **Live slides**: https://dbroeglin.github.io/ghcp-presentation/

A comprehensive training presentation built with [Slidev](https://sli.dev), styled with GitHub's official dark palette and Mona Sans typeface.

## Modules

| # | Module | Topics |
|---|--------|--------|
| 01 | **GitHub Copilot** | IDE autocomplete, Chat, CLI, PR summaries |
| 02 | **Agentic DevOps** | AI agents, Copilot Coding Agent, Issue → PR |
| 03 | **The Full SDLC** | Planning → Coding → Review → Test → Deploy → Monitor |
| 04 | **Power Tools** | Custom instructions, Copilot Spaces, MCP Servers |
| 05 | **Security & Best Practices** | Governance, audit logs, responsible AI |

## Prerequisites

- [Node.js](https://nodejs.org/) ≥ 18
- npm ≥ 9

## Local Development

```bash
# Install dependencies
npm install

# Start the dev server with live-reload
npm run dev
```

The presentation opens automatically at `http://localhost:3030`.

## Build

```bash
# Build static HTML to ./dist/
npm run build
```

## Export to PDF

```bash
# Requires Playwright — installs on first run
npm run export
```

The PDF is written to `slides.pdf`.

## Adding or Editing Slides

All slides live in `slides.md`. Slides are separated by `---`. Each slide can optionally start with a YAML frontmatter block:

```markdown
---
layout: two-cols
---

# My Slide

Left column content here.

::right::

Right column content here.
```

### Available Layouts

| Layout | Description |
|--------|-------------|
| `default` | Standard slide |
| `cover` | Title / hero slide |
| `section` | Chapter divider with large section number |
| `two-cols` | Two-column layout |
| `center` | Centred content |

### Animations

```markdown
<v-clicks>

- First item appears
- Then this one
- Then this one

</v-clicks>
```

### Code Step-Through

````markdown
```ts {1|2-3|all}
const a = 1;   // step 1: highlight line 1
const b = 2;   // step 2: highlight lines 2-3
const c = a + b;
```
````

## Custom Styling

Global styles are in `style.css`. Key CSS classes:

| Class | Purpose |
|-------|---------|
| `.feature-grid` | 3-column icon grid |
| `.feature-card` | Card inside `.feature-grid` |
| `.copilot-card` | Purple-accented info box |
| `.terminal-block` | Dark terminal-style container |
| `.info-card` | Subtle bordered callout |
| `.badge-green/blue/purple` | Inline pill badge |
| `.timeline` | Vertical numbered timeline |

## GitHub Pages Setup

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select **GitHub Actions**.
4. Push a commit to `main` — the workflow builds and deploys automatically.

The live URL will be:  
`https://<your-username>.github.io/<repo-name>/`

## License

Presentation content © the authors. Slide framework: [Slidev](https://sli.dev) (MIT).  
GitHub brand assets and color palette are owned by GitHub, Inc.
