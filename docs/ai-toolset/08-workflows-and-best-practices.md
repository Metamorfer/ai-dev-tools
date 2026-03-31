# 08 — Workflows and Best Practices

> **End-to-end worked examples, team sharing patterns, security configuration, performance tuning, and a troubleshooting reference.**

---

## Table of Contents

1. [End-to-End Workflows](#1-end-to-end-workflows)
2. [Daily Development Workflow](#2-daily-development-workflow)
3. [Team Sharing Patterns](#3-team-sharing-patterns)
4. [Security Best Practices](#4-security-best-practices)
5. [Performance and Context Optimization](#5-performance-and-context-optimization)
6. [Prompt Engineering for Developers](#6-prompt-engineering-for-developers)
7. [Troubleshooting Reference](#7-troubleshooting-reference)
8. [Server Update and Maintenance](#8-server-update-and-maintenance)
9. [Quick Reference Card](#9-quick-reference-card)

---

## 1. End-to-End Workflows

### Workflow 1: From Ticket to Merged PR

This is the complete lifecycle of a feature using the full AI toolset.

```
┌───────────────────────────────────────────────────────────────┐
│                FEATURE DEVELOPMENT LIFECYCLE                   │
│                                                                │
│  1. PLAN          2. IMPLEMENT      3. TEST       4. REVIEW    │
│  ───────────      ────────────      ──────        ────────     │
│  Read ticket  →  Generate code  →  Write tests → Review PR    │
│  Check memory    Use filesystem    Run suite      Post comments│
│  Consult arch    Run linters        Fix failures  Check security│
│  Write ADR if    Commit changes     Coverage report Approve/Reject│
│  needed                                                        │
└───────────────────────────────────────────────────────────────┘
```

**Step 1 — Planning (Architecture Consultant mode)**

```
User: We need to add a PDF invoice generation feature. 
      Customers should be able to download invoices for past orders.
      
      Check our architecture memory, think through the design, 
      and tell me where this feature belongs and what the implementation 
      plan should be.
```

AI uses: `memory (read_graph)` + `sequential-thinking` + `filesystem (directory_tree)`  
Output: Implementation plan respecting existing architecture, potential ADR if new patterns are introduced

**Step 2 — Implementation (Dev Tools mode)**

```
User: Implement the InvoiceService class based on the plan you just outlined.
      The service should generate a PDF from an Order model using the 
      barryvdh/laravel-dompdf package.
      
      First check if the package is installed, install it if not, 
      then write the service, a controller endpoint, and a Blade template.
```

AI uses: `desktop-commander (execute_command)` + `filesystem (read/write)` + `git (git_status)`

**Step 3 — Testing (Testing Assistant mode)**

```
User: Now write tests for the InvoiceService.
      Cover: successful PDF generation, handling of orders with no items, 
      handling of orders that don't belong to the authenticated user.
      Run the tests and fix any failures.
```

AI uses: `filesystem (read/write)` + `desktop-commander (execute_command)`

**Step 4 — Code Review (Code Review mode)**

```
User: I've pushed the changes to feature/pdf-invoices. 
      Review PR #94 against the main branch.
      Pay special attention to security (file path handling, auth checks) 
      and check if we need to update the architecture memory.
```

AI uses: `github (get_pr, diff, create_review)` + `memory (add_observations)` + `filesystem (read_file)`

---

### Workflow 2: Bug Investigation and Fix

```
Step 1 — Reproduce
──────────────────
User: Users are reporting that order totals are wrong for orders 
      with promo codes applied. Investigate.

AI:   [git_log("src/Services/", since="2 weeks ago")]
      → Found: PromoCodeService modified 3 days ago
      
      [git_diff("main...HEAD", "src/Services/PromoCodeService.php")]
      → Found: discount calculation changed from pre-tax to post-tax

      [execute_command("./vendor/bin/phpunit tests/Feature/Order/OrderTotalTest.php")]
      → 2 tests fail with wrong totals

Step 2 — Fix
──────────────
      [read_file("src/Services/PromoCodeService.php")]
      [edit_file → fixes the calculation order]

Step 3 — Verify
────────────────
      [execute_command("./vendor/bin/phpunit")]
      → All 152 tests pass ✅

Step 4 — Document
──────────────────
      [git_add + git_commit("fix: restore pre-tax promo code calculation")]
      [memory: add_observation to PromoCodeService entity: 
               "Discounts apply to pre-tax subtotal, not final total"]
```

---

### Workflow 3: Architecture Health Check (Monthly)

```
User: Do a monthly architecture health check:
      1. Find any violations of our layering rules (domain importing framework code)
      2. Identify services that have grown too large (> 300 lines)
      3. Check for any undocumented services (no PHPDoc on class or methods)
      4. Generate a health report and save it to docs/architecture/health-YYYY-MM.md

AI:
  [read_graph] → retrieve architectural rules from memory
  
  Check 1: Violations
  [search_files("src/Domain/", "*.php")]
  [For each file: grep for "use Illuminate", "use Laravel"]
  → Found 2 violations in Domain layer
  
  Check 2: Large files
  [directory_tree("src/Services/")]
  [get_file_info for each .php file → check line count]
  → Found 3 services over 300 lines (candidates for splitting)
  
  Check 3: Missing docs
  [search_files("src/Services/", "*.php")]
  [For each: read and check for /** @package */ and method docs]
  → Found 5 undocumented methods
  
  [write_file("docs/architecture/health-2025-03.md", report)]
  [add_observations to memory: "March 2025 health check: 2 violations found"]
```

---

## 2. Daily Development Workflow

### Morning Standup Preparation

```
User: Give me a summary of everything that changed in the codebase yesterday. 
      What should I know before starting today?

AI:   [git_log(since="1 day ago", all_authors=true)]
      [For commits with > 5 files: git_show to summarize]
      [memory: read any relevant context]
      
      Yesterday's changes:
      - @dev1: Added payment webhook handling (3 commits)
        → Key change: new WebhookController + signature verification
      - @dev2: Refactored UserRepository (1 commit)  
        → Switched from raw queries to Eloquent scopes
      
      Impact on your work:
      - If you're working on payments, coordinate with @dev1
      - UserRepository API changed — check if your branch uses it
```

### End-of-Day Commit Review

```
User: Review my staged changes before I commit. 
      Check for any obvious issues, missing tests, or things I forgot.

AI:   [git_diff_staged]
      [read related test files]
      
      Your staged changes look good overall. However:
      ⚠️ ProductService.php: new method calculateBulkDiscount() has no test
      ⚠️ Two TODO comments left in PaymentController.php (lines 45, 67)
      ✅ All modified existing tests still pass (ran phpunit)
      ✅ No obvious security issues
      
      Ready to commit once TODOs are addressed?
```

---

## 3. Team Sharing Patterns

### 3.1 Project-Level Configuration (Committed to Repo)

The safest sharing pattern is to commit a **template** config without secrets. Both VS Code and PhpStorm Copilot read `.vscode/mcp.json` from the project root — one file, both IDEs.

**`.vscode/mcp.json`** (commit this):
```json
{
  "servers": {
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
      "args": ["mcp-server-git", "--repository", "C:\\Projects\\my-project"]
    },
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    },
    "desktop-commander": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@wonderwhy-er/desktop-commander"]
    }
  }
}
```

**`.env.mcp.example`** (commit this):
```
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_your_token_here
BRAVE_API_KEY=BSA_your_key_here
```

**`.env.mcp`** (gitignored, each dev fills in locally):
```
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_myactualtoken
BRAVE_API_KEY=BSA_myactualkey
```

Add to `.gitignore`:
```
.env.mcp
.mcp/memory.jsonl
```

> Each developer sets these values in their PowerShell profile (`$PROFILE`) so they are available as environment variables. The `${env:VAR}` substitution in `.vscode/mcp.json` then resolves them at startup without any secrets ever touching the file on disk.

### 3.2 Onboarding a New Developer

Add to your project's `CONTRIBUTING.md`:

```markdown
## AI Development Toolset Setup

This project uses MCP-powered AI assistance via **GitHub Copilot Chat for Business**.
Setup time: ~10 minutes.

### Prerequisites
- Node.js 20+ ([nodejs.org](https://nodejs.org))
- Python 3.11+ ([python.org](https://python.org))
- uv: `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`
- **VS Code** with the GitHub Copilot + GitHub Copilot Chat extensions  
  _or_  
  **PhpStorm** with the GitHub Copilot plugin
- A GitHub account with a **GitHub Copilot for Business** seat assigned

### Setup Steps

1. Set your tokens in PowerShell profile (`$PROFILE`):
   ```powershell
   $env:GITHUB_PERSONAL_ACCESS_TOKEN = "ghp_yourtoken"
   $env:BRAVE_API_KEY                 = "BSA_yourkey"   # optional
   ```
   Restart your IDE after setting these.

2. Open the project — `.vscode/mcp.json` is already committed and will be
   detected automatically by both VS Code and PhpStorm Copilot.

3. Verify MCP servers are active:
   - **VS Code:** Open Copilot Chat (`Ctrl+Alt+I`) → switch to **Agent** mode
     → click 🔧 "Select tools..." → servers should appear
   - **PhpStorm:** Open Copilot Chat tool window → select **Agent** mode
     → check the MCP tools indicator at the bottom of the panel

4. Test: In Agent mode, type:
   ```
   List the top-level directories in this project.
   ```
   The AI should call the filesystem tool and return real results.

5. Optional — Architecture memory bootstrap:
   ```
   Read the architecture memory from .mcp/memory.jsonl and
   summarize what you know about this project.
   ```
```

### 3.3 Shared Architecture Memory

Commit the architecture memory file to allow all team members to benefit from the accumulated knowledge:

1. Store memory at `.mcp/architecture-memory.jsonl`
2. Commit it to the repository
3. The AI reads the shared context in every session
4. When the AI makes a new architectural discovery, ask it to persist to memory
5. Commit the updated memory file as part of any significant architecture change

```bash
# After an architecture session
git add .mcp/architecture-memory.jsonl
git commit -m "chore: update architecture memory after ADR-009"
```

---

## 4. Security Best Practices

### 4.1 Principle of Least Privilege

| What | Good | Bad |
|------|------|-----|
| Filesystem access | Only `C:\Projects\my-project` | `C:\` or `C:\Users` |
| GitHub token scopes | Read + PR comments only | Full admin/write to all repos |
| Command execution | Allowlisted commands only | No restrictions |
| Memory file | Project-specific path | System-wide location |

### 4.2 Token Rotation

Treat GitHub PATs like passwords:
- Set expiration to 90 days maximum
- Rotate immediately if a token is accidentally committed
- Use different tokens for different environments (dev, CI/CD)
- Audit token usage in GitHub Settings → Security log

### 4.3 Sensitive Data in the Codebase

Train the AI to respect sensitive data:

```
System prompt addition:
"Never output the contents of .env files, config files containing 
passwords, or any file containing API keys, tokens, or credentials — 
even if explicitly asked. Summarize that sensitive data exists, but 
do not reproduce it."
```

### 4.4 CI/CD Isolation

Never use your personal MCP setup in CI/CD pipelines. CI should use dedicated service accounts with minimal scopes, not developer PATs.

### 4.5 Audit What the Agent Does

Most AI clients show tool call history in the conversation. Review it periodically, especially when:
- Starting to use a new agent capability
- Running the agent with a new developer's credentials
- The agent did something unexpected

---

## 5. Performance and Context Optimization

### 5.1 Context Window Management

The LLM's context window fills up during long agent sessions. Signs of context overflow:
- AI starts "forgetting" earlier findings in the session
- Responses become less coherent
- Tool calls start repeating unnecessarily

**Mitigation strategies:**

```
# Reset with summary
User: Summarize everything you've learned and done in this session, 
      then we'll start a fresh conversation.

# Store key findings to memory before ending a session
User: Store your findings about the payment module's test gaps 
      in the architecture memory before we end this session.
```

### 5.2 Target Tool Calls

Less is more. Instead of reading entire directories, be specific:

```
❌ Slow: "Read all files in src/ and find services with no tests"
✅ Fast: "Search for PHP files in src/Services/ that have no corresponding file in tests/Unit/Services/"
```

### 5.3 Server Startup Time

`npx` downloads packages on first run (can take 10-30 seconds per server). Options to speed this up:

```powershell
# Pre-install all MCP servers globally
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @modelcontextprotocol/server-github
npm install -g @modelcontextprotocol/server-memory
npm install -g @modelcontextprotocol/server-sequential-thinking
npm install -g @wonderwhy-er/desktop-commander

# Then use the global command instead of npx in your config:
"command": "mcp-server-filesystem"
# instead of:
"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem"]
```

---

## 6. Prompt Engineering for Developers

### 6.1 The 5 Elements of a Good Agent Prompt

Every effective agent task prompt should contain:

```
1. CONTEXT    — What situation is this?
2. TASK       — What specifically should be done?
3. CONSTRAINTS— What rules must be respected?
4. STYLE      — What format/patterns to follow?
5. VERIFY     — How to confirm success?
```

**Example (weak):**
```
"Add tests for the auth module"
```

**Example (strong):**
```
"[CONTEXT] The auth module (src/Auth/) was refactored yesterday and 
 some tests may be outdated.
 
 [TASK] Review all test files in tests/Feature/Auth/ and tests/Unit/Auth/. 
 For any test that is failing or testing behavior that no longer exists, 
 update or remove it. Then check for any new methods in the auth module 
 that don't have test coverage and write tests for them.
 
 [CONSTRAINTS] Follow the RefreshDatabase pattern used in other feature tests.
 Use the existing UserFactory. Never use real external API calls.
 
 [STYLE] Match the test naming style of the existing AuthTest.php files.
 
 [VERIFY] Run ./vendor/bin/phpunit tests/Feature/Auth/ tests/Unit/Auth/ 
 at the end and confirm all tests pass."
```

### 6.2 Effective Phrases for Common Tasks

| Goal | Effective Phrasing |
|------|-------------------|
| Force file reading | "Before answering, read [file]. Do not rely on your training data." |
| Preserve style | "Read 3 existing files in the same directory and match their style exactly." |
| Prevent hallucination | "Only use information you find in the actual files. If you are not sure, say so." |
| Force verification | "Run the tests after implementing. Do not present your work until they pass." |
| Request reasoning | "Use sequential thinking to reason through the tradeoffs before recommending." |
| Update memory | "After completing this task, update the architecture memory with any new findings." |

### 6.3 Slice the Task

Long tasks fail or go off-rails. Break them down:

```
❌ "Refactor the entire payment module to use hexagonal architecture"

✅ Step 1: "Analyze the current PaymentService and identify all external 
            dependencies (Stripe, DB, etc.)"
   Step 2: "Define the port interfaces that should abstract these dependencies"
   Step 3: "Create the port interfaces as PHP interfaces in src/Domain/Payment/Ports/"
   Step 4: "Implement the first adapter: StripePaymentAdapter"
   Step 5: "Update PaymentService to depend on the interface, not the adapter"
   Step 6: "Write tests for the new adapter and updated service"
```

---

## 7. Troubleshooting Reference

### Server Won't Start

```powershell
# Test the server command manually in your terminal
npx -y @modelcontextprotocol/server-filesystem C:\Projects\my-project

# If this errors: read the error and fix the path/package
# Common errors:
# - "Cannot find module" → package not found, check spelling
# - "ENOENT" → path doesn't exist, check the directory path
# - "permission denied" → run PowerShell as Admin or fix folder permissions
```

### Server Starts but AI Doesn't Use Tools

1. Verify servers appear in the MCP tools list (🔧 icon in Copilot Chat)
2. **Make sure you are in Agent mode** — MCP tools are not available in "Ask" or "Edit" mode
3. Make your request a **task** ("list files in src/"), not a **question** ("what files are in src/?")
4. Check the tool call log (expandable rows in the chat) — is the server listed?

### VS Code Copilot Doesn't Show MCP Servers

1. Ensure `.vscode/mcp.json` is in the **workspace root** (same folder as you opened with `File → Open Folder`)
2. Confirm the JSON is valid — a syntax error silently prevents all servers from loading
3. Check the Output panel: `View → Output` → select **"GitHub Copilot"** from the dropdown for error messages
4. Toggle the server off/on via 🔧 "Select tools..." in the Copilot Chat panel

### PhpStorm Copilot Doesn't Show MCP Servers

1. Update the GitHub Copilot plugin: **Settings → Plugins → GitHub Copilot → Update**
2. Restart PhpStorm after updating: **File → Invalidate Caches → Restart**
3. If `.vscode/mcp.json` isn't being read, add servers manually:  
   **Settings → Tools → GitHub Copilot → Model Context Protocol (MCP) → +**
4. Check the IDE log: **Help → Show Log in Explorer** → filter for `MCP` or `Copilot`

### Tools Return Empty or Wrong Results

```powershell
# Use MCP Inspector to test tools directly
npx @modelcontextprotocol/inspector npx -y @modelcontextprotocol/server-filesystem C:\Projects\my-project

# In the browser UI at localhost:5173:
# - Click "list_directory" tool
# - Enter: {"path": "C:\\Projects\\my-project"}
# - Check the raw response
```

### `uvx` Not Found

```powershell
# Install uv
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# Add to PATH if needed
$env:PATH += ";$env:USERPROFILE\.local\bin"

# Verify
uvx --version
```


### GitHub MCP Returns 401 Unauthorized

```powershell
# Test your token directly
$headers = @{ Authorization = "Bearer ghp_yourtoken" }
Invoke-RestMethod -Uri "https://api.github.com/user" -Headers $headers

# If this fails: the token is invalid or expired
# Regenerate at: github.com/settings/tokens
```

### Memory Server Loses Data Between Sessions

The memory file path in your config must be consistent. Check:
```json
"--memory-path", "C:\\Projects\\my-project\\.mcp\\memory.jsonl"
```
- Does the `.mcp/` directory exist? Create it: `mkdir C:\Projects\my-project\.mcp`
- Is the path identical across all sessions/machines?
- Is the file accidentally gitignored when you committed it?

### Agent Loops Excessively Without Finishing

If the agent keeps calling tools in circles:
1. **Stop the agent** (Escape or Stop button in your client)
2. Add more constraints to the prompt: "Complete this in at most 10 tool calls"
3. Break the task into smaller, more specific sub-tasks
4. Check if the agent is stuck waiting for output from a long-running command — use `Ctrl+C` in the terminal that Desktop Commander is running in

---

## 8. Server Update and Maintenance

### Checking for Updates

```powershell
# Check which version of a package is currently installed vs latest
npm show @modelcontextprotocol/server-filesystem version      # latest available
npm list -g @modelcontextprotocol/server-filesystem           # globally installed version

# Update all globally installed MCP servers
npm update -g @modelcontextprotocol/server-filesystem
npm update -g @modelcontextprotocol/server-github
npm update -g @modelcontextprotocol/server-memory
```

### When to Update

- When you see a new server feature mentioned in release notes
- When a security vulnerability is announced for an MCP server package
- When the server stops working correctly (often fixed in a newer version)

**Do not blindly update all packages** — test that servers still work after major version bumps.

### Pinning Versions (for Team Stability)

To ensure all team members use the same server version:

```json
{
  "servers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem@1.2.0",
        "C:\\Projects\\my-project"
      ]
    }
  }
}
```

---

## 9. Quick Reference Card

Print this or save it as a desktop bookmark:

```
╔══════════════════════════════════════════════════════════════════╗
║         MCP AGENT — QUICK REFERENCE  (GitHub Copilot)           ║
╠══════════════════════════════════════════════════════════════════╣
║  CONFIG FILE (shared — works in both IDEs)                       ║
║  .vscode/mcp.json  in your project root                         ║
║                                                                  ║
║  VS Code:    Ctrl+Alt+I → Agent mode → 🔧 Select tools          ║
║  PhpStorm:   View → Tool Windows → Copilot Chat → Agent mode    ║
╠══════════════════════════════════════════════════════════════════╣
║  KEY SERVERS                                                     ║
║  Filesystem:  npx -y @modelcontextprotocol/server-filesystem     ║
║  Git:         uvx mcp-server-git --repository <path>             ║
║  GitHub:      npx -y @modelcontextprotocol/server-github         ║
║  Terminal:    npx -y @wonderwhy-er/desktop-commander             ║
║  Memory:      npx -y @modelcontextprotocol/server-memory         ║
║  Thinking:    npx -y @modelcontextprotocol/server-sequential-... ║
║  Search:      npx -y @modelcontextprotocol/server-brave-search   ║
╠══════════════════════════════════════════════════════════════════╣
║  DEBUGGING                                                       ║
║  Inspector:  npx @modelcontextprotocol/inspector <cmd> <args>    ║
╠══════════════════════════════════════════════════════════════════╣
║  GOLDEN RULES                                                    ║
║  ✅ Always use Agent mode (not Ask / Edit) for file/cmd tasks   ║
║  ✅ Restrict filesystem to project dir only                      ║
║  ✅ Allowlist commands in Desktop Commander                      ║
║  ✅ Use ${env:VAR} — never hardcode tokens in mcp.json           ║
║  ✅ Ask AI to verify its work (run tests, check output)          ║
║  ✅ Store important findings to memory before ending a session   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

**Prev:** [07 — AI Agents ←](./07-ai-agents.md)  
**Back to start:** [README →](./README.md)

