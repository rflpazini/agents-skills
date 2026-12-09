# Profile README Reference

The profile README lives in `github.com/<username>/<username>` — a public repo named
exactly like the GitHub username. The `README.md` at the root renders on the profile page.

---

## Table of Contents
1. [Section Blueprint](#section-blueprint)
2. [Sidebar Optimization](#sidebar-optimization)
3. [Dynamic Widgets](#dynamic-widgets)
4. [Badges & Icons](#badges--icons)
5. [Common Mistakes](#common-mistakes)
6. [Markdown Snippets](#markdown-snippets)

---

## Section Blueprint

Build the profile README top-to-bottom in this order:

### 1. Header / Banner (optional but impactful)
A 1500×500px banner image with name and role. Clickable to portfolio site.
```markdown
[![Banner](./assets/banner.png)](https://yoursite.com)
```
Alternatively, use a typing SVG for a dynamic animated intro:
```markdown
[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&width=435&lines=Backend+Engineer+%7C+Docker+Captain;Open+Source+%7C+Java+%26+Go)](https://git.io/typing-svg)
```

### 2. Introduction (3–5 lines MAX)
Who you are, what you do, what you're into. NOT a resume paragraph.
```markdown
👋 Hi, I'm **Rafa** — Senior Backend Engineer building high-traffic systems.
🐳 Docker Captain | ☕ Coffee addict | 📷 Photographer  
🔭 Currently working on: MCP servers and Go-based tooling  
📝 I write about Docker, Go, and distributed systems on [dev.to](https://dev.to/yourhandle)
```
Use emoji sparingly — 1 per line max, only if they add scannability.

### 3. Social Badges
Link to LinkedIn, dev.to, YouTube, Docker Hub, personal site. Use shields.io style
`for-the-badge` or `flat` style, consistent across all badges.
```markdown
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourhandle)
[![dev.to](https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/yourhandle)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/u/yourhandle)
```

### 4. Tech Stack / Skills
Keep it honest and relevant. Group by category. Two approaches:

**Approach A — Simple badges (recommended):**
```markdown
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
```

**Approach B — Skill icons (visual, modern):**
Use https://skillicons.dev:
```markdown
[![My Skills](https://skillicons.dev/icons?i=go,java,docker,kubernetes,aws,postgres)](https://skillicons.dev)
```

### 5. GitHub Stats (Dynamic)
Use only if they look good for the user's profile. Skip if stats are sparse.

**Stats Card:**
```markdown
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=USERNAME&show_icons=true&theme=tokyonight&hide_border=true)
```

**Top Languages:**
```markdown
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=USERNAME&layout=compact&theme=tokyonight&hide_border=true)
```

**Streak Counter:**
```markdown
[![GitHub Streak](https://streak-stats.demolab.com?user=USERNAME&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)
```

**Side-by-side layout trick** (GitHub doesn't do columns natively):
```markdown
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=USERNAME&show_icons=true&theme=tokyonight" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=USERNAME&layout=compact&theme=tokyonight" width="48%" />
</p>
```

### 6. WakaTime Stats (optional, for active coders)
Only if the user uses WakaTime. Shows time spent per language.
```markdown
[![WakaTime stats](https://github-readme-stats.vercel.app/api/wakatime?username=USERNAME&theme=tokyonight)](https://wakatime.com/@USERNAME)
```

### 7. Recent Blog Posts (Dynamic via GitHub Actions)
Auto-updates from RSS feed using `gautamkrishnar/blog-post-workflow`:
```markdown
<!-- BLOG-POST-LIST:START -->
<!-- BLOG-POST-LIST:END -->
```
Then add `.github/workflows/blog-post-workflow.yml` to the repo.

### 8. GitHub Trophies (optional)
```markdown
[![trophy](https://github-profile-trophy.vercel.app/?username=USERNAME&theme=tokyonight&no-frame=true&row=1)](https://github.com/ryo-ma/github-profile-trophy)
```

### 9. Footer / Fun Touch (optional)
A quote, a visitor counter, or something personality-driven.
```markdown
![Profile Views](https://komarev.com/ghpvc/?username=USERNAME&color=blue)
```

---

## Sidebar Optimization

The profile sidebar (left column) is the first thing visitors see. Optimize it:

| Field | Best Practice |
|-------|--------------|
| **Profile picture** | Real headshot or consistent avatar. No blurry cropped photos. |
| **Name** | Full name or common handle. |
| **Bio** | 1–2 lines. Job title + key identity. "Backend Engineer · Docker Captain · ☕" |
| **Company** | Current employer (use `@org` to link it). |
| **Location** | City + Country. Shows timezone for collaboration. |
| **Website** | Personal site, portfolio, or most important link. |
| **Social links** | LinkedIn URL in the social field (GitHub has a dedicated LinkedIn field). |
| **Status** | Use it when actively looking for work or open to collaborations. |

---

## Dynamic Widgets

Widgets that auto-update add life to the profile. Here's the ecosystem:

| Widget | What it shows | URL |
|--------|--------------|-----|
| github-readme-stats | Stars, commits, PRs, issues | github.com/anuraghazra/github-readme-stats |
| streak-stats | Daily contribution streak | streak-stats.demolab.com |
| github-profile-trophy | Achievement trophies | github.com/ryo-ma/github-profile-trophy |
| WakaTime card | Coding time by language | Via github-readme-stats |
| blog-post-workflow | Latest blog posts from RSS | github.com/gautamkrishnar/blog-post-workflow |
| readme-typing-svg | Animated typing header | readme-typing-svg.demolab.com |
| skillicons.dev | Skill icons grid | skillicons.dev |
| komarev visitor badge | Profile view counter | komarev.com/ghpvc |

**All themes for github-readme-stats:** dark, radical, merko, gruvbox, tokyonight,
onedark, cobalt, synthwave, highcontrast, dracula. Use `tokyonight` or `dracula` for
dark profiles; `default` or `buefy` for light.

---

## Badges & Icons

### Technology Badges (shields.io)
Pattern: `https://img.shields.io/badge/<LABEL>-<COLOR>?style=<STYLE>&logo=<LOGO>&logoColor=white`

Common logo names (lowercase): go, java, docker, kubernetes, awslambda, postgresql,
mongodb, redis, spring, echo (use `go` instead), github-actions, terraform, grafana,
prometheus, githubactions

Styles: `flat` (subtle), `flat-square` (flat), `for-the-badge` (tall, bold), `social` (GitHub-style)

### Useful Badge Collections
- https://shields.io — custom/dynamic badges
- https://github.com/Ileriayo/markdown-badges — pre-built tech stack badges
- https://github.com/alexandresanlim/Badges4-README.md-Profile — categorized badges
- https://forthebadge.com — fun/personality badges

---

## Common Mistakes

❌ **Widget overload** — 10+ stats cards looks like a widget dashboard, not a profile.
❌ **Fake badges** — `build: passing` or `coverage: 100%` with no CI = immediate credibility loss.
❌ **Wall of text** — Long paragraphs about yourself. Nobody reads them.
❌ **Empty profile** — No bio, no picture, no README. Looks abandoned.
❌ **Stale info** — Old job title, dead links, outdated tech stack.
❌ **Copy-pasted templates** — Generic "I love coding and learning new things" opener.
❌ **Inconsistent style** — Mixing badge styles (some `for-the-badge`, some `social`, some `flat`).

✅ **What great profiles have in common:**
- Clear identity in the first 3 lines
- Consistent visual style (one theme, one badge style)
- At most 2–3 stats widgets, all same theme
- Links to actual work (articles, projects, Docker Hub, etc.)
- Something personal that makes them memorable

---

## Markdown Snippets

### Centered content
```markdown
<div align="center">
  <img src="..." />
  <p>...</p>
</div>
```

### Collapsible section
```markdown
<details>
<summary>📊 My Weekly Dev Stats</summary>
<!-- WakaTime content here -->
</details>
```

### Horizontal rule with style
```markdown
---
```

### HTML table for side-by-side images
```markdown
<table>
  <tr>
    <td><img src="stats-img-url" /></td>
    <td><img src="langs-img-url" /></td>
  </tr>
</table>
```
