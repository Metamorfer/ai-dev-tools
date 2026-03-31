# 03 — Development Tools Servers

> **Configure filesystem access, Git integration, web search, and command execution — the foundational layer of your AI development toolset.**

---

## Table of Contents

1. [Overview](#1-overview)
2. [Filesystem Server](#2-filesystem-server)
3. [Git Server](#3-git-server)
4. [Command Execution Server (Desktop Commander)](#4-command-execution-server-desktop-commander)
5. [Web Search Server (Brave Search)](#5-web-search-server-brave-search)
6. [Complete Combined Configuration](#6-complete-combined-configuration)
7. [Example Interactions](#7-example-interactions)

---

## 1. Overview

Development tools servers form the **foundation** of your AI toolset. Before any specialized capability (code review, test generation, architecture advice) can work, the AI needs access to the most basic things:

| Server | What It Provides |
|--------|----------------|
| **Filesystem** | Read/write/list/search files in your project |
| **Git** | Query history, diffs, blame, branches, status |
| **Command Execution** | Run shell commands, npm scripts, test runners, build tools |
| **Web Search** | Look up documentation, StackOverflow, npm packages |

These four servers together give your AI agent the equivalent capabilities of a junior developer who can open files, check git history, run commands, and Google things.

> ⚠️ **Security note:** These servers can read, write, and execute things on your machine. See [Section 6 of 08-workflows-and-best-practices.md](./08-workflows-and-best-practices.md) for security configuration. Always restrict filesystem access to your project directory only.

---

## 2. Filesystem Server

**Package:** `@modelcontextprotocol/server-filesystem`  
**Runtime:** Node.js (via `npx`)  
**GitHub:** [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)

### What It Does

Provides the AI with direct, controlled access to your local filesystem within a set of allowed directories. The AI can:

- Read file contents
- List directory contents
- Search for files by name or content
- Create, update, and delete files
- Move and copy files

### Available Tools

| Tool | Description |
|------|-------------|
| `read_file` | Read the complete contents of a file |
| `read_multiple_files` | Read multiple files in one request (efficient) |
| `write_file` | Create or overwrite a file with new content |
| `edit_file` | Apply targeted edits (search & replace) to a file |
| `create_directory` | Create a new directory |
| `list_directory` | List files and subdirectories |
| `directory_tree` | Get a recursive tree of a directory |
| `move_file` | Move or rename a file/directory |
| `search_files` | Search for files by name (glob pattern) |
| `get_file_info` | Get metadata: size, dates, permissions |

### Configuration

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
    }
  }
}
```

**Multiple allowed directories** (add each path as a separate argument):

```json
{
  "servers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Projects\\my-project",
        "C:\\Projects\\shared-libs",
        "C:\\Projects\\docs"
      ]
    }
  }
}
```

> The server will **refuse** any request to access paths outside the listed directories. This is your primary security boundary.

### Windows Path Notes

On Windows, use double backslashes in JSON strings:
```json
"C:\\Projects\\my-project"
```

Or use forward slashes (also works on Windows):
```json
"C:/Projects/my-project"
```

### Usage Example

Once configured, you can ask:

```
User: Look at the src/Services directory and summarize what each service class is responsible for.
```

The AI will:
1. Call `list_directory("src/Services")`
2. Call `read_multiple_files([...list of .php files...])`
3. Analyze the code and produce a summary

---

## 3. Git Server

**Package:** `mcp-server-git`  
**Runtime:** Python (via `uvx`)  
**GitHub:** [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/git)

### What It Does

Provides read-only access to your Git repository's history, diffs, branches, and blame information. Useful for:

- Understanding what changed in recent commits
- Reviewing commit history before a PR
- Finding who last modified a file and why
- Comparing branches

### Available Tools

| Tool | Description |
|------|-------------|
| `git_log` | Show commit history (with author, date, message) |
| `git_diff` | Show diff between commits, branches, or working tree |
| `git_diff_staged` | Show diff of staged (indexed) changes |
| `git_diff_unstaged` | Show diff of unstaged working tree changes |
| `git_status` | Show working tree status |
| `git_show` | Show a specific commit's content |
| `git_blame` | Show which commit last modified each line of a file |
| `git_log_file` | Show commit history for a specific file |
| `git_create_branch` | Create a new branch |
| `git_checkout` | Switch to a branch |
| `git_commit` | Create a commit |
| `git_add` | Stage files |

### Configuration

```json
{
  "servers": {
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

### Multiple Repositories

Run a separate server instance per repository:

```json
{
  "servers": {
    "git-backend": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "C:\\Projects\\backend"]
    },
    "git-frontend": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "C:\\Projects\\frontend"]
    }
  }
}
```

### Usage Examples

```
User: Show me the last 10 commits on the main branch with their messages.
```
→ Calls `git_log` with `max_count=10`

```
User: What changed in the AuthService.php file compared to the main branch?
```
→ Calls `git_diff` comparing current branch vs `main`, filtered to `src/Auth/AuthService.php`

```
User: Who wrote the payment processing logic and when? Find the relevant lines in PaymentService.php.
```
→ Calls `git_blame` on `src/Services/PaymentService.php`

---

## 4. Command Execution Server (Desktop Commander)

**Package:** `@wonderwhy-er/desktop-commander`  
**Runtime:** Node.js (via `npx`)  
**GitHub:** [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP)

### What It Does

Desktop Commander gives the AI the ability to **execute shell commands** on your machine. This is the most powerful — and the most sensitive — server in the toolset. With it, the AI can:

- Run test suites (`php artisan test`, `npm run test`)
- Execute build commands (`npm run build`, `composer install`)
- Run linters and static analysis tools (`phpcs`, `phpstan`, `eslint`)
- Read command output and act on it (fix failing tests, resolve lint errors)
- Execute any CLI tool in your project

### Available Tools

| Tool | Description |
|------|-------------|
| `execute_command` | Run a shell command and get its stdout/stderr |
| `read_output` | Stream the output of a long-running process |
| `list_processes` | List running processes |
| `kill_process` | Terminate a process by PID |
| `read_file` | Read a file (also available via filesystem server) |
| `write_file` | Write a file (also available via filesystem server) |
| `list_directory` | List a directory |

### Configuration

```json
{
  "servers": {
    "desktop-commander": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@wonderwhy-er/desktop-commander"]
    }
  }
}
```

### First-Time Setup

On the first run, Desktop Commander may ask you to install it permanently:

```powershell
# You can also install it globally to avoid the -y prompt delay
npm install -g @wonderwhy-er/desktop-commander
```

Then change the config to use the global install:

```json
{
  "servers": {
    "desktop-commander": {
      "command": "desktop-commander"
    }
  }
}
```

### Restricting Allowed Commands (Security)

Desktop Commander supports an allowed-commands configuration. Create a config file at `%APPDATA%\desktop-commander\config.json`:

```json
{
  "allowedCommands": [
    "php",
    "composer",
    "npm",
    "npx",
    "git",
    "phpunit",
    "phpstan",
    "phpcs"
  ],
  "blockedCommands": [
    "rm -rf",
    "format",
    "del /f",
    "powershell -EncodedCommand"
  ],
  "workingDirectory": "C:\\Projects\\my-project"
}
```

> ⚠️ **Always configure `allowedCommands`** in team environments. Without restrictions, the AI could run any command your user account can run.

### Usage Examples

```
User: Run the PHPUnit tests and show me any failures.
```
→ Calls `execute_command("php artisan test --stop-on-failure")`

```
User: Run phpstan on the src directory at level 6 and fix any type errors you find.
```
→ Calls `execute_command("./vendor/bin/phpstan analyse src --level=6")`  
→ Reads the output, identifies errors  
→ Calls filesystem tools to fix the errors  
→ Runs phpstan again to verify the fix

```
User: Install the new dependency and check if tests still pass.
```
→ `execute_command("composer require vendor/package")`  
→ `execute_command("php artisan test")`

---

## 5. Web Search Server (Brave Search)

**Package:** `@modelcontextprotocol/server-brave-search`  
**Runtime:** Node.js (via `npx`)  
**Requires:** Brave Search API key (free tier available at [brave.com/search/api](https://brave.com/search/api/))

### What It Does

Allows the AI to search the web for documentation, examples, error messages, package information, and anything else that requires up-to-date knowledge. Especially useful when:

- Looking up a library's API that the LLM may not know (too recent or obscure)
- Searching for solutions to specific error messages
- Finding the latest version of a package
- Looking up PHP/JavaScript best practices

### Available Tools

| Tool | Description |
|------|-------------|
| `brave_web_search` | Perform a web search, returns top results with URLs and snippets |
| `brave_local_search` | Search for local businesses/places (rarely used in dev) |

### Getting an API Key

1. Visit [brave.com/search/api](https://brave.com/search/api/)
2. Sign up for the free plan (2,000 queries/month — more than enough for development use)
3. Copy your API key from the dashboard

### Configuration

```json
{
  "servers": {
    "brave-search": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "${env:BRAVE_API_KEY}"
      }
    }
  }
}
```

### Usage Examples

```
User: I'm getting "Class 'App\Services\PaymentGateway' not found" — how do I fix this in Laravel?
```
→ Calls `brave_web_search("Laravel Class not found error PSR-4 autoload fix")`

```
User: What is the latest stable version of league/flysystem and what changed in v3?
```
→ Calls `brave_web_search("league/flysystem v3 changelog latest version")`

---

## 6. Complete Combined Configuration

Here is a production-ready configuration with all four servers enabled, suitable for committing to your project repository as `.vscode/mcp.json` to be shared across VS Code and PhpStorm.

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
      "args": [
        "mcp-server-git",
        "--repository",
        "C:\\Projects\\my-project"
      ]
    },

    "desktop-commander": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@wonderwhy-er/desktop-commander"]
    },

    "brave-search": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "${env:BRAVE_API_KEY}"
      }
    }

  }
}
```

> **Environment variable substitution:** Use `${env:VARIABLE_NAME}` syntax — both VS Code Copilot and PhpStorm Copilot resolve values from your shell environment at startup. This keeps all secrets out of the committed file.

### Storing Secrets Safely on Windows

Add to your PowerShell profile (`$PROFILE`):

```powershell
# PowerShell profile: C:\Users\<you>\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
$env:BRAVE_API_KEY    = "BSA_your_api_key_here"
$env:GITHUB_TOKEN     = "ghp_your_token_here"
```


---

## 7. Example Interactions

### Interaction 1: Understanding an Unfamiliar Codebase

```
User: I just joined this project. Give me a quick tour of the src/ directory 
      structure and explain what each top-level module does.

AI:   [calls list_directory("src/")]
      → Controllers/, Models/, Services/, Repositories/, Events/, Listeners/, ...

      [calls directory_tree("src/")]
      → full recursive tree

      [calls read_multiple_files(["src/Controllers/README.md", ...])]
      
      Here's an overview of the project structure:
      
      **Controllers/** — HTTP layer, handles incoming requests...
      **Services/** — Business logic layer...
      (etc.)
```

### Interaction 2: Debug a Failing Test

```
User: The UserRegistrationTest is failing. Find out why and fix it.

AI:   [calls execute_command("./vendor/bin/phpunit tests/Feature/UserRegistrationTest.php --verbose")]
      → Output: "Expected status 201, got 422. ValidationException: email already taken"

      [calls git_diff_unstaged]
      → Found: recent change to UserController added duplicate email check

      [calls read_file("src/Controllers/UserController.php")]
      → Found the bug: validation rule uses 'unique:users' but test reuses the same email

      [calls read_file("tests/Feature/UserRegistrationTest.php")]
      → Confirmed: test setUp() doesn't clear the users table

      [calls edit_file("tests/Feature/UserRegistrationTest.php", ...)]
      → Added: uses RefreshDatabase trait

      [calls execute_command("./vendor/bin/phpunit tests/Feature/UserRegistrationTest.php")]
      → Tests: 3 passed ✅

      Fixed. The test was missing the `RefreshDatabase` trait, so the user 
      created in a previous test run persisted and caused a unique email 
      validation failure. Added the trait to the test class.
```

### Interaction 3: Investigate Recent Changes

```
User: What has changed in the payment module in the last week?

AI:   [calls git_log with since="1 week ago", path="src/Payment/")]
      → 4 commits found

      [calls git_show for each commit]
      → Summarizes: added Stripe webhook handling, fixed refund logic, 
        updated PaymentIntent status mapping

      Here's what changed in the payment module over the last 7 days:
      1. Added Stripe webhook signature verification (commit abc123)
      2. Fixed refund amount calculation bug for partial refunds (commit def456)
      ...
```

---

**Next:** [04 — Code Review Server →](./04-code-review-server.md)  
**Prev:** [02 — Environment Setup ←](./02-environment-setup.md)

