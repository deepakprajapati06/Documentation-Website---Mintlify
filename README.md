# Mintlify Homepage Clone

A pixel-accurate, desktop-first HTML/CSS recreation of the [Mintlify](https://www.mintlify.com/) homepage — the Intelligent Knowledge Platform.

---

## 📁 File Structure

```
mintlify-clone/
├── index.html      ← Main HTML markup
├── styles.css      ← All CSS styles (external stylesheet)
└── README.md       ← This file
```

---

## ✅ Sections Recreated

| # | Section | Description |
|---|---------|-------------|
| 1 | **Top Navigation Bar** | Sticky nav with logo, dropdown links (Explore, Use cases, Documentation), and CTA buttons (Contact sales, Start for free) |
| 2 | **Announcement Banner** | "NEW" pill badge with latest feature announcement |
| 3 | **Hero Section** | Large headline with purple gradient text, subtext, dual CTA buttons, purple radial glow background, grid-line overlay, and full browser mockup with sidebar + code block |
| 4 | **Trusted By / Logos** | Row of 10 company names (Anthropic, Coinbase, HubSpot, Zapier, etc.) on a dark background |
| 5 | **Built for Intelligence Age** | 3-card feature grid: LLMs.txt & MCP support, Self-updating AI agent chat, AI Assistant (full-width card with live demo mockup) |
| 6 | **Feature Highlights (2-col)** | Analytics visual with bar charts + JSON theme config code block, alternating text/visual layout |
| 7 | **Intelligent Assistant UI** | Large browser mockup showing AI Q&A interface with related articles panel |
| 8 | **Enterprise Features** | Two-column header + 6 feature blocks (SOC2, SSO, GDPR, White-glove, SLAs, Custom integrations) |
| 9 | **Case Studies / Customer Stories** | Featured Anthropic callout with stats + 6 customer cards (Perplexity, X, Kalshi, Cognition, Replit, Laravel) |
| 10 | **Final Call-To-Action** | Strong heading, subtext, dual CTA buttons, pricing + quickstart links |
| 11 | **Footer** | Brand + social icons, 5 link columns (Explore, Resources, Documentation, Company, Legal), copyright + status badge |

---

## 🎨 Fonts Used

| Font | Usage | Source |
|------|-------|--------|
| **Inter** (300–700) | Primary UI font — all body text, headings, nav, buttons | Google Fonts |
| **Courier New** (monospace) | Code blocks, config file visuals, syntax-highlighted snippets | System font |

---

## 🌈 Colors Used

| Variable | Hex Value | Usage |
|----------|-----------|-------|
| `--bg-primary` | `#0a0a0a` | Page background |
| `--bg-secondary` | `#111111` | Section backgrounds (trusted, enterprise, CTA, footer) |
| `--bg-card` | `#161616` | Card backgrounds |
| `--border` | `#2a2a2a` | Card/component borders |
| `--border-subtle` | `#1e1e1e` | Section dividers, subtle borders |
| `--text-primary` | `#f0f0f0` | Main headings, primary text |
| `--text-secondary` | `#8a8a8a` | Body text, descriptions |
| `--text-muted` | `#555555` | Labels, placeholders, footer text |
| `--accent` | `#9b7fff` | Purple accent — section labels, feature eyebrows |
| Hero gradient | `#c4b5fd → #a78bfa → #7c3aed` | Hero headline gradient text |
| Logo gradient | `#a78bfa → #7c3aed` | Mintlify leaf logo |
| `--accent-green` | `#4ade80` | Status badge, positive metrics |
| `--accent-blue` | `#60a5fa` | Code syntax highlight |
| Code purple | `#c084fc` | Keyword syntax color |
| Code green | `#86efac` | String syntax color |
| Code blue | `#93c5fd` | Function syntax color |
| White | `#ffffff` | Primary CTA button background |

---

## 🖥️ Technical Notes

- **Desktop-only** — minimum width `1280px`, no responsive breakpoints
- **No JavaScript** — pure HTML + CSS only
- **No frameworks** — no Tailwind, no Bootstrap, no React
- **No animations** — static layout, CSS `transition` only on hover states
- **External font** — loaded via Google Fonts CDN (`fonts.googleapis.com`)
- **CSS Variables** — all brand colors defined as custom properties in `:root`
- **Noise texture** — subtle grain overlay via inline SVG `data:` URL for depth
- **Hero effects** — CSS `radial-gradient` glow + CSS grid-line pattern via `background-image` with `mask-image`
- **Browser mockup** — built entirely with HTML/CSS divs (no images)

---

## 🚀 How to Run

Simply open `index.html` in any modern desktop browser. No build step or server needed.

```bash
# Option 1: Double-click index.html
# Option 2: Serve locally
npx serve .
# or
python3 -m http.server 8080
```

> **Note:** Make sure `index.html` and `styles.css` are in the same folder.

---

## 📸 Sections Preview

The page includes these visual highlights:
- Dark `#0a0a0a` background matching Mintlify's exact dark theme
- Purple `#9b7fff` accent color throughout
- Browser chrome mockup in Hero (macOS-style traffic light dots)
- Interactive hover states on cards, nav links, case study cards
- Sidebar navigation mockup inside the hero browser window
- AI chat bubble UI in the feature cards
- Syntax-highlighted code blocks

---

---

## 📸 Screenshots

### Full Page Preview

![Mintlify Clone - Full Page Screenshot](screenshot.png)

---

*Built as a frontend design exercise. Not affiliated with Mintlify, Inc.*
