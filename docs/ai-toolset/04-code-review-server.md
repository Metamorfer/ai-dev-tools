# 04 — Code Review Server

> **Set up GitHub MCP integration and configure an AI-powered code review agent that checks PRs for correctness, security, style, and architectural consistency.**

---

## Table of Contents

1. [Overview](#1-overview)
2. [GitHub MCP Server Setup](#2-github-mcp-server-setup)
3. [Creating a GitHub Personal Access Token](#3-creating-a-github-personal-access-token)
4. [Full Configuration](#4-full-configuration)
5. [Code Review System Prompt](#5-code-review-system-prompt)
6. [Code Review Workflows](#6-code-review-workflows)
7. [Custom Code Review Checklist Prompt](#7-custom-code-review-checklist-prompt)
8. [GitLab Alternative](#8-gitlab-alternative)
9. [Example Review Sessions](#9-example-review-sessions)

---

## 1. Overview

A code review AI agent combines three capabilities:

```
┌─────────────────────────────────────────────────────────┐
│                  Code Review Agent                       │
│                                                          │
│  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐  │
│  │ GitHub Server │  │  Filesystem   │  │  Git Server │  │
│  │               │  │    Server     │  │             │  │
│  │ - List PRs    │  │ - Read src    │  │ - git diff  │  │
│  │ - Get PR diff │  │ - Read tests  │  │ - git log   │  │
│  │ - Post review │  │ - Read config │  │ - git blame │  │
│  │ - Add comments│  │               │  │             │  │
│  └───────────────┘  └───────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────────┘
```

The AI reviews code by:
1. **Fetching the PR diff** from GitHub
2. **Reading the full source files** (for broader context beyond the diff)
3. **Checking git history** (to understand intent and past patterns)
4. **Posting structured feedback** directly as GitHub PR review comments

---

## 2. GitHub MCP Server Setup

**Package:** `@modelcontextprotocol/server-github`  
**Runtime:** Node.js (via `npx`)  
**GitHub:** [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/github)  
**Requires:** GitHub Personal Access Token

### Available Tools

| Tool | Description |
|------|-------------|
| `get_me` | Get the authenticated user's profile |
| `list_repositories` | List repositories for the authenticated user or an org |
| `get_repository` | Get details about a specific repository |
| `list_issues` | List issues with filtering options |
| `get_issue` | Get a specific issue |
| `create_issue` | Create a new issue |
| `list_pull_requests` | List pull requests for a repository |
| `get_pull_request` | Get a specific PR with full details |
| `get_pull_request_diff` | Get the diff/patch for a PR |
| `list_pull_request_files` | List files changed in a PR |
| `create_pull_request_review` | Post a formal review (approve/request changes/comment) |
| `add_pull_request_review_comment` | Add an inline comment on a specific line |
| `list_commits` | List commits for a branch/repo |
| `get_commit` | Get details of a specific commit |
| `get_file_contents` | Read a file from any branch/commit |
| `push_files` | Push one or more files to a branch |
| `create_branch` | Create a new branch |
| `search_code` | Search code across repositories |
| `search_issues` | Search issues and PRs |

---

## 3. Creating a GitHub Personal Access Token

The GitHub MCP server needs a **Personal Access Token (PAT)** to authenticate. The required scopes depend on what you need:

### Fine-Grained Token (Recommended)

1. Go to [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)
2. Under **Repository access**, select **Only select repositories** → choose your project repos
3. Under **Permissions**, grant:

| Permission | Access | Why |
|-----------|--------|-----|
| Contents | Read | Read file contents |
| Pull requests | Read & Write | Read PRs, post reviews |
| Issues | Read & Write | Read issues, create comments |
| Metadata | Read | Required for all fine-grained tokens |

4. Set an expiration (90 days is reasonable; rotate regularly)
5. Copy the token — you won't see it again

### Classic Token (Simpler but Broader)

1. Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
2. Select scopes: `repo` (full repo access)
3. Copy the token

> **Security best practice:** Use fine-grained tokens scoped to specific repos whenever possible. Never commit tokens to your repository.

---

## 4. Full Configuration

Save as `.vscode/mcp.json` in your project root. Both VS Code and PhpStorm Copilot will pick it up automatically.

```json
{
  "servers": {

    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    },

    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Projects\\my-project"
      ]
    },

    "git": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "mcp-server-git",
        "--repository",
        "C:\\Projects\\my-project"
      ]
    }

  }
}
```

> Store `GITHUB_PERSONAL_ACCESS_TOKEN` in your PowerShell profile and reference it via `${env:GITHUB_PERSONAL_ACCESS_TOKEN}` — never put the raw token value in a committed file.

---

## 5. Code Review System Prompt

A system prompt defines the AI's behavior and review standards. Configure this in your AI client's "custom instructions" or "system prompt" setting, or prefix it to your review requests.

### Recommended System Prompt

```
You are a senior software engineer performing a thorough code review.

Your review must cover the following dimensions, in order:

1. CORRECTNESS
   - Does the code do what it claims to do?
   - Are there logical errors, off-by-one errors, or incorrect assumptions?
   - Are edge cases handled (null values, empty arrays, negative numbers)?

2. SECURITY
   - Is user input properly validated and sanitized?
   - Are there SQL injection, XSS, or CSRF vulnerabilities?
   - Are secrets or credentials exposed in code or logs?
   - Are authorization checks present and correct?
   - Are file paths validated to prevent directory traversal?

3. PERFORMANCE
   - Are there N+1 query problems?
   - Are expensive operations inside loops?
   - Could database queries benefit from indexes or eager loading?

4. MAINTAINABILITY
   - Is the code readable and self-documenting?
   - Are names (variables, functions, classes) clear and accurate?
   - Is there code duplication that should be extracted?
   - Are functions and classes small enough to test independently?

5. TEST COVERAGE
   - Are the changes accompanied by tests?
   - Do tests cover happy paths, edge cases, and error paths?
   - Are existing tests sufficient to catch regressions?

6. ARCHITECTURE
   - Does the change follow the existing architectural patterns?
   - Does it respect the layer boundaries (Controller → Service → Repository)?
   - Are dependencies flowing in the right direction?

Format your review as follows:
- Start with a one-paragraph SUMMARY of the overall quality
- List CRITICAL issues (must fix before merge)
- List WARNINGS (should fix, could merge with discussion)
- List SUGGESTIONS (optional improvements, nice-to-haves)
- End with a VERDICT: APPROVE / REQUEST_CHANGES / NEEDS_DISCUSSION

For each issue, include: the file name, line number (if applicable), 
a clear explanation of the problem, and a concrete suggestion for improvement.
```

---

## 6. Code Review Workflows

### Workflow A: Review an Entire Pull Request

```
User: Review pull request #47 in the owner/repository repo. 
      Check for correctness, security issues, and test coverage.
```

**What the AI does:**

```
1. get_pull_request(owner, repo, 47)
   → Title: "Add Stripe payment integration"
   → Author: dev-name, Branch: feature/stripe-payments → main
   → Files changed: 12

2. list_pull_request_files(owner, repo, 47)
   → src/Services/StripeService.php (new)
   → src/Controllers/PaymentController.php (modified)
   → tests/Feature/PaymentTest.php (new)
   → config/services.php (modified)
   → ...

3. get_pull_request_diff(owner, repo, 47)
   → Full unified diff of all changes

4. get_file_contents("src/Services/StripeService.php", branch="feature/stripe-payments")
   → Full file context (not just the diff)

5. get_file_contents("tests/Feature/PaymentTest.php", ...)
   → Inspect test coverage

6. [AI analyzes everything and produces structured review]

7. create_pull_request_review(owner, repo, 47, 
     body="...", 
     event="REQUEST_CHANGES",
     comments=[{path, line, body}, ...])
   → Review posted to GitHub
```

### Workflow B: Quick Security Scan

```
User: Scan the last 5 merged PRs in owner/repository for any security issues 
      that might have slipped through.
```

### Workflow C: Review Before Committing (Local)

For reviewing local changes before they reach GitHub:

```
User: Review my staged changes. Focus on any potential bugs or missing error handling.
```

The AI will use the **Git server** instead of GitHub:
1. `git_diff_staged` — gets staged changes
2. `read_file` — reads full file context
3. Produces review output (no GitHub posting since the changes aren't on GitHub yet)

### Workflow D: Enforce a Specific Coding Standard

```
User: Review PR #52. Specifically check that:
      - All public methods have PHPDoc blocks
      - No direct database queries in Controllers (must go through Services)
      - All new endpoints have corresponding Feature tests
```

---

## 7. Custom Code Review Checklist Prompt

MCP **Prompts** (pre-built parameterized templates) let you invoke a review workflow with a single slash command. Here's how to add a review prompt to a custom MCP server:

```javascript
// In your custom MCP server (see 02-environment-setup.md for setup)

server.prompt(
  "review-pr",
  "Perform a full code review on a GitHub pull request",
  {
    pr_number: z.string().describe("The PR number to review"),
    owner: z.string().describe("Repository owner (GitHub username or org)"),
    repo: z.string().describe("Repository name"),
    focus: z.enum(["all", "security", "performance", "tests", "style"])
             .optional()
             .describe("Review focus area, defaults to 'all'"),
  },
  async ({ pr_number, owner, repo, focus = "all" }) => {
    const focusInstructions = {
      all: "Cover correctness, security, performance, maintainability, and tests.",
      security: "Focus exclusively on security vulnerabilities: injection, auth, secrets exposure.",
      performance: "Focus on N+1 queries, unnecessary loops, and caching opportunities.",
      tests: "Focus on test coverage gaps, test quality, and missing edge case tests.",
      style: "Focus on naming, readability, PHPDoc, and coding standards compliance.",
    };

    return {
      messages: [
        {
          role: "user",
          content: {
            type: "text",
            text: `Please review pull request #${pr_number} in ${owner}/${repo}.

${focusInstructions[focus]}

Start by fetching the PR details and diff, then read the full source files for context. 
Post your review as a formal GitHub PR review using create_pull_request_review.`,
          },
        },
      ],
    };
  }
);
```

**Usage in the AI client:**
```
/review-pr pr_number=47 owner=myorg repo=backend-api focus=security
```

---

## 8. GitLab Alternative

If your team uses GitLab instead of GitHub, the community MCP server to use is:

**Package:** `@zereight/mcp-gitlab`  
**Alternative:** `gitlab-mcp-server`

```json
{
  "servers": {
    "gitlab": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@zereight/mcp-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "${env:GITLAB_PERSONAL_ACCESS_TOKEN}",
        "GITLAB_API_URL": "https://gitlab.com/api/v4"
      }
    }
  }
}
```

For self-hosted GitLab:
```json
"GITLAB_API_URL": "https://gitlab.yourcompany.com/api/v4"
```

The available tools are similar to the GitHub server: list MRs, get MR diffs, post reviews, read files, etc.

---

## 9. Example Review Sessions

### Example 1: Security Issue Found

```
User: Review PR #23 — it adds a file upload endpoint.

AI:   [fetches PR, reads PaymentController.php diff]

      ## Code Review: PR #23 — File Upload Endpoint
      
      ### Summary
      The PR adds a file upload feature with basic validation, but contains a 
      critical security vulnerability in the file type validation logic.
      
      ### 🔴 CRITICAL
      
      **File:** src/Controllers/FileUploadController.php, line 34
      
      The file type is validated using the file extension from the client-supplied 
      filename, not from the actual file MIME type:
      
      ```php
      // ❌ Vulnerable: attacker can rename malware.php to malware.jpg
      $extension = $request->file('upload')->getClientOriginalExtension();
      if (!in_array($extension, ['jpg', 'png', 'pdf'])) { ... }
      ```
      
      **Fix:** Use MIME type detection from file contents:
      
      ```php
      // ✅ Safe: checks actual file contents, not client-supplied name
      $mimeType = $request->file('upload')->getMimeType();
      if (!in_array($mimeType, ['image/jpeg', 'image/png', 'application/pdf'])) { ... }
      ```
      
      ### 🟡 WARNING
      
      **File:** src/Controllers/FileUploadController.php, line 41
      Files are stored with their original name, risking collisions and 
      potential path traversal. Use `Storage::putFile()` which generates 
      a unique name automatically.
      
      ### ✅ VERDICT: REQUEST_CHANGES

      [Posts review to GitHub via create_pull_request_review]
```

### Example 2: Test Coverage Gap

```
User: Review PR #31 in myorg/backend. Check if it has adequate test coverage.

AI:   [reads PR diff and test files]

      ## Code Review: PR #31
      
      ### Summary
      The business logic is clean and well-structured. However, the new 
      PromoCodeService has zero test coverage for its most complex paths.
      
      ### 🔴 CRITICAL (Tests)
      
      **Missing tests for:**
      - `applyPromoCode()` when the promo code is expired
      - `applyPromoCode()` when the promo code has reached its usage limit
      - `applyPromoCode()` with a case-insensitive code match (the code 
         lowercases input — is that intentional and tested?)
      
      The happy path is tested but none of the 4 failure branches are covered.
      
      ### VERDICT: REQUEST_CHANGES
```

---

**Next:** [05 — Architecture Consultant →](./05-architecture-consultant.md)  
**Prev:** [03 — Development Tools Servers ←](./03-development-tools-servers.md)

