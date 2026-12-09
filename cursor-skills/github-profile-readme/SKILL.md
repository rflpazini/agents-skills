---
name: github-profile-readme
description: >
  Create, review, or improve GitHub profile READMEs, repository READMEs, and repository
  descriptions/metadata following current best practices. Use this skill whenever a user
  mentions GitHub profile, profile README, repo README, GitHub presence, GitHub portfolio,
  "make my GitHub look good", "improve my GitHub", shields.io badges, github-readme-stats,
  pinned repositories, or any request to document, brand, or optimize their GitHub profile
  or individual repositories. Also trigger when the user pastes raw README content and wants
  it improved, or asks what they should include in their GitHub. Even if they just say
  "help me with my GitHub" — use this skill.
---

# GitHub Profile & Repository README Skill

A comprehensive skill for producing polished, professional GitHub profiles and repository
documentation that stands out to recruiters, collaborators, and the open-source community.

## Scope

This skill covers three distinct deliverables. Identify which one(s) the user needs:

1. **Profile README** — The special `<username>/<username>` repo that shows up on the GitHub profile page.
2. **Repository README** — The `README.md` inside a specific project repo.
3. **Repository Metadata** — Description, topics/tags, website link, and `.github/` community files.

Read references for the relevant section(s):
- Profile README → `references/profile-readme.md`
- Repository README → `references/repo-readme.md`
- Repository Metadata → `references/repo-metadata.md`

---

## Workflow

### Step 1 — Gather context

Before writing anything, collect the following from the user (ask only what's missing):

**For Profile README:**
- Name, role/title (e.g. "Backend Engineer", "DevRel", "Indie Hacker")
- Primary languages / tech stack
- Notable projects or open-source work
- Links: LinkedIn, personal site/blog, dev.to, YouTube, Twitter/X, Docker Hub, etc.
- Do they want dynamic widgets? (stats cards, WakaTime, streak counter)
- Tone: professional, creative, minimalist, or personality-driven?

**For Repository README:**
- What does the project do? What problem does it solve?
- Who is the target audience (end users, developers, DevOps, etc.)?
- Install/usage steps (or ask the user to describe how it works)
- Demo screenshots, GIFs, or live URL?
- Is it open to contributions?
- License type?

**For Repository Metadata:**
- Project description (1–2 sentences, no jargon)
- Relevant topic tags (5–10)
- Live website or docs URL?

### Step 2 — Read the relevant reference file(s)

Always read the appropriate reference(s) before writing content. They contain section
blueprints, markdown patterns, badge snippets, and common mistakes to avoid.

### Step 3 — Produce the output

- Output markdown in a fenced code block so the user can copy-paste it directly.
- For profile READMEs, offer a version WITH dynamic widgets and a minimal version WITHOUT,
  so users without WakaTime/Actions set up can still use something immediately.
- For repo READMEs, adapt the template to the project's complexity:
  - Simple script → short README, no architecture section needed
  - Library/SDK → full template with API reference pointers
  - Service/App → include architecture diagram note, Docker/deploy instructions
- Always explain what the user needs to customize (mark with `<!-- TODO: ... -->`).

### Step 4 — Offer next steps

After delivering the content, suggest relevant improvements:
- Dynamic widgets they could add (github-readme-stats, streak counter, WakaTime)
- Community health files they're missing (CONTRIBUTING.md, CODE_OF_CONDUCT.md)
- Repo-level improvements (pinned repos, topics, descriptions)
- GitHub Actions they could use to keep the README auto-updated

---

## Quality Rules (apply to all output)

- **Be scannable.** Recruiters and engineers skim. Use headers, short paragraphs, badges.
- **No walls of text.** If a section needs 5+ lines of prose, convert to bullets or a table.
- **Lead with value.** The first 3 lines should answer "what is this and why should I care?"
- **Show, don't tell.** Prefer screenshots/GIFs over describing what something looks like.
- **Don't lie.** Never add badges (build: passing, coverage: 100%) that aren't real.
- **Keep badges meaningful.** 3–6 badges is fine. 20 badges = visual noise.
- **Professional photo recommendation.** Mention it if the user has no profile picture.
- **Pin quality, not quantity.** Recommend pinning 4–6 repos that show range of skills.
