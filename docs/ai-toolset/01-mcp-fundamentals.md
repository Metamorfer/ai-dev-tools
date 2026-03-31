# 01 — MCP Fundamentals

> **What is the Model Context Protocol, how does it work, and why does it matter for developers?**

---

## Table of Contents

1. [What is MCP?](#1-what-is-mcp)
2. [The Problem MCP Solves](#2-the-problem-mcp-solves)
3. [Core Architecture: Hosts, Clients, and Servers](#3-core-architecture-hosts-clients-and-servers)
4. [Transport Types](#4-transport-types)
5. [MCP Primitives](#5-mcp-primitives)
6. [The Request Lifecycle](#6-the-request-lifecycle)
7. [MCP vs Other Approaches](#7-mcp-vs-other-approaches)
8. [Summary](#8-summary)

---

## 1. What is MCP?

The **Model Context Protocol (MCP)** is an open standard published by Anthropic in late 2024 that defines a universal way for AI language models (LLMs) to communicate with external tools, data sources, and services.

Think of it as **USB for AI** — just as USB gave computers a single standard way to connect to any peripheral device (keyboard, storage, camera), MCP gives AI applications a single standard way to connect to any external capability.

Before MCP, every AI application had to build its own custom integrations. Cursor had its own plugin system, GitHub Copilot had extensions, Claude had function calling — none of it was portable or reusable. MCP changes that.

> **Key insight:** MCP allows you to write a tool once (as an MCP server) and use it from any MCP-compatible AI client — GitHub Copilot in VS Code, GitHub Copilot in PhpStorm, Claude Desktop, Cursor, and more. In this guide we focus on **GitHub Copilot Chat for Business** running inside **VS Code** and **PhpStorm**.

---

## 2. The Problem MCP Solves

### Before MCP — The N×M Problem

```
        VS Code     PhpStorm    Cursor      Claude
        Copilot     Copilot                Desktop
           │            │          │          │
           ▼            ▼          ▼          ▼
GitHub   Custom      Custom     Custom     Custom
Files    Custom      Custom     Custom     Custom
DB       Custom      Custom     Custom     Custom
Terminal Custom      Custom     Custom     Custom
```

Every client needed a custom integration for every tool. **4 clients × 4 tools = 16 separate integrations**, each with its own format, SDK, and maintenance burden.

### After MCP — The N+M Solution

```
        VS Code     PhpStorm    Cursor      Claude
        Copilot     Copilot                Desktop
           │            │          │          │
           └────────────┴────┬─────┴──────────┘
                             │
                      MCP Protocol
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
           GitHub        FileSystem      Database
          MCP Server     MCP Server     MCP Server
```

**4 clients + 4 servers = 8 components** to maintain. Any client works with any server automatically.

---

## 3. Core Architecture: Hosts, Clients, and Servers

MCP has three roles in every interaction:

### 3.1 Host

The **host** is the application the user is directly interacting with. It is responsible for:
- Starting and managing MCP server processes
- Exposing a UI to the user
- Deciding *which* MCP servers to connect to (from configuration)
- Presenting LLM responses to the user

**Examples of hosts:** VS Code with GitHub Copilot, PhpStorm with GitHub Copilot, Claude Desktop, Cursor, or any custom application you build.

### 3.2 Client

The **client** lives *inside* the host. It is the component that speaks the MCP protocol on behalf of the host. A single host can have multiple clients (one per connected server).

The client is responsible for:
- Opening a connection to a specific MCP server
- Sending requests (tool calls, resource reads, prompt gets)
- Receiving responses and forwarding them to the LLM

### 3.3 Server

The **server** is an independent process that exposes capabilities (tools, resources, prompts) over the MCP protocol. Servers are:
- Completely isolated processes (sandboxed)
- Stateless by default (though they can maintain local state)
- Language-agnostic (Node.js, Python, Go, Rust — any language with an MCP SDK)

```
┌─────────────────────────────────────────────────┐
│                     HOST                         │
│   ┌─────────────────────────────────────────┐   │
│   │          LLM / Agent Loop               │   │
│   └────────────┬────────────────────────────┘   │
│                │                                  │
│   ┌────────────▼────────────────────────────┐   │
│   │       MCP CLIENT (per server)           │   │
│   └────────────┬────────────────────────────┘   │
└────────────────│────────────────────────────────┘
                 │  stdio / SSE / HTTP
                 ▼
┌────────────────────────────────────────────────┐
│                  MCP SERVER                      │
│  (filesystem, git, github, memory, terminal...) │
└────────────────────────────────────────────────┘
```

---

## 4. Transport Types

MCP supports multiple ways for a client and server to communicate:

### 4.1 stdio (Standard Input/Output)

The most common transport for **local servers**. The host launches the server as a subprocess and communicates via stdin/stdout.

```
Host Process
    │
    ├──► spawns subprocess ──► MCP Server Process
    │           stdin ─────────────────────────►
    │           stdout ◄────────────────────────
```

**Pros:**
- Simple to set up — no network ports, no firewall rules
- Server process is automatically tied to the host's lifetime
- Natural sandboxing (the server runs as the same or restricted user)

**Cons:**
- Server must be installed locally
- Not suitable for remote or shared servers

**When to use:** All local development servers (filesystem, git, terminal, etc.)

### 4.2 Server-Sent Events (SSE) over HTTP

A transport for **remote or shared servers**. The server runs as an HTTP service, and the client connects via HTTP + SSE for server-to-client streaming.

```
Host (client)                Remote MCP Server
     │                              │
     ├── POST /messages ──────────► │
     │◄── SSE stream ───────────────┤
```

**Pros:**
- Server can be shared across multiple clients/users
- Can be deployed to cloud infrastructure
- No local installation required on client machines

**Cons:**
- Requires authentication/authorization (the server is exposed over a network)
- More complex setup

**When to use:** Shared team servers, cloud-hosted tools, servers with expensive resources (GPU inference, databases, etc.)

### 4.3 Streamable HTTP (MCP 2025+)

An evolution of SSE that uses standard HTTP with optional streaming. Recommended for new remote server implementations.

---

## 5. MCP Primitives

MCP servers expose capabilities through three core primitives:

### 5.1 Tools

**Tools** are executable functions that the LLM can call to perform actions or retrieve information.

```json
{
  "name": "read_file",
  "description": "Read the contents of a file at a given path",
  "inputSchema": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string",
        "description": "Absolute or relative path to the file"
      }
    },
    "required": ["path"]
  }
}
```

The LLM decides *when* to call a tool based on the `description`. Writing good descriptions is critical — it is effectively the "API documentation" your LLM reads.

**Examples:** `read_file`, `execute_command`, `create_pull_request`, `run_tests`

### 5.2 Resources

**Resources** are data sources that the LLM can read, similar to GET endpoints in a REST API. Unlike tools, resources are passive — they provide data, they do not cause side effects.

```json
{
  "uri": "file:///project/src/App.php",
  "name": "App.php",
  "mimeType": "text/x-php",
  "description": "Main application entry point"
}
```

**Examples:** file contents, database records, API responses, documentation pages

### 5.3 Prompts

**Prompts** are pre-defined, parameterized message templates that users (or the host) can invoke. They allow server authors to package best-practice prompts for their domain.

```json
{
  "name": "review_pull_request",
  "description": "Generate a thorough code review for a pull request",
  "arguments": [
    {
      "name": "pr_number",
      "description": "The pull request number to review",
      "required": true
    }
  ]
}
```

**Examples:** `/review-pr`, `/generate-tests`, `/explain-architecture`

---

## 6. The Request Lifecycle

Here is a detailed walkthrough of what happens when a user asks an AI assistant a question that requires using an MCP tool:

```
Step 1: User sends a message
─────────────────────────────
User: "What functions are exported from src/Auth/AuthService.php?"

Step 2: Host forwards to LLM with tool definitions
────────────────────────────────────────────────────
System context (injected by host):
  [Tool: read_file] Read a file at a given path
  [Tool: list_directory] List files in a directory
  [Tool: search_files] Search file contents by pattern

User message: "What functions are exported from src/Auth/AuthService.php?"

Step 3: LLM decides to call a tool
────────────────────────────────────
LLM response (tool call):
  {
    "tool": "read_file",
    "arguments": {
      "path": "src/Auth/AuthService.php"
    }
  }

Step 4: Host/Client executes the tool via MCP
───────────────────────────────────────────────
  Client → Server: CallTool { name: "read_file", arguments: { path: ... } }
  Server executes: reads the file from disk
  Server → Client: { content: "<?php\n\nclass AuthService\n..." }

Step 5: Tool result is fed back to LLM
────────────────────────────────────────
  LLM receives: [tool_result: "<?php\nclass AuthService..."]

Step 6: LLM generates final answer
────────────────────────────────────
  "The AuthService class exports the following public methods:
   - authenticate(string $username, string $password): User
   - logout(string $token): void
   - refreshToken(string $token): string"

Step 7: Host displays response to user
────────────────────────────────────────
  User sees the formatted answer.
```

This loop can repeat multiple times if the LLM needs to call more tools before it can answer.

---

## 7. MCP vs Other Approaches

| Approach | Portability | Standardized | Agent-ready | Example |
|---|---|---|---|---|
| **MCP** | ✅ Any MCP client | ✅ Open standard | ✅ Yes | All examples in this guide |
| OpenAI Function Calling | ❌ OpenAI only | ⚠️ Vendor-specific | ✅ Yes | ChatGPT plugins |
| LangChain Tools | ❌ Python/JS only | ⚠️ Framework-specific | ✅ Yes | Custom LangChain agents |
| IDE Extensions | ❌ Per-IDE | ❌ No | ❌ Limited | JetBrains/VS Code plugins |
| REST/GraphQL APIs | ✅ Any HTTP client | ✅ Yes | ❌ Requires adapter | Traditional microservices |

MCP's main differentiator is **portability + standardization + agent-readiness** in a single protocol.

---

## 8. Summary

| Concept | What it is |
|---------|-----------|
| **MCP** | Open protocol for AI ↔ tool communication |
| **Host** | The AI application the user interacts with (VS Code + Copilot, PhpStorm + Copilot, etc.) |
| **Client** | The MCP protocol handler inside the host |
| **Server** | An isolated process exposing tools/resources/prompts |
| **stdio** | Local transport — server is a subprocess |
| **SSE/HTTP** | Remote transport — server is a network service |
| **Tool** | A callable function (can have side effects) |
| **Resource** | A readable data source (no side effects) |
| **Prompt** | A parameterized message template |

---

**Next:** [02 — Environment Setup →](./02-environment-setup.md)

