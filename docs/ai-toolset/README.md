# 🤖 AI Development Toolset — MCP Servers & AI Agents

> A comprehensive guide for setting up a professional AI-assisted development workflow using the **Model Context Protocol (MCP)** and multi-server AI Agents.

---

## Purpose

This documentation set explains how to build an AI development toolset that assists the team across the entire software development lifecycle — from architecture decisions and code review, through test generation, to running commands and managing files — all powered by AI Agents orchestrating a collection of MCP servers.

The goal is not just to use AI for chat. It is to give the AI **real tools** — access to your filesystem, git history, GitHub, test runners, and more — so it can take meaningful, context-aware actions in your project.

---

## Who Should Read This

- Developers who want to understand how MCP works and why it matters
- Team leads setting up AI tooling for a development team
- Engineers who want to automate code review, testing, or architecture documentation
- Anyone using **GitHub Copilot Chat for Business** in VS Code or PhpStorm who wants to extend it with real project tools

---

## Document Index

| # | File | What You'll Learn |
|---|------|-------------------|
| 1 | [01-mcp-fundamentals.md](./01-mcp-fundamentals.md) | What MCP is, its architecture, primitives, and how requests flow |
| 2 | [02-environment-setup.md](./02-environment-setup.md) | Prerequisites, client configuration, and a "Hello World" MCP server |
| 3 | [03-development-tools-servers.md](./03-development-tools-servers.md) | Filesystem, Git, and command-execution servers with full configs |
| 4 | [04-code-review-server.md](./04-code-review-server.md) | GitHub MCP server, code review system prompts, PR analysis workflows |
| 5 | [05-architecture-consultant.md](./05-architecture-consultant.md) | Memory + Sequential Thinking servers as a persistent architecture advisor |
| 6 | [06-testing-assistant.md](./06-testing-assistant.md) | Generating PHPUnit (backend) and Playwright/Vitest (frontend) tests |
| 7 | [07-ai-agents.md](./07-ai-agents.md) | What agents are, how to compose multiple servers, safety guardrails |
| 8 | [08-workflows-and-best-practices.md](./08-workflows-and-best-practices.md) | End-to-end worked examples, security, team sharing, troubleshooting |

---

## Quick-Start Checklist

Before diving into the individual guides, use this checklist to get your environment ready:

```
[ ] Node.js 20+ installed  (node --version)
[ ] Python 3.11+ installed  (python --version)
[ ] npx available           (npx --version)
[ ] uvx available           (pip install uv  →  uvx --version)
[ ] Git installed            (git --version)
[ ] An MCP-capable AI client installed (see 02-environment-setup.md)
[ ] A GitHub Personal Access Token (for code review workflows)
```

---

## Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                        AI CLIENT (Host)                          │
│      VS Code + GitHub Copilot  /  PhpStorm + GitHub Copilot     │
│                  (GitHub Copilot Chat for Business)              │
│                                                                   │
│   ┌──────────────────────────────────────────────────────────┐   │
│   │                      AI AGENT LOOP                       │   │
│   │  User Prompt → LLM → Decide Tool Call → Execute → Loop  │   │
│   └──────────────────┬───────────────────────────────────────┘   │
└─────────────────────-│───────────────────────────────────────────┘
                        │  MCP Protocol (stdio / SSE / HTTP)
          ┌─────────────┼──────────────────────────┐
          ▼             ▼                            ▼
   ┌─────────────┐ ┌──────────────┐      ┌──────────────────────┐
   │  Filesystem  │ │  Git/GitHub  │      │  Command Execution   │
   │   Server     │ │   Server     │  ... │      Server          │
   └─────────────┘ └──────────────┘      └──────────────────────┘
          │             │                            │
          ▼             ▼                            ▼
   ┌─────────────────────────────────────────────────────────┐
   │              YOUR PROJECT & INFRASTRUCTURE               │
   │   Source Code  │  Git History  │  CI/CD  │  Databases    │
   └─────────────────────────────────────────────────────────┘
```

---

## Recommended Reading Order

1. Start with **[01-mcp-fundamentals.md](./01-mcp-fundamentals.md)** to understand the "why" and "how"
2. Follow **[02-environment-setup.md](./02-environment-setup.md)** to get your system ready
3. Enable servers one at a time starting from **[03-development-tools-servers.md](./03-development-tools-servers.md)**
4. Read the specialized server guides (04–06) for your specific use cases
5. Read **[07-ai-agents.md](./07-ai-agents.md)** once you have a few servers running
6. Use **[08-workflows-and-best-practices.md](./08-workflows-and-best-practices.md)** as a daily reference

---

## Technology Stack Used in This Guide

| Component | Technology |
|-----------|-----------|
| Protocol | Model Context Protocol (MCP) v1.x |
| Server runtime | Node.js (for JS servers), Python (for Python servers) |
| Package runner | `npx` (Node), `uvx` (Python uv) |
| Primary AI tool | **GitHub Copilot Chat for Business** |
| Primary IDEs | **VS Code** and **JetBrains PhpStorm** |
| MCP config file | `.vscode/mcp.json` (shared — works in both IDEs) |
| Backend test framework | PHPUnit |
| Frontend test framework | Playwright (E2E), Vitest (unit) |
| Version control | Git + GitHub |

