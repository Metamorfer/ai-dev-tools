# 02 — Environment Setup

> **Install prerequisites, configure your MCP client, and run your first MCP server.**

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Installing Prerequisites on Windows](#2-installing-prerequisites-on-windows)
3. [Choosing an MCP Client](#3-choosing-an-mcp-client)
4. [Configuration File Format](#4-configuration-file-format)
5. [Client-Specific Setup](#5-client-specific-setup)
6. [Your First MCP Server (Hello World)](#6-your-first-mcp-server-hello-world)
7. [Verifying the Setup](#7-verifying-the-setup)
8. [Common Setup Issues](#8-common-setup-issues)

---

## 1. Prerequisites

Before configuring any MCP server you need the following tools installed and working on your machine:

| Tool | Version | Purpose | Check |
|------|---------|---------|-------|
| **Node.js** | 20+ (LTS) | Runs JS/TS MCP servers via `npx` | `node --version` |
| **npm / npx** | Bundled with Node | Package runner for community servers | `npx --version` |
| **Python** | 3.11+ | Runs Python MCP servers | `python --version` |
| **uv** | latest | Fast Python package/tool runner (`uvx`) | `uv --version` |
| **Git** | 2.x | Required by the Git MCP server | `git --version` |

> **Why `uv` / `uvx`?**  
> `uvx` is to Python what `npx` is to Node — it runs a Python package without permanently installing it. It is significantly faster than `pip install` and creates isolated environments automatically. Most Python MCP servers in the official registry use `uvx` in their examples.

---

## 2. Installing Prerequisites on Windows

### Node.js (via winget)

```powershell
winget install OpenJS.NodeJS.LTS
# Restart your terminal, then verify:
node --version   # v20.x.x or higher
npx --version
```

Alternatively, download the LTS installer from [nodejs.org](https://nodejs.org).

### Python (via winget)

```powershell
winget install Python.Python.3.11
# Restart your terminal, then verify:
python --version   # Python 3.11.x or higher
```

### uv (Python tool runner)

```powershell
# Using the official installer script:
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Restart your terminal, then verify:
uv --version    # uv x.x.x
uvx --version   # uvx x.x.x
```

### Git

```powershell
winget install Git.Git
git --version   # git version 2.x.x
```

---

## 3. Choosing an MCP Client

An **MCP client** (also called a *host*) is the AI application you interact with day-to-day. This guide focuses on **GitHub Copilot Chat for Business** — the same subscription, the same AI, usable in two different IDEs.

| Client | IDE | MCP Config Location | Agent Mode |
|--------|-----|---------------------|-----------|
| **GitHub Copilot Chat for Business** | **VS Code** | `.vscode/mcp.json` (project) or VS Code user settings | "Agent" mode in the Copilot Chat panel |
| **GitHub Copilot Chat for Business** | **PhpStorm** | `.vscode/mcp.json` (shared) or Settings → GitHub Copilot → MCP | "Agent" mode in Copilot Chat panel |

> **Key advantage of this setup:** Both IDEs read the **same** `.vscode/mcp.json` file from your project root. You configure MCP servers once and the entire team benefits — regardless of which IDE they use.

### Other MCP-compatible clients (for reference)

Other clients exist and support MCP (Claude Desktop, Cursor, Continue.dev), but are outside the scope of this guide. The server configurations shown throughout this guide work with any MCP client — only the config file format and location differ slightly.

---

## 4. Configuration File Format

### The Shared Config File: `.vscode/mcp.json`

Create this file at the root of your project. **Both VS Code and PhpStorm read it automatically** when GitHub Copilot is active.

```json
{
  "servers": {
    "<server-alias>": {
      "type": "stdio",
      "command": "<executable>",
      "args": ["<arg1>", "<arg2>", "..."],
      "env": {
        "ENV_VAR_NAME": "${env:ENV_VAR_NAME}"
      }
    }
  }
}
```

### Field Reference

| Field | Required | Description |
|-------|----------|-------------|
| `type` | ✅ | Transport type — always `"stdio"` for local servers |
| `command` | ✅ | The executable to run (`npx`, `uvx`, `node`, `python`, etc.) |
| `args` | ✅ | Array of arguments passed to the command |
| `env` | ❌ | Environment variables injected into the server process |

> **Environment variable substitution:** Use `${env:VARIABLE_NAME}` syntax to read values from your shell environment. This keeps secrets out of the config file and out of version control.

### Example: Two Servers Configured Together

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
    }
  }
}
```

> **Tip:** The `-y` flag in `npx -y` auto-confirms package installation without a prompt. Always include it in MCP configs to prevent the server from hanging waiting for user input.

### VS Code User-Level Config (Global — All Projects)

In addition to the project-level `.vscode/mcp.json`, you can define servers globally in VS Code's `settings.json` (`Ctrl+Shift+P` → "Open User Settings JSON"):

```json
{
  "mcp": {
    "servers": {
      "filesystem": {
        "type": "stdio",
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "${workspaceFolder}"]
      }
    }
  }
}
```

`${workspaceFolder}` is a VS Code built-in variable that resolves to the currently open project root.

---

## 5. Client-Specific Setup

### 5.1 VS Code — GitHub Copilot Chat for Business

> **Requirements:** VS Code 1.90+, GitHub Copilot Chat extension (v0.20+), a GitHub Copilot for Business seat assigned to your GitHub account.

#### Step 1 — Install the extension

Install **GitHub Copilot** and **GitHub Copilot Chat** from the VS Code Extensions marketplace, or via the terminal:

```powershell
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat
```

Sign in when prompted: VS Code will open a browser to authorize with your GitHub account.

#### Step 2 — Create the project MCP config

Create `.vscode/mcp.json` in your project root:

```json
{
  "servers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${workspaceFolder}"]
    }
  }
}
```

VS Code detects this file automatically — no restart required.

#### Step 3 — Verify servers are active

Open the Copilot Chat panel (`Ctrl+Alt+I`). At the top of the chat input, click **"Select tools..."** (the 🔧 icon). You should see your configured MCP servers listed with a toggle to enable/disable each one.

#### Step 4 — Switch to Agent mode

MCP tools are only available in **Agent mode**:

1. In the Copilot Chat panel, look for the mode selector at the top
2. Select **"Agent"** (not "Ask" or "Edit")
3. You will see a tools indicator showing the number of active MCP tools

```
❌ "Ask" mode  — no MCP tool access, pure LLM chat
❌ "Edit" mode — inline code edits only, no MCP tool calls  
✅ "Agent" mode — full MCP tool access + multi-step reasoning
```

#### Step 5 — Test

In Agent mode, type:
```
List the top-level files and folders in this project.
```
The AI should call the `list_directory` tool and return real results — not guessed ones.

---

### 5.2 PhpStorm — GitHub Copilot Chat for Business

> **Requirements:** PhpStorm 2024.1+, GitHub Copilot plugin (latest), a GitHub Copilot for Business seat.

#### Step 1 — Install the plugin

1. Open PhpStorm Settings: `Ctrl+Alt+S`
2. Navigate to **Plugins → Marketplace**
3. Search for **"GitHub Copilot"** and install it
4. Restart PhpStorm
5. Sign in: **Tools → GitHub Copilot → Login to GitHub**

#### Step 2 — MCP server configuration

GitHub Copilot in PhpStorm reads MCP servers from **two sources** — use whichever fits your workflow:

**Option A — Shared project config (recommended for teams)**

PhpStorm's GitHub Copilot plugin reads `.vscode/mcp.json` from the project root, the same file used by VS Code. Create it once and both IDEs share it:

```json
{
  "servers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Projects\\my-project"]
    }
  }
}
```

> Note: PhpStorm does not expand `${workspaceFolder}`. Use the absolute path to your project for the filesystem server argument.

**Option B — IDE settings UI**

1. Open Settings: `Ctrl+Alt+S`
2. Navigate to **Tools → GitHub Copilot → Model Context Protocol (MCP)**
3. Click **+** to add a server
4. Fill in:
   - **Name:** `filesystem`
   - **Command:** `npx`
   - **Arguments:** `-y @modelcontextprotocol/server-filesystem C:\Projects\my-project`
   - **Environment Variables:** add any required `KEY=VALUE` pairs
5. Click **OK → Apply**

#### Step 3 — Verify servers are active

Open the Copilot Chat tool window (**View → Tool Windows → GitHub Copilot Chat**). The MCP tool indicator at the bottom of the chat panel shows how many servers are connected. Hover over it for a list.

#### Step 4 — Switch to Agent mode

In the Copilot Chat panel, select **"Agent"** from the mode dropdown at the top of the chat input. This enables multi-step reasoning and MCP tool calls.

#### Step 5 — Test

In Agent mode, type:
```
List the top-level files and folders in this project.
```
The AI should call `list_directory` and return real results.

---

## 6. Your First MCP Server (Hello World)

This walkthrough creates a minimal custom MCP server from scratch using Node.js. Understanding this is fundamental before using community servers.

### 6.1 Project Setup

```powershell
# Create a new directory for the server
mkdir C:\Projects\mcp-hello-world
cd C:\Projects\mcp-hello-world

# Initialize npm project
npm init -y

# Install the MCP SDK and Zod (for schema validation)
npm install @modelcontextprotocol/sdk zod

# Add "type": "module" to package.json for ESM
# (or use .mjs extension)
```

Edit `package.json` to add `"type": "module"`:
```json
{
  "name": "mcp-hello-world",
  "version": "1.0.0",
  "type": "module",
  "main": "server.js",
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.22.0"
  }
}
```

### 6.2 The Server Code

Create `server.js`:

```javascript
// server.js — A minimal MCP server with one tool and one resource

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

// 1. Create the server instance
const server = new McpServer({
  name: "hello-world",        // Shown in the client UI
  version: "1.0.0",
});

// 2. Register a Tool
//    The LLM can call this tool when it decides it needs to greet someone.
server.tool(
  "say_hello",                           // Tool name (snake_case)
  "Greet a person by name and return a friendly message",  // Description (the LLM reads this!)
  {
    name: z.string().describe("The full name of the person to greet"),
    language: z.enum(["en", "es", "fr"]).optional().describe("Greeting language, defaults to English"),
  },
  async ({ name, language = "en" }) => {
    const greetings = { en: "Hello", es: "Hola", fr: "Bonjour" };
    const greeting = greetings[language];

    return {
      content: [
        {
          type: "text",
          text: `${greeting}, ${name}! Welcome to your MCP-powered dev toolset.`,
        },
      ],
    };
  }
);

// 3. Register a Resource
//    The LLM can read this like a document.
server.resource(
  "server-info",
  "mcp://hello-world/info",
  { mimeType: "text/plain" },
  async () => ({
    contents: [
      {
        uri: "mcp://hello-world/info",
        text: "This is the Hello World MCP server. It demonstrates the basics of tools and resources.",
      },
    ],
  })
);

// 4. Connect via stdio transport and start listening
const transport = new StdioServerTransport();
await server.connect(transport);

// The server is now running and waiting for requests from the MCP client.
// It will stay alive until the host process closes the connection.
```

### 6.3 Register It in Your Client

Add to your `.vscode/mcp.json` (this works for both VS Code and PhpStorm):

```json
{
  "servers": {
    "hello-world": {
      "type": "stdio",
      "command": "node",
      "args": ["C:\\Projects\\mcp-hello-world\\server.js"]
    }
  }
}
```

### 6.4 Test It

Restart your AI client. Then in the chat, type:

```
Say hello to Maria in Spanish using the say_hello tool.
```

Expected response from the LLM:
> *[calls say_hello with name="Maria", language="es"]*  
> "Hola, Maria! Welcome to your MCP-powered dev toolset."

---

## 7. Verifying the Setup

### Check: Server Process is Running

**In VS Code:** Open Copilot Chat (`Ctrl+Alt+I`), switch to **Agent mode**, and click the **🔧 "Select tools..."** button. Your MCP servers should appear in the list. A server listed but showing an error means its process failed to start — check Section 8.

**In PhpStorm:** Open the Copilot Chat tool window. The MCP indicator at the bottom of the chat panel shows connected server count. Click it to see individual server status.

### Check: Tool Listing via MCP Inspector

The official **MCP Inspector** is a browser-based tool for testing servers without a full AI client:

```powershell
# Run the inspector against your server
npx @modelcontextprotocol/inspector node C:\Projects\mcp-hello-world\server.js
```

This opens a web UI at `http://localhost:5173` where you can:
- Browse all tools, resources, and prompts
- Call tools manually with custom inputs
- See raw JSON request/response messages
- Debug schema validation errors

**This is the fastest way to debug a server during development.**

### Check: Environment Variables are Passed

If your server requires an API key, use the `${env:VAR_NAME}` substitution so secrets are never stored in the config file:

```json
{
  "servers": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "my-mcp-server"],
      "env": {
        "API_KEY": "${env:MY_API_KEY}"
      }
    }
  }
}
```

Inside the server process, access it via `process.env.API_KEY`. Set the actual value in your PowerShell profile:

```powershell
# Add to $PROFILE (C:\Users\<you>\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1)
$env:MY_API_KEY = "sk-your-key-here"
```

---

## 8. Common Setup Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Server shows disconnected / error | Process failed to start | Run the `command` + `args` manually in a terminal to see the raw error |
| `npx: command not found` | Node.js not in PATH | Reinstall Node.js, restart terminal/IDE |
| `uvx: command not found` | uv not installed or not in PATH | Run `uv --version`; reinstall uv if missing |
| Tool calls return empty results | Wrong file path in args | Use absolute paths with double backslashes on Windows |
| Server works in terminal but not in IDE | IDE uses different PATH | Add full executable paths to `command` (e.g., `C:\Program Files\nodejs\npx.cmd`) |
| VS Code Copilot doesn't show MCP tools | Not in Agent mode | Switch from "Ask"/"Edit" to **"Agent"** mode in the Copilot Chat panel |
| VS Code Copilot doesn't detect `.vscode/mcp.json` | File not in workspace root | Ensure the file is directly in the folder you opened (`File → Open Folder`) |
| PhpStorm Copilot doesn't show MCP tools | Plugin version too old | Update GitHub Copilot plugin via **Settings → Plugins**; requires plugin version supporting MCP |
| PhpStorm ignores `.vscode/mcp.json` | Plugin not reading shared config | Add servers manually via **Settings → Tools → GitHub Copilot → Model Context Protocol** |
| `EPERM` errors on Windows | UAC / file permission issue | Use paths your user owns (e.g., `C:\Projects\`, not `C:\Program Files\`) |

---

**Next:** [03 — Development Tools Servers →](./03-development-tools-servers.md)  
**Prev:** [01 — MCP Fundamentals ←](./01-mcp-fundamentals.md)

