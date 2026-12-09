# Repository Metadata & Community Health Files

Beyond the README, there are several pieces of repository metadata and community files
that signal a well-maintained, professional project.

---

## Repository "About" Section

The small sidebar on the right side of every repo. Fill out **all fields**:

| Field | Best Practice |
|-------|--------------|
| **Description** | 1–2 sentences. No "this is a project for...". Lead with what it does. Max ~250 chars. |
| **Website** | Link to docs, live demo, or Docker Hub page. Always fill this if available. |
| **Topics/Tags** | 5–10 relevant tags. See tag strategy below. |
| **Releases** | Create releases for anything you'd call v1.0+. |
| **Packages** | Link if you publish to GitHub Packages, Docker Hub, etc. |

### Repository Description Formula
```
<Action verb> + <what it does> + <for whom / using what>
```

Examples:
- ✅ `CLI tool for managing AWS API Gateway routes via natural language prompts`
- ✅ `Go library for building type-safe HTTP handlers with the Echo framework`
- ✅ `Docker MCP server exposing container lifecycle operations to AI agents`
- ❌ `My project for working with APIs` (too vague)
- ❌ `This repository contains the code for my API gateway tool` (wastes characters)

---

## Topics / Tags Strategy

GitHub uses topics for discoverability. Good tagging brings organic traffic.

### Tagging Rules
1. Use all lowercase, hyphenated (e.g. `api-gateway`, not `API_Gateway`)
2. Include: language, framework, domain, category, type
3. Mix broad tags (high traffic) with specific tags (less competition, more relevant)
4. 7–10 tags is the sweet spot

### Example Tag Sets by Project Type

**Go CLI Tool:**
`go`, `golang`, `cli`, `command-line-tool`, `developer-tools`, `devops`, `open-source`

**Docker MCP Server:**
`docker`, `mcp`, `model-context-protocol`, `ai`, `llm`, `claude`, `devtools`, `go`

**Java Library:**
`java`, `spring-boot`, `library`, `sdk`, `backend`, `open-source`

**API / REST Service:**
`rest-api`, `go`, `echo`, `microservice`, `api`, `backend`, `open-source`

---

## `.github/` Community Health Files

These files live in `.github/` (or repo root) and signal project maturity:

### Minimum for any public repo:
- `README.md` ← already covered
- `LICENSE` ← no license = no legal reuse allowed

### Strongly recommended for OSS / team projects:
- `CONTRIBUTING.md` — How to open issues and PRs
- `CODE_OF_CONDUCT.md` — Community standards (use Contributor Covenant template)
- `.github/ISSUE_TEMPLATE/bug_report.md` — Structured bug report template
- `.github/ISSUE_TEMPLATE/feature_request.md` — Structured feature request template
- `.github/pull_request_template.md` — PR checklist

### Optional but impressive:
- `CHANGELOG.md` — Keep a changelog (keepachangelog.com format)
- `SECURITY.md` — How to report vulnerabilities (private disclosure)
- `CODEOWNERS` — Automatic PR review assignments
- `.github/FUNDING.yml` — GitHub Sponsors / Buy me a coffee

### CONTRIBUTING.md Minimal Template
```markdown
# Contributing to <Project>

## Getting Started
1. Fork the repository
2. Create your branch: `git checkout -b feat/my-feature`
3. Make changes and add tests
4. Commit: `git commit -m "feat: describe what you did"`
5. Push and open a PR

## Commit Convention
We use [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation only
- `chore:` maintenance

## Code Style
- Run `make lint` before committing
- All PRs require tests passing

## Reporting Issues
Use the GitHub issue templates. Include:
- Steps to reproduce
- Expected vs. actual behavior
- Your environment (OS, version, etc.)
```

---

## Pinned Repositories Strategy

Pinned repos are your portfolio showcase. They appear at the top of your profile.

**Rules:**
- Pin 4–6 repos (GitHub allows up to 6)
- Include a mix: your own projects + notable contributions to others
- Every pinned repo MUST have: a description filled in, topics tagged, and a README
- Show range: different languages, problem domains, or types (tool, library, service, automation)
- Avoid pinning: forks of tutorials, empty starter templates, homework assignments

**Signals of a quality pinned repo:**
- Stars (even 10+ is something)
- Recent commit activity
- Docker Hub pull count or NPM downloads badge in README
- Live demo link in the About section

---

## GitHub Profile Checklist

Use this as a final review before calling a profile "done":

### Profile Page
- [ ] Profile picture set (real photo or consistent avatar)
- [ ] Full name set
- [ ] Bio: role + key identity, max 2 lines
- [ ] Location set
- [ ] Website linked
- [ ] LinkedIn URL in social links
- [ ] Profile README created and published
- [ ] 4–6 repos pinned

### Per Pinned Repository
- [ ] Description filled in (About section)
- [ ] 5+ topics tagged
- [ ] Website/demo URL linked (if applicable)
- [ ] README.md present with at least: title, description, installation, usage
- [ ] License file present
- [ ] No obviously broken badges

### Content Quality
- [ ] No "Welcome to my GitHub" generic opener
- [ ] Stats widgets match the actual account (don't use dark theme stats on a sparse account)
- [ ] All links tested and working
- [ ] Tech stack reflects current actual skills
