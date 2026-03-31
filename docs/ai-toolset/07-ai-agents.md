# 07 — AI Agents

> **Understand the difference between a simple AI chat and a true AI agent, learn how to compose multiple MCP servers into a powerful agent, and configure safety guardrails.**

---

## Table of Contents

1. [What is an AI Agent?](#1-what-is-an-ai-agent)
2. [The Agent Loop in Detail](#2-the-agent-loop-in-detail)
3. [Single Tool Call vs. Multi-Step Agent](#3-single-tool-call-vs-multi-step-agent)
4. [Composing Multiple MCP Servers](#4-composing-multiple-mcp-servers)
5. [Complete Multi-Server Agent Configuration](#5-complete-multi-server-agent-configuration)
6. [Agent Modes in Popular Clients](#6-agent-modes-in-popular-clients)
7. [Context Management and Memory](#7-context-management-and-memory)
8. [Safety and Guardrails](#8-safety-and-guardrails)
9. [Building Your Own Agent with MCP SDK](#9-building-your-own-agent-with-mcp-sdk)
10. [When to Use Agents vs. Chat](#10-when-to-use-agents-vs-chat)

---

## 1. What is an AI Agent?

An **AI agent** is a system where an LLM is given:
1. A **goal** (from the user)
2. A set of **tools** (MCP servers)
3. The ability to **iterate** — take an action, observe the result, and decide what to do next

The LLM keeps reasoning and calling tools until it has achieved the goal or determines it cannot.

**The key difference from regular AI chat:**

| Aspect | Regular Chat | AI Agent |
|--------|-------------|---------|
| Tool calls | Zero or one per message | Many — decides dynamically |
| Iteration | None — one response | Loops until task complete |
| Initiative | Reactive (answers questions) | Proactive (plans and executes) |
| Memory | Only within the conversation | Can persist to memory servers |
| Side effects | None | Can write files, run commands, post to GitHub |

### A useful mental model

Think of a regular AI assistant as a **very knowledgeable consultant on a phone call** — they can answer your questions brilliantly, but they can't touch your keyboard. 

An **AI agent** is a **fully autonomous team member** who can open your project, run commands, check the test suite, push changes, and report back — all while you watch or step away.

---

## 2. The Agent Loop in Detail

```
┌─────────────────────────────────────────────────────────────────┐
│                        AGENT LOOP                                │
│                                                                   │
│   ┌──────────────┐                                               │
│   │  User Goal   │                                               │
│   └──────┬───────┘                                               │
│          │                                                        │
│          ▼                                                        │
│   ┌──────────────────────────────────────┐                       │
│   │  LLM Thinks:                         │                       │
│   │  "What do I know? What do I need?    │                       │
│   │   Which tool should I call next?"    │                       │
│   └──────────────┬───────────────────────┘                       │
│                  │                                                │
│          ┌───────▼────────┐                                      │
│          │  Call Tool?    │──── NO ──► Generate final answer     │
│          └───────┬────────┘           (task complete)            │
│                  │ YES                                            │
│                  ▼                                                │
│   ┌──────────────────────────────────────┐                       │
│   │  Execute Tool via MCP                │                       │
│   │  (filesystem, git, github, terminal) │                       │
│   └──────────────┬───────────────────────┘                       │
│                  │                                                │
│                  ▼                                                │
│   ┌──────────────────────────────────────┐                       │
│   │  Observe Result                      │                       │
│   │  Add to context window               │                       │
│   └──────────────┬───────────────────────┘                       │
│                  │                                                │
│                  └──────────────────► (loop back to LLM Thinks)  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### The Loop Has a Maximum Depth

Most agent implementations have a configurable maximum number of tool calls per turn. GitHub Copilot's agent mode enforces a safety limit to prevent runaway loops — if the limit is reached, it reports back with what it has accomplished so far and asks how to proceed.

---

## 3. Single Tool Call vs. Multi-Step Agent

### Single Tool Call (simple chat with tools)

```
User: What does the AuthService class do?

LLM:  [calls read_file("src/Services/AuthService.php")]
      [receives file content]
      "The AuthService handles user authentication. It provides three 
       methods: authenticate(), logout(), and refreshToken()."
      ─── DONE (1 tool call) ───
```

### Multi-Step Agent Task

```
User: The login endpoint is returning 500 errors in production. 
      Find the bug and fix it.

LLM:  [Thought 1] I need to understand the current state.
      [calls git_log("src/Auth/", max_count=10)]
      → Found: AuthService was modified 2 hours ago

      [Thought 2] What changed?
      [calls git_show("abc1234")]
      → Diff: password_hash() call changed to use bcrypt directly

      [Thought 3] What does the current code look like?
      [calls read_file("src/Auth/AuthService.php")]
      → Found: bug — missing argument to password_verify()

      [Thought 4] Are there tests that should have caught this?
      [calls execute_command("./vendor/bin/phpunit tests/Feature/AuthTest.php")]
      → Tests PASS — but they mock the auth service!

      [Thought 5] Fix the bug
      [calls edit_file("src/Auth/AuthService.php", ...)]

      [Thought 6] Verify the fix
      [calls execute_command("./vendor/bin/phpunit --filter=AuthTest")]
      → All tests pass ✅

      [Thought 7] Run broader test suite
      [calls execute_command("./vendor/bin/phpunit")]
      → 150 tests pass, no regressions ✅

      "Found and fixed the bug. The password verification call in 
       AuthService.php was missing the second argument. Also found 
       that the test suite mocks the auth service — recommend adding 
       an integration test that hits the real password verification."
      ─── DONE (7 tool calls) ───
```

---

## 4. Composing Multiple MCP Servers

The power of MCP is that the AI has access to **all registered servers simultaneously** and can use any combination of their tools within the same agent loop.

### Tool Availability by Server

```
Agent with all dev servers configured:

filesystem:           read_file, write_file, edit_file, list_directory,
                      search_files, directory_tree, move_file

git:                  git_log, git_diff, git_blame, git_status,
                      git_show, git_commit, git_add, git_checkout

github:               get_pull_request, list_pull_requests, 
                      create_pull_request_review, add_review_comment,
                      get_file_contents, search_code

desktop-commander:    execute_command, read_output, list_processes

memory:               create_entities, add_observations, search_nodes,
                      read_graph, open_nodes

sequential-thinking:  sequentialthinking

brave-search:         brave_web_search
```

### Cross-Server Tool Chaining Example

```
User: Look at PR #89, run the tests against its branch, and post a review 
      summarizing the results.

Step 1 [github]      get_pull_request(89)
                     → branch: feature/invoice-pdf

Step 2 [git]         git_checkout("feature/invoice-pdf")

Step 3 [desktop]     execute_command("./vendor/bin/phpunit")
                     → 2 failures in InvoiceTest

Step 4 [filesystem]  read_file("tests/Feature/InvoiceTest.php")
Step 5 [filesystem]  read_file("src/Services/InvoiceService.php")
                     → Identified root cause of failures

Step 6 [github]      create_pull_request_review(89,
                       event="REQUEST_CHANGES",
                       body="Test suite fails with 2 errors: ...")
```

This single user request spanned **4 different MCP servers** in a coordinated chain.

---

## 5. Complete Multi-Server Agent Configuration

This is the full production configuration combining all servers from this guide. Save as `.vscode/mcp.json` in your project root — both VS Code Copilot and PhpStorm Copilot read this file automatically.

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
    },

    "memory": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory",
        "--memory-path",
        "C:\\Projects\\my-project\\.mcp\\memory.jsonl"
      ]
    },

    "sequential-thinking": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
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

### Profile-Based Configurations

Don't run all servers simultaneously if you don't need them — it increases startup time and context noise. Consider maintaining multiple configuration profiles and swapping `.vscode/mcp.json` as needed:

**`mcp.dev.json`** — Daily coding (filesystem + git + terminal):
```json
{
  "servers": {
    "filesystem": { "type": "stdio", "...": "..." },
    "git": { "type": "stdio", "...": "..." },
    "desktop-commander": { "type": "stdio", "...": "..." }
  }
}
```

**`mcp.review.json`** — PR review sessions (adds GitHub):
```json
{
  "servers": {
    "filesystem": { "type": "stdio", "...": "..." },
    "git": { "type": "stdio", "...": "..." },
    "github": { "type": "stdio", "...": "..." }
  }
}
```

**`mcp.arch.json`** — Architecture sessions (memory + thinking):
```json
{
  "servers": {
    "filesystem": { "type": "stdio", "...": "..." },
    "memory": { "type": "stdio", "...": "..." },
    "sequential-thinking": { "type": "stdio", "...": "..." }
  }
}
```

Copy the profile you need into `.vscode/mcp.json` before your session, or maintain a single file and comment out unused servers.

---

## 6. Agent Modes in GitHub Copilot

### 6.1 VS Code — GitHub Copilot Chat Agent Mode

The Copilot Chat panel in VS Code has three modes. Only **Agent** enables MCP tool calls and multi-step reasoning:

| Mode | What it does | MCP Tools |
|------|-------------|-----------|
| **Ask** | Pure LLM chat — answers questions from training data | ❌ None |
| **Edit** | Applies inline code edits to open files | ❌ None |
| **Agent** | Full autonomous loop — reads/writes files, runs commands, calls any MCP tool | ✅ Full access |

**Switching to Agent mode:**

1. Open Copilot Chat: `Ctrl+Alt+I`
2. Click the mode selector at the top of the chat input (shows "Ask" by default)
3. Select **"Agent"**
4. Click the **🔧 "Select tools..."** icon to see and toggle individual MCP servers

```
┌─────────────────────────────────────────────────────┐
│  GitHub Copilot Chat                            ✕   │
├─────────────────────────────────────────────────────┤
│  Mode: [Ask ▾]  →  switch to [Agent ▾]              │
├─────────────────────────────────────────────────────┤
│                                                      │
│  (conversation area)                                 │
│                                                      │
├─────────────────────────────────────────────────────┤
│  🔧 7 tools  |  Type a message...          [Send]   │
└─────────────────────────────────────────────────────┘
```

**To encourage tool use over trained knowledge:**  
Phrase requests as concrete **tasks** rather than open-ended **questions**:

```
❌ "What tests exist for the payment module?"
   → Copilot may answer from its training data, not your actual files

✅ "List all test files in tests/ that relate to payment."
   → Forces a real filesystem tool call against your project
```

**Approving tool calls:**  
By default, Copilot Agent asks for confirmation before each MCP tool call. You can choose:
- **"Continue"** — approve this one call
- **"Always allow for this session"** — skip confirmations for this tool
- **"Stop"** — halt the agent

This approval flow is your safety net for destructive operations (file writes, command execution).

---

### 6.2 PhpStorm — GitHub Copilot Chat Agent Mode

The GitHub Copilot Chat panel in PhpStorm also supports an Agent mode with MCP integration.

**Opening the panel:**
- Menu: **View → Tool Windows → GitHub Copilot Chat**
- Or click the Copilot icon in the right-side tool window bar

**Switching to Agent mode:**

1. Open the Copilot Chat tool window
2. Find the mode selector in the chat input area (top of the input or the icon row)
3. Select **"Agent"** mode
4. Verify the MCP tools indicator shows your configured servers

```
┌─────────────────────────────────────────────────────┐
│  Copilot Chat                                        │
├─────────────────────────────────────────────────────┤
│  [Agent ▾]  |  🔧 MCP: 5 tools active               │
├─────────────────────────────────────────────────────┤
│                                                      │
│  (conversation area)                                 │
│                                                      │
├─────────────────────────────────────────────────────┤
│  Type a message...                         [Send ▶] │
└─────────────────────────────────────────────────────┘
```

**Copilot Chat context in PhpStorm:**  
PhpStorm enriches the agent context automatically with:
- Currently open file and selection
- Project structure (module/package layout)
- Active run configurations

Use `#file:filename.php` in your message to explicitly attach a file to the context, or `#selection` to reference highlighted code.

---

### 6.3 Shared Behaviour Across Both IDEs

Both VS Code and PhpStorm implementations of GitHub Copilot Agent mode share the same underlying model and the same MCP config file (`.vscode/mcp.json`). Their agent behaviour is consistent:

- The same tool calls will be made for the same prompts
- Tool results are injected into the same conversation context
- Both enforce tool-call approval before executing
- Both surface tool-call logs inline in the chat (expandable rows showing input/output)

The primary differences are cosmetic — panel layout, keyboard shortcuts, and how project context is automatically attached.

---

## 7. Context Management and Memory

### The Context Window Problem

Every tool call result is added to the LLM's context window. In a long agent session, this can:
- Fill up the context window (forcing a reset)
- Slow down responses (more tokens to process)
- Cause the LLM to "forget" earlier information in the session

### Strategies

**1. Be specific with tool calls**  
Instead of reading large files entirely, use `search_files` or `edit_file` with targeted patterns.

**2. Use the Memory server for cross-session persistence**  
Key facts the AI discovers should be stored in the memory knowledge graph so they don't need to be re-derived in future sessions.

**3. Break large tasks into sessions**  
```
Session 1: Analyze the authentication module and store findings in memory
Session 2: Using the stored analysis, write the security tests
```

**4. Summarize before new tasks**  
At the start of a new session, ask the AI to read the memory graph and summarize what it knows about the current task.

---

## 8. Safety and Guardrails

Agents with write access to your filesystem and terminal are **powerful and potentially dangerous**. These guardrails are not optional — they are essential for team use.

### Guardrail 1: Filesystem Path Restrictions

Always limit the filesystem server to your project directory:
```json
"args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Projects\\my-project"]
```
Never use `C:\` or `C:\Users` as the allowed path.

### Guardrail 2: Command Allowlists

Configure Desktop Commander with an explicit list of allowed executables:
```json
{
  "allowedCommands": ["php", "composer", "npm", "npx", "git", "node"],
  "blockedCommands": ["rm", "del", "format", "reg", "net user", "powershell -e"]
}
```

### Guardrail 3: Require Confirmation for Destructive Actions

GitHub Copilot Agent mode asks for confirmation before each tool call by default. Pay special attention when the agent proposes to:
- Delete files
- Force-push to git
- Run database migrations
- Deploy to production

In both VS Code and PhpStorm, you can **stop the agent mid-execution** using the Stop button (⏹) in the chat panel if you spot a problematic tool call before approving it.

### Guardrail 4: Read-Only Mode for Reviews

For code review sessions, use a configuration without `desktop-commander` and with the GitHub token scoped to read-only access:

```json
{
  "servers": {
    "github-readonly": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_READONLY_TOKEN}"
      }
    },
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Projects\\my-project"]
    }
  }
}
```

### Guardrail 5: Never Store Secrets in Config Files

```json
// ❌ BAD — never commit this
"env": {
  "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_actualTokenValue123"
}

// ✅ GOOD — reference shell environment variable using ${env:} syntax
"env": {
  "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_PERSONAL_ACCESS_TOKEN}"
}
```

Set the actual value in your PowerShell profile (`$PROFILE`) so it is available when VS Code or PhpStorm starts.

---

## 9. Building Your Own Agent with MCP SDK

For advanced use cases, you can build a **custom MCP client** (agent) that orchestrates multiple servers programmatically — no AI client UI required.

```javascript
// custom-agent.js — A Node.js agent that connects to multiple MCP servers
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";
import Anthropic from "@anthropic-ai/sdk";

// Connect to an MCP server
async function connectToServer(command, args) {
  const transport = new StdioClientTransport({ command, args });
  const client = new Client({ name: "my-agent", version: "1.0.0" });
  await client.connect(transport);
  
  // Get list of available tools from this server
  const { tools } = await client.listTools();
  return { client, tools };
}

// Convert MCP tool definitions to Anthropic tool format
function mcpToolsToAnthropicTools(tools, clientRef) {
  return tools.map(tool => ({
    name: `${clientRef}__${tool.name}`,
    description: tool.description,
    input_schema: tool.inputSchema,
    // Keep a reference to which client handles this tool
    _client: clientRef,
  }));
}

async function main() {
  // Start both servers
  const filesystem = await connectToServer("npx", [
    "-y", "@modelcontextprotocol/server-filesystem", process.cwd()
  ]);
  const gitServer = await connectToServer("uvx", [
    "mcp-server-git", "--repository", process.cwd()
  ]);

  const allTools = [
    ...mcpToolsToAnthropicTools(filesystem.tools, "fs"),
    ...mcpToolsToAnthropicTools(gitServer.tools, "git"),
  ];

  const anthropic = new Anthropic();
  const messages = [
    { role: "user", content: "Summarize the last 5 commits and list the changed files." }
  ];

  // Agent loop
  while (true) {
    const response = await anthropic.messages.create({
      model: "claude-opus-4-5",
      max_tokens: 4096,
      tools: allTools,
      messages,
    });

    messages.push({ role: "assistant", content: response.content });

    if (response.stop_reason === "end_turn") {
      console.log("Agent finished:", response.content[0].text);
      break;
    }

    // Process tool calls
    const toolResults = [];
    for (const block of response.content) {
      if (block.type !== "tool_use") continue;

      const [serverRef, toolName] = block.name.split("__");
      const client = serverRef === "fs" ? filesystem.client : gitServer.client;

      const result = await client.callTool({
        name: toolName,
        arguments: block.input,
      });

      toolResults.push({
        type: "tool_result",
        tool_use_id: block.id,
        content: result.content[0].text,
      });
    }

    messages.push({ role: "user", content: toolResults });
  }

  // Clean up
  await filesystem.client.close();
  await gitServer.client.close();
}

main().catch(console.error);
```

---

## 10. When to Use Agents vs. Chat

| Situation | Use Agent | Use Chat |
|-----------|----------|---------|
| "Fix the failing tests" | ✅ | |
| "Explain what this function does" | | ✅ |
| "Review PR #45 and post comments" | ✅ | |
| "What design pattern should I use here?" | | ✅ |
| "Generate tests for all untested services" | ✅ | |
| "Write an ADR for our database choice" | ✅ | |
| "Explain the difference between CQRS and Event Sourcing" | | ✅ |
| "Find all security vulnerabilities in this PR" | ✅ | |
| "Help me understand this error message" | | ✅ |
| "Refactor the payment module to use the Repository pattern" | ✅ | |

**Rule of thumb:** If the task requires reading or writing files, running commands, or making multiple decisions in sequence — use an agent. If it's a pure knowledge or explanation question — chat is sufficient and faster.

---

**Next:** [08 — Workflows and Best Practices →](./08-workflows-and-best-practices.md)  
**Prev:** [06 — Testing Assistant ←](./06-testing-assistant.md)

