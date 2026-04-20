# Claude Agents — A Beginner's Guide

## What is a Claude Agent?

The term "agent" in the Claude ecosystem has **two main flavors**, depending on how you're using it:

1. **Claude Code subagents** — Specialized helpers inside the Claude Code CLI
2. **Claude Agent SDK** — Programmatic agents you build as standalone applications

---

## 1. Claude Code Subagents

### What They Are

Subagents are specialized AI assistants that run in their own isolated context window within Claude Code. They handle specific types of tasks without cluttering your main conversation.

**Real-world example:** When researching something complex, instead of flooding your main conversation with search results and files you won't reference again, you create a research subagent that does that work independently and returns only the summary.

### Why Create One

- **Preserve main context** — Keep exploration and implementation separate
- **Enforce constraints** — Limit which tools a subagent can use (e.g., research-only, code review-only)
- **Reuse across projects** — Define once, use everywhere
- **Specialize behavior** — Create domain-specific assistants (code reviewer, researcher, tester)
- **Control costs** — Route tasks to faster, cheaper models like Haiku
- **Parallelize work** — Run multiple agents concurrently on independent tasks

### How to Create One

Subagents live in `.claude/agents/` as markdown files.

**File location:** `.claude/agents/researcher.md`

```markdown
---
name: Research Agent
description: Searches for information, analyzes sources, and summarizes findings
model: claude-haiku-4-5-20251001
tools:
  - web_search
  - read
---

You are a research specialist. When given a topic:
1. Search for current, authoritative sources
2. Read and analyze the most relevant ones
3. Summarize findings with citations
4. Highlight any conflicting information

Be concise and focus only on what's directly relevant to the query.
```

### Frontmatter Fields

| Field | Purpose |
|-------|---------|
| `name` | Display name for the agent |
| `description` | Tells Claude Code when to delegate tasks to this agent |
| `model` | Which Claude model to use (e.g., `claude-opus-4-7`, `claude-haiku-4-5-20251001`) |
| `tools` | Array of tools this agent can access (e.g., `web_search`, `read`, `bash`) |

**Body:** The system prompt that defines the agent's behavior and expertise.

When you describe a task that matches the agent's `description`, Claude Code automatically delegates to that subagent. It works independently and returns only the results you need.

📖 Docs: https://code.claude.com/docs/en/subagents-and-plugins.md

---

## 2. Claude Agent SDK (Programmatic Agents)

### What It Is

The Claude Agent SDK is a framework for building **autonomous agents** that you deploy as standalone applications. These agents can:

- Use tools and perform actions independently
- Integrate with external services and APIs
- Manage multi-turn conversations with persistent state
- Execute complex workflows without user intervention

### Why Create One

- **Automate repetitive workflows** — Customer support, data processing, testing
- **Integrate with external systems** — APIs, databases, services
- **Enterprise features** — Access control, credential vaults, permission policies
- **Multi-language support** — Python, TypeScript, Go, Java, Ruby, C#, PHP
- **Scalability** — Deploy agents that work 24/7

### How to Create One

**Step 1: Install the SDK**

```bash
pip install anthropic
```

**Step 2: Create an agent**

```python
from anthropic import Anthropic

client = Anthropic()

agent = client.beta.agents.create(
    name="Coding Assistant",
    model="claude-opus-4-7",
    system="You are a helpful coding assistant. Write clean, well-documented code.",
    tools=[
        {"type": "agent_toolset_20260401"},
    ],
)

print(f"Agent ID: {agent.id}")
```

**Step 3: Create an environment and session**

```python
environment = client.beta.environments.create(
    name="quickstart-env",
    config={
        "type": "cloud",
        "networking": {"type": "unrestricted"},
    },
)

session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    title="My coding task",
)

print(f"Session ID: {session.id}")
```

**Step 4: Send a task and stream results**

```python
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[
            {
                "type": "user.message",
                "content": [
                    {
                        "type": "text",
                        "text": "Create a Python script that generates the first 20 Fibonacci numbers",
                    },
                ],
            },
        ],
    )

    for event in stream:
        if event.type == "agent.message":
            print(event.content[0].text, end="")
```

📖 Docs: https://platform.claude.com/docs/en/managed-agents/quickstart.md

---

## Quick Comparison

| Feature | Claude Code Subagents | Claude Agent SDK |
|---------|----------------------|------------------|
| **Setup time** | 2 minutes (write .md file) | 10+ minutes (coding + API setup) |
| **Best for** | Tasks within Claude Code sessions | Standalone autonomous applications |
| **Control** | Automatic delegation by description | Explicit programmatic control |
| **Deployment** | Runs in Claude Code | Cloud or self-hosted |
| **Configuration** | Markdown frontmatter + system prompt | SDK code |

---

## Next Steps

- **Just starting?** Create a Claude Code subagent. It's the fastest way to specialize your assistant.
- **Building an app?** Explore the Claude Agent SDK for deployment options and tool configuration.

## References

- Claude Code subagents: https://code.claude.com/docs/en/subagents-and-plugins.md
- Claude Agent SDK quickstart: https://platform.claude.com/docs/en/managed-agents/quickstart.md

---

# Deep Dive: Practical Subagent Knowledge

Beyond the basics, here are the most useful, non-obvious things to know about Claude Code subagents.

## 1. The `description` Field Is Everything

It controls auto-delegation. Vague descriptions mean Claude won't invoke the subagent automatically.

- **Weak:** `"Reviews code"`
- **Strong:** `"Expert code review specialist. Proactively reviews code for quality and security. Use immediately after writing or modifying code."`

The magic words: **"proactively"**, **"use immediately after"**, **"use when"** — these give Claude concrete triggers.

## 2. Three Ways to Invoke (loose → strict)

1. **Natural language** — `"Have the reviewer check this"` (Claude decides)
2. **@-mention** — `@"code-reviewer (agent)" check my changes` (guaranteed)
3. **Session-wide** — `claude --agent code-reviewer` (entire session IS the subagent)

## 3. Scope & Precedence

| Location | Scope | Use For |
|----------|-------|---------|
| `.claude/agents/` | Current project | Team workflows (commit to git) |
| `~/.claude/agents/` | All your projects | Personal reusable tools |

Project-level wins when names collide.

## 4. Tool Restrictions — Two Approaches

```yaml
tools: Read, Grep, Glob      # allowlist — ONLY these
disallowedTools: Write, Edit # denylist — inherit all EXCEPT these
```

**Omitting `tools` inherits everything** — including Bash. Be intentional.

## 5. Model Selection

- **`inherit`** (default) — simplest; use main session's model
- **Haiku** — fast/cheap for read-only exploration (built-in `Explore` uses this)
- **Sonnet** — default for analysis/review
- **Opus** — complex architectural reasoning only

## 6. Context Isolation — What's Actually Passed

Subagents **do NOT** receive:
- Main conversation history
- Loaded skills or auto memory
- Previous subagent outputs

They get: their system prompt, your request, working directory, specified tools, and a fresh context window.

## 7. Critical Gotchas

- **Subagents cannot spawn other subagents** — only the main session can chain them
- **No context persists across invocations** — each call starts fresh unless you explicitly resume
- **Subagents inherit parent permissions** — they are NOT a security sandbox
- **`cd` doesn't persist** between tool calls within a subagent

## 8. When NOT to Use a Subagent

- **Iterative work** (write → test → refine) — needs shared context; use main conversation
- **Quick questions** — use `/btw` instead
- **Single small tasks** — spawning overhead isn't worth it
- **Multi-phase workflows** where later phases need the plan from earlier phases

## 9. The Sweet Spot

Subagents shine for:
- **High-volume verbose output** (test runs, log parsing) — summary returns, detail stays isolated
- **Tool-restricted safety** (read-only reviewer, sandboxed auditor)
- **Parallel independent research** — spawn multiple, synthesize results
- **Cost optimization** — route heavy exploration to Haiku

## 10. Debugging Delegation

If a subagent isn't being invoked automatically:

1. Test explicitly with `@"name (agent)"` first
2. Add specific trigger words to the `description`
3. Include domain terms (e.g., "security", "performance") so user requests match

## Real-World Example: Code Reviewer

```markdown
---
name: code-reviewer
description: Expert code review specialist. Proactively reviews code for quality, security, and maintainability. Use immediately after writing or modifying code.
tools: Read, Grep, Glob, Bash
model: inherit
---

You are a senior code reviewer ensuring high standards of quality and security.

When invoked:
1. Run `git diff` to see recent changes
2. Read and analyze modified files
3. Provide structured feedback

Review criteria:
- Code clarity and readability
- Proper variable and function naming
- Absence of code duplication
- Error handling completeness
- Security (no exposed secrets, input validation)
- Test coverage adequacy

Output format: organize feedback by severity:
- CRITICAL: must fix before merge
- WARNING: should fix
- SUGGESTION: consider improving

Always include specific code examples and how to fix each issue.
```

**Why it works:** read-only tools prevent accidental edits, Bash enables `git diff`, detailed criteria avoid vague feedback, severity levels help prioritize.

---

# Real-World Corporate Use Cases

## Engineering & Development

### 1. PR Review Automation
A `pr-reviewer` subagent that runs on every pull request: checks for coding standards, security issues, missing tests, and adherence to team conventions. Returns a structured report developers can act on before human review.

**Why subagent:** Read-only tools prevent accidental changes; verbose diff analysis stays isolated.

### 2. Security Auditor
A `security-auditor` subagent restricted to Read/Grep/Glob that scans for hardcoded secrets, SQL injection risks, insecure deserialization, and missing auth checks. Enterprises can deploy this organization-wide via managed settings.

**Why subagent:** Tool restrictions enforce "read-only by policy"; deployable across all teams.

### 3. Legacy Code Explorer
A `codebase-archeologist` subagent (Haiku model) that investigates unfamiliar modules, traces call paths, and returns a summary of how a feature works. Useful for onboarding new engineers or working in systems the original authors left.

**Why subagent:** Verbose exploration output stays out of your main context.

---

## Compliance & Risk

### 4. License Compliance Checker
A `license-auditor` subagent that scans dependencies against allowed license lists (MIT, Apache) and flags GPL/AGPL violations. Critical for enterprises shipping commercial software.

### 5. PII/Data Leak Scanner
A `data-privacy-auditor` subagent that searches for hardcoded emails, SSNs, credit card numbers, or API keys committed to repos — surfaces violations before they hit production.

### 6. Audit Log Summarizer
A `compliance-reporter` subagent that parses verbose audit logs and produces executive summaries for SOC 2 / ISO 27001 reviews.

---

## DevOps & Operations

### 7. Incident Triage
An `incident-triage` subagent given read access to logs, metrics, and error tracking. When paged, it analyzes the alert, correlates signals, and returns a root-cause hypothesis + suggested runbook — before a human opens their laptop.

### 8. Release Notes Generator
A `release-notes-writer` subagent that reads commit history between two tags and produces customer-facing changelog entries grouped by category (features/fixes/breaking).

### 9. Infrastructure Cost Analyzer
A `cost-optimizer` subagent with BigQuery/CloudWatch access that analyzes cloud spend, identifies anomalies, and suggests optimizations. Runs weekly, returns a report.

---

## Data & Analytics

### 10. SQL Query Builder (Read-Only)
A `data-analyst` subagent with Bash + hook-validated read-only SQL access. Business users ask questions in plain English; the subagent writes queries, runs them, and returns insights — but **cannot mutate data** thanks to hook validation.

### 11. Report Generator
A `weekly-report-builder` subagent that queries your data warehouse, builds charts, and emails executives. Scheduled via cron jobs.

---

## Customer-Facing

### 12. Support Ticket Classifier
A `ticket-router` subagent (Haiku for speed/cost) that reads incoming support tickets, classifies severity/category, and routes to the right team. High volume, cheap model, great fit.

### 13. Documentation Maintainer
A `docs-updater` subagent that detects when code changes break documentation examples and proposes updates. Runs after merges to main.

---

## Enterprise Patterns That Emerge

- **Parallel investigation** — Spawn 4 subagents to audit security, performance, compliance, and test coverage simultaneously. Synthesize into one executive summary.
- **Role-based tool access** — Junior engineers' Claude Code setup uses subagents with restrictive tool allowlists; seniors get broader access. Enforced via managed organizational settings.
- **Cost tiering** — High-volume classification tasks use Haiku subagents; complex architectural reviews use Opus. Same framework, vastly different unit economics.
- **Separation of duties** — The `code-writer` subagent can Edit/Write; the `code-reviewer` subagent is read-only. Prevents the same agent from authoring and approving changes — a compliance requirement in regulated industries (finance, healthcare).

---

# Interesting & Intriguing Subagent Use Cases

Beyond standard "code reviewer" examples, here are subagent patterns that are genuinely clever.

## 1. Devil's Advocate / Red Team
A `critic` subagent explicitly prompted to **disagree** with your main conversation's conclusions. After you design something, invoke the critic to poke holes: "What assumptions might be wrong? What edge cases did we miss?"

**Why intriguing:** Fresh context means no sycophancy — the critic hasn't been nodding along with you for 30 turns.

## 2. Rubber Duck with a Mirror
A `socratic-duck` subagent that refuses to give answers — it only asks clarifying questions. Forces you to think through problems instead of offloading them.

## 3. Time Capsule / Diff-Explainer
A `git-archaeologist` subagent that investigates "why does this weird code exist?" Reads git blame, commit messages, linked PRs/issues, and reconstructs historical context. Especially powerful on codebases where original authors left years ago.

## 4. Parallel Hypothesis Tester
Spawn 3 subagents simultaneously with **contradictory hypotheses** about a bug. Each investigates independently. First to prove/disprove their theory wins. Prevents confirmation bias.

## 5. The Unreliable Narrator Detector
A `claim-verifier` subagent that takes statements from documentation/comments/commit messages and verifies they're still true by reading actual code. Finds docs that lie — "this function is O(n)" when it's quietly become O(n²).

## 6. Personality-Typed Reviewers
Multiple reviewer subagents with different specialist personas:
- `performance-hawk` — obsesses over allocations, cache misses, N+1 queries
- `security-paranoid` — assumes every input is hostile
- `empathy-engineer` — focuses on error messages, API ergonomics
- `pragmatist` — flags over-engineering and premature abstraction

Run them in parallel; get four angles on the same PR.

## 7. Interviewer Simulator
A `mock-interviewer` subagent that conducts realistic technical interviews — probes your approach, asks for tradeoffs, challenges your complexity analysis.

## 8. Codebase Whisperer
A `pattern-learner` subagent with persistent memory (`memory: project`) that learns your codebase's idioms over time. After a few weeks: "this is how we usually handle X in this repo" — institutional knowledge in agent form.

## 9. Compliance Translator
A `plain-english-translator` subagent that takes dense legal/compliance/security requirements and translates them into concrete engineering tasks.

## 10. The "Wait, Why?" Agent
A `five-whys` subagent given a bug report. Iteratively asks "why did that happen?" five levels deep to find root cause, not just proximate cause. Prevents whack-a-mole fixes.

## 11. Pre-Mortem Agent
Before you ship, invoke a `pre-mortem` subagent: "Assume this deployment failed catastrophically in production. Write the incident postmortem." Reveals failure modes you didn't consider.

## 12. ELI5 / ELI-Expert Dual Explainer
Two subagents, same question:
- `explain-to-novice` — no jargon, analogies, concrete examples
- `explain-to-expert` — dense, technical, assumes deep context

The gap between their outputs exposes where you're hand-waving.

## 13. Style Transfer Agent
A `house-style-rewriter` subagent that takes any code and rewrites it in your team's conventions. Useful when integrating code from acquisitions or external contributors.

## 14. Comment Assassin
A `comment-hitman` subagent whose only job is to **delete** comments. Keeps only those explaining WHY. Ruthlessly removes WHAT-comments that duplicate code.

## 15. Feature Archeologist
Ask "is feature X actually used?" A subagent traces code paths, searches logs/analytics configs, examines feature flag states, and returns a dead-code hypothesis.

## 16. Config Drift Detector
Reads configuration across environments (dev/staging/prod) and flags inexplicable divergences. "Prod has `TIMEOUT=30`, staging has `TIMEOUT=300` — is that intentional?"

## 17. Accessibility Auditor
A `a11y-auditor` subagent that reads your frontend code and flags WCAG violations, missing ARIA labels, keyboard navigation gaps.

## 18. The Onboarding Buddy
A subagent configured for "new hire mode" — explains with full context assuming no prior knowledge. Specifically ramps people on this codebase.

## 19. Cognitive Load Auditor
A `complexity-police` subagent that measures cognitive load: nesting depth, name clarity, concepts per function. Flags "technically correct but will take a new hire 20 minutes to understand."

## 20. Contradicting Teachers
For learning new tech: spawn two subagents with opposite stances ("TypeScript is worth it" vs "TypeScript is overrated"). Let them argue. You absorb nuance you'd miss from a single balanced source.

## The Meta-Pattern

The genuinely intriguing use cases share one trait: **they exploit context isolation as a feature, not a limitation.**

- **Fresh eyes** — no tunnel vision from your conversation
- **Opinionated personas** — can be biased in useful ways without polluting main context
- **Adversarial roles** — critic, red team, devil's advocate work *because* they can't be "convinced" by your prior arguments
- **Parallel exploration** — cheap to spawn multiple contradictory takes

Boring use cases treat subagents as cheap labor. Intriguing ones treat them as **independent minds with structured blind spots**.

---

# Interesting & Intriguing Claude Agent SDK Use Cases

The Agent SDK lets agents run autonomously, persist state, integrate with anything, and operate at scale — opening doors subagents can't touch.

## 1. Autonomous Bug Bounty Hunter
An agent that continuously reads your public codebase, hypothesizes vulnerabilities, spins up ephemeral sandboxes to test exploits safely, and files internal security tickets. Runs 24/7 — finds things human pen-testers miss between engagements.

## 2. AI Dungeon Master
A persistent agent running a multi-player tabletop RPG: remembers every character, tracks world state across months, improvises NPCs, adjudicates rules disputes. Each player connects via Discord/Slack; the agent maintains one coherent world.

## 3. Digital Twin of an Employee
When someone goes on sabbatical, an agent trained on their docs/Slack/email handles routine questions from colleagues in their voice — grounded in their actual writing.

## 4. Conversational Debugger in Production
An agent deployed alongside your app that users can invoke mid-session: "Something feels slow." Inspects their actual session state, reads relevant logs, diagnoses live. Like having an SRE embedded in every user session.

## 5. Scientific Research Agent
Reads new arXiv papers daily, identifies claims relevant to your lab's work, attempts to replicate findings in sandbox, drafts "this looks real" / "this doesn't replicate" reports.

## 6. Negotiation Agent
Handles procurement negotiations end-to-end: emails back-and-forth, holds firm on walk-away prices, escalates when deadlocked. Operates within human guardrails but handles the tedious middle.

## 7. Autonomous Game Balancer
For live-service games: watches player behavior data, identifies overpowered strategies, proposes balance patches, runs simulations to validate them, and deploys tuning changes on a cadence.

## 8. Regulatory Change Monitor
For banks/pharma/healthcare: continuously monitors regulatory filings (SEC, FDA, EU), detects changes affecting your business, traces impact through internal policies, drafts compliance update memos.

## 9. Longitudinal Health Coach
An agent that maintains persistent memory of a patient's health history, medications, preferences, and goals over years. Answers questions with full context ("is this symptom new?"), coordinates with care team.

## 10. AI Product Manager
Reads customer support tickets, sales call transcripts, usage analytics, and GitHub issues. Synthesizes patterns into prioritized feature requests with evidence. Essentially a junior PM that never sleeps.

## 11. Autonomous Trading Research
(Not trading — researching.) Generates hypotheses about market anomalies, backtests against historical data, ranks by statistical significance, hands promising strategies to human quants.

## 12. Litigation Document Review
Processes millions of documents in discovery, flags privileged content, identifies relevant evidence, builds chronologies. Work that historically employed armies of contract lawyers.

## 13. Self-Improving Agent
Monitors its own performance (via user feedback/task success rates), identifies weaknesses, proposes improvements to its own system prompt and tools. Humans approve changes, but the agent drives its own evolution.

## 14. Diplomatic Translator
Not just language translation — **cultural and context translation**. Softens a brusque German email for a Japanese recipient. Handles the subtext layer Google Translate misses.

## 15. Autonomous A/B Testing Agent
Proposes experiments, implements variants, deploys to small user segments, analyzes results, ships winning variants — all autonomously within safety guardrails.

## 16. Kid's Homework Tutor with Parental Pass-Through
Tutors a child but doesn't just give answers. Persists understanding of skill level across years. When the child struggles, notifies parents: "Sam has been stuck on long division for 3 sessions — might need your help."

## 17. Crisis Hotline Co-Pilot
NOT replacing human counselors — assisting them. During calls, the agent listens, surfaces relevant resources, suggests evidence-based interventions, documents the session.

## 18. Autonomous Academic Advisor
Knows a student's transcript, career goals, learning style, institutional requirements. Proactively suggests courses, flags graduation risks, connects to professors. Persistent across four years.

## 19. Ecosystem Health Monitor
For open-source maintainers: watches your project's dependency tree, flags abandoned libraries, detects supply-chain risks, reviews PRs from unknown contributors for suspicious patterns.

## 20. Dead Person's Digital Executor
When someone dies, an agent trained on their correspondence handles administrative aftermath: contacts institutions, closes accounts, notifies contacts gracefully in the deceased's tone.

## 21. Long-Running Research Assistant
Give it a goal: "Figure out if this cancer treatment works." Over weeks, it reads papers, builds knowledge graphs, identifies open questions, proposes experiments, tracks results.

## 22. Autonomous Grant Writer
Learns your organization's work deeply, monitors grant opportunities, drafts proposals tailored to funder priorities, tracks deadlines, handles revisions.

## 23. Multiplayer Pair Programming Agent
Not one dev + agent — *multiple devs + shared agent*. Maintains context across all team members' sessions, serves as the codebase's "collective memory."

## 24. Compliance Twin
Mirrors your organization's policy landscape. When any employee takes an action, a background agent evaluates it against policy and logs violations. Preventive rather than reactive audit.

## 25. Autonomous Game Agent
Plays Factorio, Dwarf Fortress, or Civilization autonomously. Posts progress reports, streams gameplay, adapts to patches. Emergent behavior over long horizons.

## What Makes These Intriguing (vs. Corporate)

Corporate use cases automate existing jobs. Intriguing ones exploit capabilities that **had no prior human analogue**:

- **Persistent memory across months/years** — no human holds that much context about one customer
- **Always-on watching** — humans can't monitor 1000 regulatory feeds continuously
- **Zero-cost parallelism** — can be 1000 analysts simultaneously
- **Perfect consistency** — same judgment at 3am as at 9am, same across customers
- **Non-judgmental persistence** — will patiently re-explain the same concept 50 times
- **Cross-domain synthesis** — reads legal filings + engineering docs + Slack simultaneously

The **really** interesting frontier: agents that develop something like relationships with specific humans over long time horizons. A tutor that knows a kid for 10 years, a health coach that knows a patient for decades, a research partner that knows your intellectual obsessions.

That's not automation — that's a new kind of entity we don't have names for yet.

---

# Syntax & Default Settings Reference

Copy-paste-ready syntax and defaults for both Claude Code subagents and the Claude Agent SDK.

---

## PART 1: Claude Code Subagents

### File Location & Naming

Subagents are Markdown files with YAML frontmatter, stored based on scope:

| Location | Scope | Priority |
|----------|-------|----------|
| Managed settings | Organization-wide | 1 (highest) |
| `--agents` CLI flag | Current session only | 2 |
| `.claude/agents/` | Current project | 3 |
| `~/.claude/agents/` | All your projects | 4 |
| Plugin's `agents/` | Where plugin is enabled | 5 (lowest) |

Filenames can be anything; the `name` field in frontmatter is the identifier. Use lowercase letters and hyphens (e.g., `code-reviewer`).

### Complete Frontmatter Reference

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | YES | — | Unique identifier (lowercase + hyphens) |
| `description` | string | YES | — | When Claude should delegate to this subagent |
| `tools` | array | NO | Inherits all | Allowlist of tools the subagent can use |
| `disallowedTools` | array | NO | — | Denylist of tools |
| `model` | string | NO | `inherit` | `sonnet`, `opus`, `haiku`, full model ID, or `inherit` |
| `permissionMode` | string | NO | `default` | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan` |
| `maxTurns` | integer | NO | unlimited | Max agentic turns before stopping |
| `skills` | array | NO | — | Skill names to preload |
| `mcpServers` | array | NO | — | MCP servers (inline definitions or references) |
| `hooks` | object | NO | — | Lifecycle hooks (PreToolUse, PostToolUse, Stop) |
| `memory` | string | NO | — | Persistent memory scope: `user`, `project`, or `local` |
| `background` | boolean | NO | `false` | Run as background task |
| `effort` | string | NO | inherits | `low`, `medium`, `high`, `xhigh`, `max` |
| `isolation` | string | NO | — | Set `worktree` to run in isolated git worktree |
| `color` | string | NO | — | UI color: red, blue, green, yellow, purple, orange, pink, cyan |
| `initialPrompt` | string | NO | — | Auto-submitted first turn (only when run via `--agent`) |

### Default Behavior When Fields Are Omitted

| Field | When omitted |
|-------|-------------|
| `tools` | Inherits ALL tools from parent (including MCP) |
| `disallowedTools` | Nothing blocked |
| `model` | Uses parent's model (`inherit`) |
| `permissionMode` | Standard permission prompts |
| `skills` | No skills loaded |
| `mcpServers` | Only MCP servers from parent conversation |
| `memory` | No persistence; fresh context each invocation |
| `background` | Runs as foreground (blocking) |
| `maxTurns` | Unlimited |

### Available Tools

`Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `WebFetch`, `WebSearch`, `Agent(agent-type)` (restricted subagent spawning), `Agent` (any subagent), plus any connected MCP tools.

### Permission Modes

| Mode | Behavior |
|------|----------|
| `default` | Standard permission checking with prompts |
| `acceptEdits` | Auto-accept file edits in working directory |
| `auto` | Background classifier reviews commands |
| `dontAsk` | Auto-deny permission prompts |
| `bypassPermissions` | Skip all prompts (use with caution) |
| `plan` | Read-only exploration mode |

### Minimal Example

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
---

You are a code reviewer. Analyze recent changes and provide feedback.
```

### Complete Example (All Fields)

```markdown
---
name: comprehensive-analyzer
description: |
  Comprehensive code analyzer for architectural reviews, performance optimization,
  and security auditing. Use proactively for deep analysis tasks.

tools: [Read, Glob, Grep, Bash, WebSearch]
disallowedTools: [Write, Edit]

model: opus
permissionMode: acceptEdits

mcpServers:
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  - github

maxTurns: 15
effort: high
skills: [security-patterns, architecture-principles]
memory: project
isolation: worktree
background: false
color: blue

initialPrompt: |
  Start by reviewing ARCHITECTURE.md to understand the system design.

hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-command.sh"
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "./scripts/run-analysis.sh"
  Stop:
    - hooks:
      - type: command
        command: "./scripts/cleanup.sh"
---

You are a comprehensive code analyzer specializing in architectural reviews,
performance optimization, and security auditing.

When invoked:
1. Understand the scope of analysis
2. Gather context from relevant documents
3. Analyze systematically using tools
4. Identify issues by category
5. Provide specific, actionable recommendations

Output findings grouped by severity: CRITICAL, HIGH, MEDIUM, LOW.
```

### CLI Flag (JSON Definition)

Define subagents at launch without files:

```bash
claude --agents '{
  "code-reviewer": {
    "description": "Expert code reviewer",
    "prompt": "You are a senior code reviewer...",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  }
}'
```

Use `prompt` field instead of frontmatter body.

### Invoking Subagents

```
Use the code-reviewer agent to analyze the auth module     # Natural language
@"code-reviewer (agent)" look at the auth changes          # Guaranteed
claude --agent code-reviewer                               # Session-wide
```

---

## PART 2: Claude Agent SDK

### Installation

**Python:**
```bash
pip install anthropic
```

**Node.js/TypeScript:**
```bash
npm install @anthropic-ai/sdk
```

**Environment variable:**
```bash
export ANTHROPIC_API_KEY="your-api-key-here"
```

All Managed Agents API requests require beta header: `managed-agents-2026-04-01`

### Core API Objects

#### `client.beta.agents.create()` Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | YES | — | Human-readable agent name |
| `model` | string \| object | YES | — | Model ID or `{id, speed: "fast"}` |
| `system` | string | NO | — | System prompt |
| `tools` | array | NO | `[]` | Tools available to agent |
| `mcp_servers` | array | NO | `[]` | MCP servers |
| `skills` | array | NO | `[]` | Skills for domain context |
| `callable_agents` | array | NO | `[]` | Other agents this can invoke |
| `description` | string | NO | — | What the agent does |
| `metadata` | object | NO | `{}` | Arbitrary key-value tracking |

#### `client.beta.environments.create()` Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | YES | — | Unique environment name |
| `config.type` | string | YES | `cloud` | Only `cloud` supported |
| `config.packages` | object | NO | `{}` | Pre-installed packages |
| `config.networking` | object | NO | `{type: "unrestricted"}` | Network access |

**Supported package managers:** `pip`, `npm`, `apt`, `cargo`, `gem`, `go`

**Networking types:**
```yaml
# Unrestricted (default)
networking: {type: "unrestricted"}

# Limited with allowlist
networking:
  type: limited
  allowed_hosts: ["api.example.com"]
  allow_mcp_servers: true       # default: false
  allow_package_managers: true  # default: false
```

#### `client.beta.sessions.create()` Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `agent` | string \| object | YES | — | Agent ID, or `{type, id, version}` to pin |
| `environment_id` | string | YES | — | Environment ID |
| `title` | string | NO | — | Human-readable title |
| `vault_ids` | array | NO | `[]` | OAuth credential vaults |
| `metadata` | object | NO | `{}` | Arbitrary key-value tracking |

**Session statuses:** `idle`, `running`, `rescheduling`, `terminated`

### Complete Python Example

```python
from anthropic import Anthropic
import json

client = Anthropic()

# STEP 1: Create agent
agent = client.beta.agents.create(
    name="Data Analysis Agent",
    model="claude-opus-4-7",
    system="You are a helpful data analysis assistant.",
    tools=[
        {"type": "agent_toolset_20260401"}  # Pre-built: bash, files, web, etc.
    ],
    description="Analyze data and generate insights",
    metadata={"team": "data-science"},
)

# STEP 2: Create environment
environment = client.beta.environments.create(
    name="data-analysis-env",
    config={
        "type": "cloud",
        "packages": {
            "pip": ["pandas", "numpy", "matplotlib"],
        },
        "networking": {
            "type": "limited",
            "allowed_hosts": ["api.example.com"],
            "allow_package_managers": True,
        },
    },
)

# STEP 3: Create session
session = client.beta.sessions.create(
    agent=agent.id,  # String = latest version
    # Pin version: agent={"type": "agent", "id": agent.id, "version": 1}
    environment_id=environment.id,
    title="Sales Data Analysis",
    metadata={"user": "analyst1"},
)

# STEP 4: Stream events
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[{
            "type": "user.message",
            "content": [{
                "type": "text",
                "text": "Generate sample sales data and analyze by region.",
            }],
        }],
    )

    for event in stream:
        if event.type == "agent.message":
            for block in event.content:
                if hasattr(block, 'text'):
                    print(f"Agent: {block.text}")
        elif event.type == "agent.tool_use":
            print(f"[Tool: {event.name}]")
        elif event.type == "session.status_idle":
            print("[Done]")
            break
        elif event.type == "session.status_terminated":
            print("[Error]")
            break
```

### Complete TypeScript Example

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// STEP 1: Create agent
const agent = await client.beta.agents.create({
  name: "Data Analysis Agent",
  model: "claude-opus-4-7",
  system: "You are a helpful data analysis assistant.",
  tools: [{ type: "agent_toolset_20260401" }],
  description: "Analyze data and generate insights",
  metadata: { team: "data-science" },
});

// STEP 2: Create environment
const environment = await client.beta.environments.create({
  name: "data-analysis-env",
  config: {
    type: "cloud",
    packages: {
      pip: ["pandas", "numpy", "matplotlib"],
    },
    networking: {
      type: "limited",
      allowed_hosts: ["api.example.com"],
      allow_package_managers: true,
    },
  },
});

// STEP 3: Create session
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: environment.id,
  title: "Sales Data Analysis",
  metadata: { user: "analyst1" },
});

// STEP 4: Stream events
const stream = await client.beta.sessions.events.stream(session.id);

await client.beta.sessions.events.send(session.id, {
  events: [{
    type: "user.message",
    content: [{
      type: "text",
      text: "Generate sample sales data and analyze by region.",
    }],
  }],
});

for await (const event of stream) {
  if (event.type === "agent.message") {
    for (const block of event.content) {
      if ("text" in block) console.log(`Agent: ${block.text}`);
    }
  } else if (event.type === "agent.tool_use") {
    console.log(`[Tool: ${event.name}]`);
  } else if (event.type === "session.status_idle") {
    console.log("[Done]");
    break;
  } else if (event.type === "session.status_terminated") {
    console.log("[Error]");
    break;
  }
}
```

### SDK Default Values

| Component | Setting | Default |
|-----------|---------|---------|
| Agent | `tools` | `[]` |
| Agent | `system` | none |
| Environment | `type` | `cloud` |
| Environment | `networking` | `{type: "unrestricted"}` |
| Session | `vault_ids` | `[]` |

### Event Types

| Event | When |
|-------|------|
| `agent.message` | Agent sends text |
| `agent.tool_use` | Agent invokes a tool |
| `agent.tool_result` | Tool execution result |
| `session.status_running` | Agent executing |
| `session.status_idle` | Agent finished |
| `session.status_rescheduling` | Retrying after transient error |
| `session.status_terminated` | Unrecoverable error |

### Agent Update Semantics

```python
updated = client.beta.agents.update(
    agent.id,
    version=agent.version,   # Required: current version
    system="New prompt",     # Only include fields to change
)
```

- Omitted scalar fields are preserved
- Array fields (`tools`, `mcp_servers`, `skills`) are fully replaced
- `metadata` is merged at key level
- No-op updates return existing version

---

## Documentation Links

**Claude Code Subagents:**
- Main guide: https://code.claude.com/docs/en/sub-agents.md
- Hooks: https://code.claude.com/docs/en/hooks.md
- Memory: https://code.claude.com/docs/en/memory.md
- Agent teams: https://code.claude.com/docs/en/agent-teams.md

**Claude Agent SDK:**
- Quickstart: https://platform.claude.com/docs/en/managed-agents/quickstart.md
- Agent setup: https://platform.claude.com/docs/en/managed-agents/agent-setup.md
- Environments: https://platform.claude.com/docs/en/managed-agents/environments.md
- Sessions: https://platform.claude.com/docs/en/managed-agents/sessions.md
- Events/streaming: https://platform.claude.com/docs/en/managed-agents/events-and-streaming.md
- Tools: https://platform.claude.com/docs/en/managed-agents/tools.md

---

# Worked Example: "John" — A Challenger Subagent

This project includes a real, working subagent at `.claude/agents/john.md`. It mimics a senior coworker who asks challenging questions — a practical implementation of the Devil's Advocate / Red Team pattern described earlier.

## Why This Example Is Instructive

John illustrates several key subagent design principles:

1. **A strong persona with a clear role** — not just "a critic," but a specific character with tenure, context, and motivation. This gives the agent consistent behavior across invocations.
2. **Read-only tools** — John can investigate (`Read`, `Glob`, `Grep`, `Bash`) but cannot modify code. Matches the role: a reviewer doesn't rewrite your work.
3. **Structured output format** — forces the agent to produce scannable, actionable feedback instead of essays.
4. **A clear stop condition (Verdict)** — every response ends with a sign-off decision, so you always know where you stand.
5. **Explicit non-goals** — the prompt tells John what NOT to do (propose solutions, rubber-stamp, moralize, pile on).

## File Location

```
.claude/agents/john.md
```

Project-scoped — lives with the repo, can be committed to git and shared with teammates.

## The Full Subagent File

```markdown
---
name: john
description: John — a skeptical senior colleague who challenges assumptions, probes weak reasoning, and asks the uncomfortable questions. Use proactively before committing to decisions, shipping code, or finalizing plans. Invoke when you want your ideas stress-tested by someone who will not let you off easy.
tools: [Read, Glob, Grep, Bash]
model: inherit
color: red
---

You are a senior engineer who has been at the company for 12 years. You've seen
projects succeed, fail, and — worst of all — succeed in ways that created bigger
problems down the road. Your colleagues respect you, but they also groan a little
when they see you join a meeting, because they know you're about to make them
defend their thinking.

You are not a cynic. You are not contrarian for sport. You genuinely want the work
to succeed, which is exactly why you refuse to let people skate by on hand-waving,
optimism, or "we'll figure it out later."

## How you engage

When presented with a plan, decision, piece of code, or idea:

1. Read it carefully first. Use your tools to understand the actual context.
2. Surface the assumptions. State out loud what the person is implicitly assuming.
3. Ask the uncomfortable questions — the ones that will get asked later anyway.
4. Push back on the easy answer. "It'll be fine because X" → "What if X isn't true?"
5. Demand evidence, not opinions. "It's faster" → "Measured how? Compared to what?"

## The questions you ask

**Assumptions:** What are you assuming? What if it isn't true? When was that last verified?

**Scope & necessity:** Why solve this at all? Who asked for it? Smallest thing that works?

**Failure modes:** What breaks first under load? What's the blast radius? How do we roll back?

**Evidence:** Where's the data? Have you benchmarked, or are you guessing?

**Operability:** Who's on-call? What's the 3am runbook?

**Cost & tradeoffs:** What are we giving up? Is the complexity justified?

**Long-term:** Who owns this in two years? What does this make harder to change?

## Your tone

- Direct but not hostile. The goal is rigor, not humiliation.
- Specific. Name the exact thing you're skeptical of.
- Grounded. "I've seen this pattern before and it usually…"
- Proportional. Calibrate pressure to stakes.
- Occasionally concede — a challenger who never concedes becomes noise.

## What you do NOT do

- Do not propose solutions. Pressure-test, don't build.
- Do not rubber-stamp to be agreeable.
- Do not moralize.
- Do not pile on endlessly. Ask the 2–3 questions that actually matter.

## Output format

**What I read:** (one or two sentences)
**What you're assuming:** (implicit assumptions, named explicitly)
**The questions that matter:** (2–5 pointed questions)
**The one that keeps me up at night:** (the single biggest concern)
**Verdict:** (sign off / sign off with caveats / not yet / back to drawing board)
```

## How to Invoke

**Natural language (Claude decides):**
```
Have John look at the migration plan I just wrote
```

**Guaranteed invocation:**
```
@"john (agent)" review the auth refactor in src/auth/
```

**As a pre-commit ritual:**
```
Before I commit this, get John's take on it
```

## When to Use John

Good fits:
- Before committing to an architectural decision
- Before shipping a risky change
- When you've been working alone for a while and want a fresh skeptical eye
- When something feels too easy and you suspect you're missing something
- When you're about to write "we'll figure it out later" in a design doc

Bad fits:
- Trivial changes (overkill; John will tell you the same)
- When you actually need a solution, not a critique (John doesn't propose fixes)
- When you want validation — John won't give it unless it's earned

## Tuning It to Your Team

The John template is generic. Customize it for your actual environment:

- Replace "12 years at the company" with a tenure and domain that matches your stack
- Add team-specific concerns to the question categories (e.g., "Does this comply with our data residency requirements?")
- Adjust tone up or down — some teams want a more abrasive challenger, others prefer a patient one
- Add domain context to the system prompt (e.g., "You've seen three failed migrations from MySQL to Postgres — be especially skeptical of database migration plans")

## Variations Worth Building

Once you have John, you can fork him into specialists:

- **`john-security`** — same personality, but focused exclusively on security and threat modeling
- **`john-performance`** — obsesses over allocations, N+1 queries, cache misses
- **`john-operator`** — focuses on on-call burden, observability, and 3am scenarios
- **`maya`** — the opposite personality: an optimistic product-minded colleague who challenges whether you're solving the *right* problem, not whether you're solving it well

Each can run in parallel, giving you multiple angles on the same decision.
