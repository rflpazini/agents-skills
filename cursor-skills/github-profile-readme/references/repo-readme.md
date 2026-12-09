# Repository README Reference

The `README.md` at the root of a repository is its homepage. It should answer three
questions in under 30 seconds: **What is it? Why does it matter? How do I use it?**

---

## Table of Contents
1. [Section Blueprint](#section-blueprint)
2. [README by Project Type](#readme-by-project-type)
3. [Badges for Repositories](#badges-for-repositories)
4. [Code Block Best Practices](#code-block-best-practices)
5. [Common Mistakes](#common-mistakes)

---

## Section Blueprint

### Required sections (always include):
1. **Title + Description** — H1 heading + 1–3 sentence description
2. **Badges** — build status, license, version, downloads (only real ones)
3. **Demo / Screenshot** — A picture is worth 1000 lines of README
4. **Installation** — Step-by-step, copy-pasteable commands
5. **Usage** — Minimal working example, first success in < 5 minutes
6. **License**

### Optional but strongly recommended:
7. **Table of Contents** (for READMEs > 100 lines)
8. **Features** — Bullet list of key capabilities
9. **Configuration** — Environment variables, config files explained
10. **Contributing** — Or a link to CONTRIBUTING.md
11. **Roadmap** — What's coming (increases contributor interest)
12. **FAQ** — Pre-empt the top 3 questions

### Optional / context-dependent:
13. **Architecture** — For services and APIs; link to a diagram or docs
14. **API Reference** — For libraries/SDKs; or link to generated docs
15. **Acknowledgments** — Credits for dependencies or inspirations
16. **Changelog** — Or link to CHANGELOG.md
17. **Citation** — For academic/research software

---

## Full Template

```markdown
<div align="center">

# 🚀 Project Name

**One-sentence tagline that immediately explains the value.**

[![Build Status](https://img.shields.io/github/actions/workflow/status/USERNAME/REPO/ci.yml?branch=main&style=flat-square)](https://github.com/USERNAME/REPO/actions)
[![License](https://img.shields.io/github/license/USERNAME/REPO?style=flat-square)](LICENSE)
[![Go Version](https://img.shields.io/github/go-mod/go-version/USERNAME/REPO?style=flat-square)](go.mod)
[![Docker Pulls](https://img.shields.io/docker/pulls/USERNAME/IMAGE?style=flat-square)](https://hub.docker.com/r/USERNAME/IMAGE)

[Demo](https://yourapp.com) · [Documentation](https://docs.yourapp.com) · [Report Bug](../../issues) · [Request Feature](../../issues)

</div>

---

## 📖 About

A more detailed description of what the project does. 2–4 sentences. 
Explain the problem it solves and who it's for.

## ✨ Features

- ⚡ **Fast** — built for high-throughput workloads
- 🔌 **Pluggable** — extend via the plugin interface
- 🐳 **Docker-ready** — official Docker image available
- 🔒 **Secure** — follows OWASP best practices

## 🖼️ Demo

![Demo GIF](./docs/demo.gif)

Or a screenshot:
![Screenshot](./docs/screenshot.png)

## 🚀 Getting Started

### Prerequisites

- Go 1.21+
- Docker 24+ (optional)

### Installation

**Option 1 — Binary:**
\`\`\`bash
go install github.com/USERNAME/REPO@latest
\`\`\`

**Option 2 — Docker:**
\`\`\`bash
docker run -p 8080:8080 username/image:latest
\`\`\`

**Option 3 — From source:**
\`\`\`bash
git clone https://github.com/USERNAME/REPO.git
cd REPO
make build
\`\`\`

## 📖 Usage

\`\`\`bash
# Basic usage
project-name --port 8080 --config ./config.yaml

# With Docker Compose
docker compose up -d
\`\`\`

### Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8080` | HTTP server port |
| `LOG_LEVEL` | `info` | Log verbosity (debug/info/warn/error) |
| `DATABASE_URL` | — | PostgreSQL connection string |

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

\`\`\`bash
# Fork → clone → branch → change → test → PR
git checkout -b feature/amazing-feature
git commit -m "feat: add amazing feature"
git push origin feature/amazing-feature
\`\`\`

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

## ⭐ Support

If this project helped you, please give it a ⭐!
```

---

## README by Project Type

### CLI Tool
Focus on: installation (brew/go install/docker), usage examples with flags, configuration.
Skip: architecture unless it's complex. Include GIF showing the tool in action.

### Library / SDK
Focus on: quick-start code snippet, full API overview table, link to godoc/javadoc.
Lead with a working "hello world" — readers won't read further if they can't try it.

### Docker Image
Focus on: pull command, environment variables table, volume mounts, docker-compose example.
Include a docker-compose.yml snippet in a code block — it's the #1 thing people copy.

### REST API / Service
Focus on: base URL, auth method, endpoint table (method, path, description), request/response examples.
Include curl examples. OpenAPI/Swagger badge if spec exists.

### Open Source Tool / MCP Server
Focus on: what it integrates with, installation, quick-start config. Include badge showing
Docker Hub pull count if hosted there — social proof matters.

### Personal/Portfolio Project
Focus on: what you learned, tech stack used, live demo link, screenshots. Less ops docs.

---

## Badges for Repositories

### CI/CD Status
```markdown
[![CI](https://img.shields.io/github/actions/workflow/status/USER/REPO/ci.yml?style=flat-square&label=CI)](https://github.com/USER/REPO/actions)
```

### License
```markdown
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
```

### Language / Runtime version
```markdown
[![Go Version](https://img.shields.io/github/go-mod/go-version/USER/REPO?style=flat-square)](go.mod)
[![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=flat-square&logo=openjdk)](pom.xml)
```

### Docker Hub
```markdown
[![Docker Pulls](https://img.shields.io/docker/pulls/USER/IMAGE?style=flat-square&logo=docker)](https://hub.docker.com/r/USER/IMAGE)
[![Docker Image Size](https://img.shields.io/docker/image-size/USER/IMAGE/latest?style=flat-square)](https://hub.docker.com/r/USER/IMAGE)
```

### GitHub metrics
```markdown
[![Stars](https://img.shields.io/github/stars/USER/REPO?style=flat-square)](https://github.com/USER/REPO/stargazers)
[![Forks](https://img.shields.io/github/forks/USER/REPO?style=flat-square)](https://github.com/USER/REPO/network)
[![Issues](https://img.shields.io/github/issues/USER/REPO?style=flat-square)](https://github.com/USER/REPO/issues)
[![Last Commit](https://img.shields.io/github/last-commit/USER/REPO?style=flat-square)](https://github.com/USER/REPO/commits)
```

### Code quality
```markdown
[![Go Report Card](https://goreportcard.com/badge/github.com/USER/REPO?style=flat-square)](https://goreportcard.com/report/github.com/USER/REPO)
[![codecov](https://img.shields.io/codecov/c/github/USER/REPO?style=flat-square)](https://codecov.io/gh/USER/REPO)
```

---

## Code Block Best Practices

- Always specify the language for syntax highlighting: ` ```bash `, ` ```go `, ` ```yaml `
- Shell commands: include `$` prefix for context but note it shouldn't be copied
  OR omit `$` so users can copy-paste directly (pick one convention per README)
- For multi-step setup, number the steps with prose + code block per step
- For environment variables, use a table instead of a list

---

## Common Mistakes

❌ **No description at the top** — Users shouldn't have to read code to understand a project.
❌ **Missing installation steps** — "Just clone and run it" is not instructions.
❌ **Stale README** — Commands that no longer work. Test your own docs.
❌ **No visual** — A screenshot or GIF increases engagement dramatically.
❌ **Badges for broken/unconfigured things** — `build: failing` is worse than no badge.
❌ **One-liner README** — "This is a project" tells nothing.
❌ **Overly long README** — For small scripts, 20 lines is enough. Don't add sections for padding.
❌ **No license** — Required for open-source. Default: MIT for tools, Apache 2.0 for libs.
