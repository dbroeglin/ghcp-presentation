---
theme: default
title: "GitHub Copilot & Agentic DevOps"
titleTemplate: "%s"
info: |
  ## GitHub Copilot & Agentic DevOps
  A comprehensive training presentation covering GitHub Copilot features,
  Agentic DevOps concepts, and the future of AI-assisted software development.
  
  Source: https://github.com/github/copilot-docs
author: GitHub Training
colorSchema: dark
highlighter: shiki
shiki:
  themes:
    dark: github-dark
    light: github-light
transition: slide-left
mdc: true
---

<div class="cover-content">

# GitHub Copilot &<br>Agentic DevOps

<p class="cover-subtitle">Your AI-powered pair programmer — and so much more.</p>

<div class="cover-badges">
  <span class="badge badge-green">GitHub Copilot</span>
  <span class="badge badge-purple">Agentic DevOps</span>
  <span class="badge badge-blue">AI-Assisted SDLC</span>
</div>

</div>

<div class="cover-decoration">
  <div class="grid-lines"></div>
</div>

---
layout: default
---

# 👋 About This Presentation

<v-clicks>

- **Audience**: Developers, DevOps engineers, team leads, and anyone curious about AI-assisted development  
- **Goal**: Understand GitHub Copilot's capabilities and how Agentic DevOps transforms the software lifecycle  
- **Format**: Concepts → Demos → Hands-on patterns → Best practices  
- **Duration**: ~90 minutes (adjust to your audience)

</v-clicks>

<v-click>

<div class="info-card mt-8">

> _"The question is not whether AI will change software development — it already has. The question is how you'll harness it."_

</div>

</v-click>

---

# 🗺️ Agenda

<div class="two-col-grid mt-6">
<div>

**Module 1 — GitHub Copilot**
- What is Copilot & how it works  
- IDE autocomplete & Chat  
- Copilot CLI, PR summaries  

**Module 2 — Agentic DevOps**  
- AI agents defined  
- Copilot Coding Agent  
- Issue → PR autonomously  

</div>
<div>

**Module 3 — The Full SDLC**
- Planning → Coding → Review  
- Testing → Deploy → Monitor  

**Module 4 — Power Tools**  
- Custom instructions  
- MCP Servers  
- Context Engineering  

**Module 5 — Security & Best Practices**

</div>
</div>

---
layout: section
---

<div class="section-number">01</div>

# GitHub Copilot

<p class="section-subtitle">Your AI pair programmer — in the IDE, in Chat, in the CLI</p>

---

# What is GitHub Copilot?

<div class="two-col-grid mt-4">
<div>

<v-clicks>

- **AI pair programmer** built into your development environment  
- Trained on **billions of lines of public code** and natural language  
- Integrates with **VS Code, JetBrains, Vim, Neovim, Xcode**, and more  
- Backed by **OpenAI's Codex / GPT-4** models (continuously updated)  
- Powers completions, chat, CLI, PR summaries, docs, and **autonomous agents**

</v-clicks>

</div>
<div>

<v-click>

```bash
# The philosophy behind Copilot
#
#  You describe → Copilot suggests
#  You review   → Copilot refines
#  You approve  → Code ships
#
# From autocomplete to autonomous agent —
# Copilot meets you wherever you work.
```

</v-click>

</div>
</div>

---

# How GitHub Copilot Works

<div class="diagram-container mt-6">

```
┌─────────────────────────────────────────────────────────────────┐
│                     Context Window                              │
│                                                                 │
│  📄 Current file    💬 Comments & docstrings    🖥️ Open tabs    │
│  📁 Repo structure  🔧 Language & framework     🎯 Cursor pos   │
│                                                                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │   Foundation LLM       │
              │  (GPT-4o / Claude / …) │
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │  Code Suggestion(s)    │
              │  ranked by confidence  │
              └────────────────────────┘
```

</div>

<v-click>

<div class="info-card mt-4">
💡 Copilot's quality scales directly with <strong>the context you provide</strong> — comments, function names, tests, and documentation all help it generate better suggestions.
</div>

</v-click>

---

# Copilot Features Overview

<div class="feature-grid mt-6">

<v-clicks>

<div class="feature-card">
  <span class="feature-icon">⌨️</span>
  <strong>Code Completions</strong>
  <p>Ghost text suggestions as you type — single lines to whole functions</p>
</div>

<div class="feature-card">
  <span class="feature-icon">💬</span>
  <strong>Copilot Chat</strong>
  <p>Conversational AI in the IDE and on github.com — ask, explain, refactor</p>
</div>

<div class="feature-card">
  <span class="feature-icon">🖥️</span>
  <strong>Copilot CLI</strong>
  <p>Shell command suggestions and explanations via <code>gh copilot</code></p>
</div>

<div class="feature-card">
  <span class="feature-icon">🔀</span>
  <strong>PR Summaries</strong>
  <p>Auto-generated pull request descriptions from code diffs</p>
</div>

<div class="feature-card">
  <span class="feature-icon">🤖</span>
  <strong>Coding Agent</strong>
  <p>Assign GitHub issues to Copilot — it opens a PR autonomously</p>
</div>

<div class="feature-card">
  <span class="feature-icon">📚</span>
  <strong>Knowledge Bases</strong>
  <p>Org-level documentation indexed for contextual answers</p>
</div>

</v-clicks>

</div>

---
layout: two-cols
---

# Copilot in the IDE

<v-clicks>

- **Ghost text** appears as you type — press `Tab` to accept  
- **Inline Chat** (`Ctrl+I` / `Cmd+I`) — refactor highlighted code  
- **Multi-line suggestions** for entire functions  
- **Alternative suggestions** — cycle with `Alt+]`  
- Works in **80+ languages** (TypeScript, Python, Go, Rust, Java, SQL…)

</v-clicks>

<v-click>

<div class="terminal-block mt-4">

```
// Type this comment:
// Parse a JWT token and return the payload

// Copilot suggests:  ▼ (ghost text)
function parseJWT(token: string) {
  const [, payload] = token.split('.');
  return JSON.parse(atob(payload));
}
```

</div>

</v-click>

::right::

<v-click>

<div class="copilot-card h-full flex flex-col justify-center p-6">

### 💡 Pro Tips

- Write **descriptive comments first**, then let Copilot fill in the code  
- Use **docstrings / JSDoc** to set expectations  
- Keep related files **open in tabs** — Copilot sees them  
- **Name variables well** — Copilot infers intent from names  

</div>

</v-click>

---

# Copilot Chat

<div class="two-col-grid mt-4">
<div>

**What you can ask:**

<v-clicks>

- `/explain` — Explain this code  
- `/fix` — Fix the bug in this function  
- `/tests` — Generate unit tests  
- `/doc` — Write documentation  
- `@workspace` — Ask about your entire repo  
- `@terminal` — Debug shell output  
- `@vscode` — Ask about VS Code features  

</v-clicks>

</div>
<div>

<v-click>

```
You: /explain the following code

def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged

Copilot: This function merges overlapping intervals.
It first sorts intervals by start time, then iterates
through them. If the current interval overlaps with
the last merged interval (start ≤ previous end), it
extends the end. Otherwise, it appends a new interval.

Time: O(n log n) due to sorting | Space: O(n)
```

</v-click>

</div>
</div>

---

# Copilot CLI

<v-clicks>

Install and configure once, use everywhere:

</v-clicks>

```bash {1|3-6|8-13|15-17}
$ gh extension install github/gh-copilot

# Get a command suggestion — describe what you want in English:
$ gh copilot suggest "list all docker containers using more than 500MB memory"
? ghcs target: shell command
  docker stats --no-stream --format "{{.Name}} {{.MemUsage}}" | awk '{if($2+0 > 500) print $1}'

# Explain a command you don't understand:
$ gh copilot explain "awk -F: '{if ($3 >= 1000) print $1}' /etc/passwd"
This command reads /etc/passwd using ':' as a delimiter.
For each line, if the 3rd field (UID) is >= 1000 (regular users),
it prints the 1st field (username). Shows all non-system user accounts.

# Alias for faster access:
$ gh copilot alias -- bash >> ~/.bashrc
$ ghcs "compress this directory as a tar.gz excluding node_modules"
```

---

# Copilot for Pull Requests

<div class="two-col-grid mt-4">
<div>

<v-clicks>

**Automatic PR Summaries**
- Copilot analyzes the diff and writes a clear, structured PR description  
- Saves time and improves team communication  

**Copilot Code Review** _(Preview)_
- Reviews your PR like a teammate would  
- Flags potential bugs, security issues, and improvements  

**Copilot for Commits**
- Suggests commit messages from staged changes  

</v-clicks>

</div>
<div>

<v-click>

```markdown
## Summary
<!-- generated by Copilot -->

This PR adds JWT authentication to the user API
endpoints with refresh token support.

## Changes
- Add `AuthService` with JWT sign/verify methods
- Protect `/api/users` routes with auth middleware  
- Add `/api/auth/refresh` endpoint
- Add unit tests for token expiration edge cases

## Notes for reviewers
- Token expiry is configurable via `JWT_EXPIRES_IN`
- Refresh tokens are stored in httpOnly cookies
```

</v-click>

</div>
</div>

---
layout: section
---

<div class="section-number">02</div>

# Agentic DevOps

<p class="section-subtitle">From pair programmer to autonomous teammate</p>

---

# The Evolution of DevOps

<div class="timeline mt-8">

<v-clicks>

<div class="timeline-item">
  <div class="timeline-marker timeline-marker-gray">2010s</div>
  <div class="timeline-content">
    <strong>Traditional DevOps</strong> — CI/CD pipelines, infrastructure-as-code, manual code review
  </div>
</div>

<div class="timeline-item">
  <div class="timeline-marker timeline-marker-blue">2021</div>
  <div class="timeline-content">
    <strong>AI-Assisted Development</strong> — GitHub Copilot launches: autocomplete, suggestions, pair programming
  </div>
</div>

<div class="timeline-item">
  <div class="timeline-marker timeline-marker-green">2023–24</div>
  <div class="timeline-content">
    <strong>Conversational AI</strong> — Copilot Chat, workspace context, multi-turn conversations in the IDE
  </div>
</div>

<div class="timeline-item">
  <div class="timeline-marker timeline-marker-purple">2025+</div>
  <div class="timeline-content">
    <strong>Agentic DevOps</strong> — Autonomous agents complete tasks end-to-end: issue → code → PR → deploy
  </div>
</div>

</v-clicks>

</div>

---

# What is an AI Agent?

<div class="two-col-grid mt-6">
<div>

<v-clicks>

An AI **agent** is a system that:

1. **Perceives** its environment (code, issues, tests, CI)
2. **Reasons** about what needs to be done
3. **Takes actions** (write code, run commands, open PRs)
4. **Evaluates** results and iterates

Unlike traditional automation:
- Agents **understand intent**, not just instructions
- Agents **handle ambiguity** and make decisions
- Agents **know when to ask** for human input

</v-clicks>

</div>
<div>

<v-click>

```
Perception
  │  Issue: "Fix the 404 on /api/users"
  ▼
Reasoning
  │  "I need to: 1) find the route handler
  │   2) check middleware  3) trace the error"
  ▼
Action
  │  Read files → Identify bug → Write fix
  │  Run tests → All pass → Open PR
  ▼
Evaluation
  │  CI: ✅  Tests: ✅  Linting: ✅
  │  → Request review from team
  ▼
Human review & merge
```

</v-click>

</div>
</div>

---

# Agentic DevOps: Defined

<div class="info-card large mt-6">

> **Agentic DevOps** is the application of autonomous AI agents throughout the entire software development lifecycle — where AI doesn't just assist, but proactively **plans, codes, reviews, tests, and deploys** with humans in the loop for approval and direction.

</div>

<v-clicks>

<div class="three-col-grid mt-6">

<div class="stat-card">
  <div class="stat-number green">↑55%</div>
  <div class="stat-label">Developer productivity gains reported by teams using Copilot</div>
</div>

<div class="stat-card">
  <div class="stat-number purple">Autonomous</div>
  <div class="stat-label">Agents handle entire tasks from issue triage to PR creation</div>
</div>

<div class="stat-card">
  <div class="stat-number blue">Human-in-loop</div>
  <div class="stat-label">Developers remain in control — review, approve, redirect agents</div>
</div>

</div>

</v-clicks>

---

# GitHub Copilot Coding Agent

<div class="two-col-grid mt-4">
<div>

<v-clicks>

**How it works:**
1. Assign a GitHub Issue to **Copilot**  
2. Copilot analyzes the issue and **creates a plan**  
3. It opens a draft branch and **writes the code**  
4. Runs **tests and linting** automatically  
5. Opens a **Pull Request** for human review  

**When to use it:**
- Bug fixes with clear reproduction steps  
- Small features with clear acceptance criteria  
- Refactoring with existing tests  
- Documentation updates  

</v-clicks>

</div>
<div>

<v-click>

```markdown
**Issue: #247 — Add rate limiting to /api/search**

Assignees: @Copilot 🤖

---
Copilot started working on this • 2 min ago

📋 Plan:
1. Install `express-rate-limit` dependency
2. Create `rateLimit` middleware in `src/middleware/`
3. Apply to `/api/search` route
4. Add integration tests
5. Update API documentation

🔀 Draft PR #251 opened
✅ Tests passing (14/14)
⏳ Awaiting review
```

</v-click>

</div>
</div>

---

# From Issue to PR: The Agentic Flow

<div class="diagram-container mt-4">

```
GitHub Issue Created
        │
        ▼
  @Copilot assigned ──────────────────────────────────────────────┐
        │                                                          │
        ▼                                                     If blocked
  Read Issue + Codebase Context                                    │
        │                                                          ▼
        ▼                                              Ask human for clarification
  Create execution plan                                            │
        │                                                          │
        ▼                                                          │
  Open draft branch                                               ◄┘
        │
        ├──► Write code changes
        ├──► Run: npm test / pytest / go test
        ├──► Run: linter / type-checker
        └──► All green? → Open PR with summary
                │
                ▼
        Human reviews & approves
                │
                ▼
           Merge & Deploy 🚀
```

</div>

---
layout: section
---

<div class="section-number">03</div>

# The Full SDLC with Copilot

<p class="section-subtitle">AI assistance at every phase of the development lifecycle</p>

---

# Planning Phase 📋

<div class="two-col-grid mt-4">
<div>

**Copilot in Planning:**

<v-clicks>

- **Issue drafting** — Copilot suggests acceptance criteria  
- **Architecture Q&A** — `@workspace` to ask about existing patterns  
- **Technical debt analysis** — Ask Copilot to identify areas for improvement  
- **Effort estimation** — Copilot can estimate complexity of tasks  
- **Documentation** — Auto-generate specs from code  

</v-clicks>

</div>
<div>

<v-click>

```
You: @workspace 
     What's the best place to add 
     authentication to our API?

Copilot: Based on your codebase, you're using
Express.js with a layered architecture. 
I see middleware in `src/middleware/` and 
route handlers in `src/routes/`.

Recommendation: Add auth middleware in
`src/middleware/auth.ts` and apply it to
protected routes in `src/routes/index.ts`.

Your existing `validateRequest` middleware
in `src/middleware/validate.ts` is a good
pattern to follow. Want me to generate the
auth middleware based on that pattern?
```

</v-click>

</div>
</div>

---

# Coding Phase 💻

<v-clicks>

Copilot helps you write better code faster — across the entire coding workflow:

</v-clicks>

```typescript {1-5|7-15|17-24}
// 1️⃣ Comment-driven development — describe intent, Copilot generates code
// Parse CSV file and return an array of User objects, handle malformed rows

// 2️⃣ Test-driven — write the test, Copilot fills the implementation
describe('UserParser', () => {
  it('should skip rows with missing required fields', () => {
    const csv = 'id,name,email\n1,,test@example.com\n2,Alice,alice@example.com';
    expect(parseUsers(csv)).toHaveLength(1);
    expect(parseUsers(csv)[0].name).toBe('Alice');
  });
});

// Copilot sees the test and suggests the implementation:
function parseUsers(csv: string): User[] {
  const [header, ...rows] = csv.trim().split('\n');
  const keys = header.split(',');
  return rows
    .map(row => Object.fromEntries(keys.map((k, i) => [k, row.split(',')[i]])))
    .filter(obj => obj.id && obj.name && obj.email) as User[];
}

// 3️⃣ Refactoring — highlight code and ask:
// /fix Make this more readable and handle edge cases
// /explain What does this regex do?
```

---

# Code Review Phase 🔍

<div class="two-col-grid mt-4">
<div>

**Copilot as Reviewer:**

<v-clicks>

- Auto-generated **PR descriptions** with context  
- **Copilot Code Review** flags issues before human review  
- Identifies **security vulnerabilities** (SQL injection, XSS)  
- Flags **performance problems** (N+1 queries, memory leaks)  
- Suggests **best practices** for the language/framework  
- **Explains** why something is a concern  

</v-clicks>

</div>
<div>

<v-click>

```diff
# Copilot Code Review comment on PR #124:

- user = db.query(f"SELECT * FROM users 
-   WHERE id = {user_id}")
+ # ⚠️ SQL Injection vulnerability detected
+ # 
+ # Copilot suggestion:
+ user = db.execute(
+   "SELECT * FROM users WHERE id = ?",
+   (user_id,)
+ )
+
+ # Parameterized queries prevent SQL injection
+ # by treating user input as data, not code.
```

</v-click>

</div>
</div>

---

# Testing Phase 🧪

<v-clicks>

Copilot dramatically reduces the time to write comprehensive tests:

</v-clicks>

```python {1|3-20|22-27}
# Ask Copilot: /tests for the UserService class

# Generated by Copilot:
class TestUserService:
    def test_create_user_success(self, db_session):
        service = UserService(db_session)
        user = service.create(name="Alice", email="alice@example.com")
        assert user.id is not None
        assert user.created_at is not None

    def test_create_user_duplicate_email_raises(self, db_session):
        service = UserService(db_session)
        service.create(name="Alice", email="alice@example.com")
        with pytest.raises(DuplicateEmailError):
            service.create(name="Alice2", email="alice@example.com")

    def test_create_user_invalid_email_raises(self, db_session):
        service = UserService(db_session)
        with pytest.raises(ValidationError, match="invalid email"):
            service.create(name="Alice", email="not-an-email")

# Copilot also generates edge cases you might miss:
#   - Empty name
#   - SQL injection in name field
#   - Very long email addresses
#   - Unicode characters in name
```

---

# Deployment & Monitoring Phase 🚀

<div class="two-col-grid mt-4">
<div>

**Deployment with Copilot:**

<v-clicks>

- **Pipeline generation** — Ask Copilot to write GitHub Actions workflows  
- **Dockerfile creation** — From your project structure  
- **IaC assistance** — Bicep, Terraform, Helm charts  
- **Environment configuration** — Validate `.env` structures  

**Monitoring:**
- Ask Copilot to **explain log output**  
- Generate **alert runbooks**  
- Write **KQL / PromQL queries** for dashboards  

</v-clicks>

</div>
<div>

<v-click>

```yaml
# Copilot Chat: "Generate a CI/CD pipeline for
# my Node.js app with tests and Docker push"

name: CI/CD Pipeline
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci && npm test

  docker:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

</v-click>

</div>
</div>

---
layout: section
---

<div class="section-number">04</div>

# Power Tools

<p class="section-subtitle">Custom instructions, MCP Servers, and context engineering</p>

---

# Custom Instructions

**Tell Copilot how your team works — once, for everyone.**

<div class="two-col-grid mt-4">
<div>

<v-clicks>

Create `.github/copilot-instructions.md` in your repo:

- Define your **coding standards**  
- Specify **preferred libraries and frameworks**  
- Set **naming conventions**  
- List **patterns to avoid**  
- Add **security requirements**  

Copilot uses this as context for every suggestion in that repository.

</v-clicks>

</div>
<div>

<v-click>

```markdown
# Copilot Instructions

## Language & Framework
- TypeScript with strict mode enabled
- Express.js for HTTP, Prisma for ORM
- Jest for unit tests, Supertest for integration

## Code Style  
- Use async/await, avoid raw Promises
- All functions must have JSDoc comments
- Error handling: use Result<T,E> pattern
- No `any` types — use `unknown` with guards

## Security
- Always parameterize SQL queries
- Validate all user input with Zod schemas
- Use `helmet` middleware on all routes
- Never log sensitive data (tokens, passwords)

## Testing
- Aim for >80% coverage on service layer
- Each test file mirrors its source file path
```

</v-click>

</div>
</div>

---

# Copilot Spaces

<v-clicks>

**Shared AI workspaces with curated context for your team.**

</v-clicks>

<div class="feature-grid-2 mt-6">

<v-clicks>

<div class="feature-card-wide">
  <span class="feature-icon">📁</span>
  <div>
    <strong>Curated Context</strong>
    <p>Add repos, documents, APIs, runbooks — Copilot draws on them for every answer in the Space</p>
  </div>
</div>

<div class="feature-card-wide">
  <span class="feature-icon">👥</span>
  <div>
    <strong>Team Knowledge</strong>
    <p>Onboard new developers instantly — all tribal knowledge is available in one Space</p>
  </div>
</div>

<div class="feature-card-wide">
  <span class="feature-icon">🔗</span>
  <div>
    <strong>Cross-Repo Intelligence</strong>
    <p>Copilot understands the relationships between your microservices, shared libraries, and APIs</p>
  </div>
</div>

<div class="feature-card-wide">
  <span class="feature-icon">🔒</span>
  <div>
    <strong>Access Control</strong>
    <p>Scoped to teams — developers only see what they have access to</p>
  </div>
</div>

</v-clicks>

</div>

---

# MCP Servers — Extending Copilot

<div class="two-col-grid mt-4">
<div>

**Model Context Protocol (MCP)** is an open standard that lets you connect Copilot to **any external tool or data source**.

<v-clicks>

**Available MCP servers:**
- 🗄️ **Databases** (Postgres, SQLite, MongoDB)  
- 📡 **APIs** (GitHub, Azure, Jira, Slack)  
- 📦 **Package registries** (npm, PyPI)  
- 🔍 **Search** (Brave, Bing, internal wikis)  
- 🛠️ **Dev tools** (Sentry, Datadog, Terraform)  
- 🧠 **Your own custom servers**  

</v-clicks>

</div>
<div>

<v-click>

```json
// .vscode/mcp.json — connect Copilot to your tools
{
  "servers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PAT}"
      }
    },
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

</v-click>

</div>
</div>

---

# Context Engineering

> **Context Engineering** is the practice of deliberately crafting the information you provide to an AI agent to maximise the quality and relevance of its output.

<v-clicks>

<div class="context-tips mt-6">

| 🟢 Do | 🔴 Don't |
|---|---|
| Write descriptive comments before coding | Ask vague questions ("fix this") |
| Name variables and functions clearly | Use single-letter variable names |
| Open related files in editor tabs | Work with too many unrelated files open |
| Provide examples in your prompt | Assume Copilot knows your business domain |
| Use `.github/copilot-instructions.md` | Repeat project conventions every session |
| Reference specific files with `#file:` | Expect Copilot to find files on its own |

</div>

</v-clicks>

<v-click>

<div class="info-card mt-4">

💡 The better you are at context engineering, the more autonomously Copilot can act. This is the key skill of the agentic era.

</div>

</v-click>

---
layout: section
---

<div class="section-number">05</div>

# Security & Governance

<p class="section-subtitle">Keeping humans in control while moving fast</p>

---

# Security Considerations

<div class="two-col-grid mt-4">
<div>

**Built-in Protections:**

<v-clicks>

- **Secret scanning** — Copilot won't suggest real API keys or tokens  
- **Code security** — Integration with GitHub Advanced Security  
- **Vulnerability patterns** — Trained to avoid CWE/OWASP top issues  
- **Duplication detection** — Flags when output matches public code  

**Your responsibility:**
- Always **review Copilot's output** before merging  
- Run **SAST scans** (CodeQL, Semgrep) on Copilot-generated code  
- Use **branch protection** and required reviews  

</v-clicks>

</div>
<div>

<v-click>

```yaml
# .github/workflows/security.yml
# Auto-scan all code — including Copilot-generated

name: Security Scan
on: [push, pull_request]

jobs:
  codeql:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript, python
      - uses: github/codeql-action/analyze@v3
        
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: gitleaks/gitleaks-action@v2
```

</v-click>

</div>
</div>

---

# Governance & Enterprise Controls

<v-clicks>

Copilot for Business / Enterprise provides controls for organizations:

</v-clicks>

<div class="feature-grid mt-6">

<v-clicks>

<div class="feature-card">
  <span class="feature-icon">🏢</span>
  <strong>Policy Management</strong>
  <p>Enable/disable features per organization, team, or repository</p>
</div>

<div class="feature-card">
  <span class="feature-icon">📊</span>
  <strong>Audit Logs</strong>
  <p>All Copilot interactions are logged — who used it, when, what was suggested</p>
</div>

<div class="feature-card">
  <span class="feature-icon">🔐</span>
  <strong>Data Privacy</strong>
  <p>Enterprise: prompts and suggestions are NOT used to train models</p>
</div>

<div class="feature-card">
  <span class="feature-icon">🛡️</span>
  <strong>IP Protection</strong>
  <p>Copyright indemnification for Copilot-generated code</p>
</div>

<div class="feature-card">
  <span class="feature-icon">🌐</span>
  <strong>Network Controls</strong>
  <p>Route through corporate proxies, restrict to approved domains</p>
</div>

<div class="feature-card">
  <span class="feature-icon">📋</span>
  <strong>Usage Metrics</strong>
  <p>Acceptance rates, active users, and productivity insights per team</p>
</div>

</v-clicks>

</div>

---

# Best Practices for Teams

<div class="best-practices-grid mt-6">

<v-clicks>

<div class="practice-item practice-green">
  <strong>✅ Start with simple tasks</strong>
  <p>Begin with bug fixes and boilerplate — build trust before assigning complex features to Copilot agents</p>
</div>

<div class="practice-item practice-green">
  <strong>✅ Write great issues</strong>
  <p>Clear acceptance criteria, links to related code, examples of expected behavior = better agent output</p>
</div>

<div class="practice-item practice-green">
  <strong>✅ Keep tests green</strong>
  <p>Agents use tests as their compass — strong test coverage is your safety net for agentic workflows</p>
</div>

<div class="practice-item practice-green">
  <strong>✅ Use copilot-instructions.md</strong>
  <p>Document your team's conventions once — Copilot follows them in every suggestion across the repo</p>
</div>

<div class="practice-item practice-red">
  <strong>❌ Don't skip code review</strong>
  <p>AI-generated code still needs human review — Copilot can introduce subtle bugs or miss edge cases</p>
</div>

<div class="practice-item practice-red">
  <strong>❌ Don't over-automate too fast</strong>
  <p>Gradually expand agent permissions as your team builds confidence with the workflow</p>
</div>

</v-clicks>

</div>

---
layout: section
---

<div class="section-number">06</div>

# The Future is Agentic

<p class="section-subtitle">What's next for GitHub Copilot and AI-assisted development</p>

---

# Key Takeaways

<v-clicks>

<div class="takeaway-list mt-6">

1. 🤖 **Copilot is more than autocomplete** — it's Chat, CLI, PR summaries, code review, and autonomous agents

2. 🔁 **Agentic DevOps closes the loop** — AI agents handle entire tasks across the SDLC, with humans approving at key gates

3. 🎯 **Context is everything** — the quality of AI output scales directly with the quality of context you provide

4. 🔐 **Security doesn't sleep** — always pair Copilot workflows with CodeQL, secret scanning, and human review

5. 📋 **Invest in instructions** — `.github/copilot-instructions.md` multiplies Copilot's value across your whole team

</div>

</v-clicks>

---

# 📚 Resources

<div class="resources-grid mt-6">

<div class="resource-card">
  <strong>📖 Official Docs</strong>
  <ul>
    <li><a href="https://docs.github.com/copilot">docs.github.com/copilot</a></li>
    <li><a href="https://github.com/features/copilot">github.com/features/copilot</a></li>
  </ul>
</div>

<div class="resource-card">
  <strong>🎓 Learning Paths</strong>
  <ul>
    <li><a href="https://learn.microsoft.com/training/paths/copilot/">Microsoft Learn: GitHub Copilot</a></li>
    <li><a href="https://gh.io/copilot-fundamentals">GitHub Copilot Fundamentals</a></li>
  </ul>
</div>

<div class="resource-card">
  <strong>🤖 Agentic DevOps</strong>
  <ul>
    <li><a href="https://azure.microsoft.com/blog/agentic-devops">Azure Blog: Agentic DevOps</a></li>
    <li><a href="https://developer.microsoft.com/blog/reimagining-every-phase-of-the-developer-lifecycle">MS Dev Blog: Reimagining the Dev Lifecycle</a></li>
  </ul>
</div>

<div class="resource-card">
  <strong>🔧 MCP Ecosystem</strong>
  <ul>
    <li><a href="https://modelcontextprotocol.io">modelcontextprotocol.io</a></li>
    <li><a href="https://github.com/modelcontextprotocol/servers">MCP Servers Registry</a></li>
  </ul>
</div>

<div class="resource-card">
  <strong>🛡️ Security</strong>
  <ul>
    <li><a href="https://docs.github.com/code-security">GitHub Advanced Security</a></li>
    <li><a href="https://codeql.github.com">CodeQL</a></li>
  </ul>
</div>

<div class="resource-card">
  <strong>🌐 Community</strong>
  <ul>
    <li><a href="https://github.com/community">GitHub Community Forum</a></li>
    <li><a href="https://gh.io/universe">GitHub Universe (annual conference)</a></li>
  </ul>
</div>

</div>

---
layout: center
---

<div class="end-slide">

# 🙏 Thank You

<p class="end-subtitle">Questions? Let's explore Copilot together.</p>

<div class="end-badges">
  <span class="badge badge-green">github.com/features/copilot</span>
  <span class="badge badge-purple">docs.github.com/copilot</span>
</div>

<div class="end-decoration">
  <pre class="end-ascii">
   ██████╗ ██╗████████╗██╗  ██╗██╗   ██╗██████╗
  ██╔════╝ ██║╚══██╔══╝██║  ██║██║   ██║██╔══██╗
  ██║  ███╗██║   ██║   ███████║██║   ██║██████╔╝
  ██║   ██║██║   ██║   ██╔══██║██║   ██║██╔══██╗
  ╚██████╔╝██║   ██║   ██║  ██║╚██████╔╝██████╔╝
   ╚═════╝ ╚═╝   ╚═╝   ╚═╝  ╚═╝ ╚═════╝ ╚═════╝
  </pre>
</div>

</div>
