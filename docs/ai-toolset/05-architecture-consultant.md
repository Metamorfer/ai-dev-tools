# 05 — Architecture Consultant

> **Build a persistent AI architecture advisor using the Memory server and Sequential Thinking server — an AI that remembers your project's design decisions and reasons through complex architectural questions step by step.**

---

## Table of Contents

1. [Overview](#1-overview)
2. [Memory Server](#2-memory-server)
3. [Sequential Thinking Server](#3-sequential-thinking-server)
4. [Full Configuration](#4-full-configuration)
5. [Building the Architecture Knowledge Base](#5-building-the-architecture-knowledge-base)
6. [Architecture Decision Records (ADRs)](#6-architecture-decision-records-adrs)
7. [Architecture Review Workflows](#7-architecture-review-workflows)
8. [Example Sessions](#8-example-sessions)

---

## 1. Overview

A standard AI assistant forgets everything between conversations. For architecture consulting, this is a major limitation — an advisor who doesn't know your team's tech stack, past decisions, or existing constraints gives generic advice that doesn't fit your project.

The solution is to give the AI two new capabilities:

1. **Memory** — a persistent knowledge graph the AI can write to and read from, containing your project's architecture facts, decisions, and constraints
2. **Sequential thinking** — structured, step-by-step reasoning that prevents the AI from jumping to conclusions on complex problems

```
┌───────────────────────────────────────────────────────────────┐
│                  Architecture Consultant Agent                  │
│                                                                  │
│  ┌──────────────────┐  ┌─────────────────────┐  ┌───────────┐  │
│  │  Memory Server   │  │ Sequential Thinking │  │Filesystem │  │
│  │                  │  │      Server         │  │  Server   │  │
│  │ - Remember ADRs  │  │                     │  │           │  │
│  │ - Store patterns │  │ - Break down the    │  │ - Read    │  │
│  │ - Track services │  │   problem           │  │   source  │  │
│  │ - Recall context │  │ - Evaluate tradeoffs│  │   code    │  │
│  │   across chats   │  │ - Reach conclusions │  │           │  │
│  └──────────────────┘  └─────────────────────┘  └───────────┘  │
└───────────────────────────────────────────────────────────────┘
```

---

## 2. Memory Server

**Package:** `@modelcontextprotocol/server-memory`  
**Runtime:** Node.js (via `npx`)  
**GitHub:** [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)

### How It Works

The Memory server implements a **knowledge graph** — a database of *entities* and *relations* stored locally. The AI can:
- Create entities (e.g., a service, a decision, a pattern, a person)
- Add observations (facts) to entities
- Create typed relations between entities
- Search and retrieve stored knowledge

The knowledge graph is persisted to a local JSON file (`memory.jsonl` by default), so it survives across conversations.

### Available Tools

| Tool | Description |
|------|-------------|
| `create_entities` | Create new entities in the knowledge graph |
| `create_relations` | Create relations between entities |
| `add_observations` | Add new facts to an existing entity |
| `delete_entities` | Remove entities from the graph |
| `delete_observations` | Remove specific facts from an entity |
| `delete_relations` | Remove a relation between entities |
| `search_nodes` | Search entities and relations by keyword |
| `open_nodes` | Retrieve specific entities and their relations |
| `read_graph` | Read the entire knowledge graph |

### What to Store in the Knowledge Graph

For architecture consulting, the most valuable things to store are:

| Entity Type | Examples |
|-------------|---------|
| **Service** | `AuthService`, `PaymentService`, `NotificationWorker` |
| **Technology** | `Laravel 11`, `Vue 3`, `PostgreSQL 16`, `Redis` |
| **Pattern** | `Repository Pattern`, `CQRS`, `Event Sourcing` |
| **Decision** | `ADR-001: Use PostgreSQL over MySQL`, `ADR-005: Adopt hexagonal architecture` |
| **Constraint** | `Must support 10k concurrent users`, `PCI-DSS compliance required` |
| **Person** | Team members, their roles and areas of expertise |
| **Integration** | `Stripe API`, `SendGrid`, `AWS S3` |

### Data Storage Location

By default, the memory file is stored at:
- Windows: `%APPDATA%\Roaming\mcp-memory\memory.jsonl`

You can override this with the `--memory-path` argument to store it alongside your project:

```json
{
  "servers": {
    "memory": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory",
        "--memory-path",
        "C:\\Projects\\my-project\\.mcp\\architecture-memory.jsonl"
      ]
    }
  }
}
```

> Storing the memory file in your project directory allows you to commit it (if non-sensitive) and share the AI's knowledge with your team.

---

## 3. Sequential Thinking Server

**Package:** `@modelcontextprotocol/server-sequential-thinking`  
**Runtime:** Node.js (via `npx`)  
**GitHub:** [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)

### How It Works

The Sequential Thinking server provides a single tool — `sequentialthinking` — that acts like a **structured scratchpad** for the AI.

When faced with a complex problem (e.g., "should we use CQRS for the order processing module?"), the AI calls this tool to:
1. Define the problem clearly
2. Identify relevant constraints and requirements
3. Enumerate solution options
4. Evaluate tradeoffs for each option
5. Revise its thinking if new information surfaces
6. Reach a recommendation with explicit reasoning

Without this tool, the AI tends to give immediate answers without fully exploring the problem space. With it, the reasoning is explicit and auditable.

### Available Tools

| Tool | Description |
|------|-------------|
| `sequentialthinking` | Process a thought step — define the problem, think through it step by step, revise as needed, and reach a conclusion |

### When to Use Sequential Thinking

- Architecture decisions with multiple valid options
- Debugging complex, multi-layer issues
- Evaluating whether a proposed design fits project constraints
- Breaking down a large feature into implementation steps
- Risk assessment for a major refactoring

---

## 4. Full Configuration

```json
{
  "servers": {

    "memory": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory",
        "--memory-path",
        "C:\\Projects\\my-project\\.mcp\\architecture-memory.jsonl"
      ]
    },

    "sequential-thinking": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    },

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

---

## 5. Building the Architecture Knowledge Base

When you first set up the architecture consultant, you need to **bootstrap** the knowledge graph with your project's existing context. This is a one-time investment that pays dividends in every future conversation.

### Step 1: Describe Your System

```
User: I want you to build a knowledge graph of our system architecture. 
      Here's what you need to know:

      Project: E-commerce platform
      Backend: Laravel 11 (PHP 8.3), PostgreSQL 16, Redis 7, Laravel Horizon
      Frontend: Vue 3 with TypeScript, Vite, Pinia, Tailwind CSS
      Infrastructure: AWS (ECS Fargate, RDS, ElastiCache, S3, SQS)
      External APIs: Stripe (payments), SendGrid (email), Twilio (SMS)
      
      Architecture pattern: Hexagonal / Ports & Adapters
      Domain layer: pure PHP classes, no framework dependencies
      Application layer: Laravel services, uses domain objects
      Infrastructure layer: Eloquent repositories, API adapters
      
      Key constraints:
      - Must maintain PCI-DSS compliance (no raw card data stored)
      - Target: 5,000 concurrent users
      - Deployment: zero-downtime blue/green deploys on ECS
      
      Please store all of this in the memory knowledge graph.
```

**The AI will call `create_entities` and `create_relations` to build a graph like:**

```
Entities:
  - Project: "EcomPlatform" [type: project]
  - Tech: "Laravel 11" [type: framework, language: PHP]
  - Tech: "PostgreSQL 16" [type: database]
  - Tech: "Redis 7" [type: cache_queue]
  - Tech: "Vue 3" [type: frontend_framework]
  - Service: "StripeAdapter" [type: integration, external: Stripe]
  - Pattern: "Hexagonal Architecture" [type: architectural_pattern]
  - Constraint: "PCI-DSS Compliance" [type: compliance]
  - Constraint: "5000 concurrent users" [type: performance]

Relations:
  - EcomPlatform -[uses]-> Laravel 11
  - EcomPlatform -[uses]-> PostgreSQL 16
  - EcomPlatform -[applies]-> Hexagonal Architecture
  - EcomPlatform -[constrained_by]-> PCI-DSS Compliance
  - StripeAdapter -[implements]-> PaymentPort [interface]
```

### Step 2: Record Past Decisions

```
User: Record our past architecture decisions:
      1. We chose PostgreSQL over MySQL because of its better JSON support 
         and full-text search (decided March 2024)
      2. We adopted CQRS for the Order domain only — it was over-engineered 
         for other domains (decided June 2024)
      3. We use the Outbox pattern for reliable event publishing to SQS 
         (decided August 2024)
```

### Step 3: Add Team Expertise

```
User: Add our team to the knowledge graph:
      - Dimitar: Backend lead, expertise in domain-driven design and PHP
      - Maria: Frontend lead, expertise in Vue 3 and accessibility
      - Stefan: DevOps, owns all AWS infrastructure
      - Ana: Security, point of contact for PCI-DSS questions
```

---

## 6. Architecture Decision Records (ADRs)

An **Architecture Decision Record (ADR)** is a short document capturing: the context of a decision, the options considered, the chosen option, and the consequences. The AI can both write and query ADRs.

### ADR Template

```markdown
# ADR-[NUMBER]: [Short Title]

**Date:** YYYY-MM-DD  
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXX  
**Deciders:** [team members involved]

## Context

[What situation or problem prompted this decision?]

## Decision Drivers

- [Driver 1: e.g., "Must support 10k req/s"]
- [Driver 2: e.g., "Team has no Go experience"]

## Options Considered

### Option 1: [Name]
- **Pros:** ...
- **Cons:** ...

### Option 2: [Name]
- **Pros:** ...
- **Cons:** ...

## Decision

We chose **[Option X]** because [reason].

## Consequences

- ✅ [Positive consequence]
- ❌ [Negative consequence / tradeoff accepted]
- 🔄 [Follow-up actions required]
```

### Generating an ADR with the AI

```
User: We need to decide whether to introduce an API Gateway (Kong or AWS API Gateway)
      in front of our services, or keep direct routing through our load balancer.
      Consider our current architecture and constraints, then generate a formal ADR.
```

**The AI will:**
1. Call `sequentialthinking` to structure the analysis
2. Call `read_graph` or `search_nodes("API", "gateway", "constraint")` to retrieve relevant context
3. Call `read_file("docs/architecture/")` to read existing ADRs for style consistency
4. Generate the ADR document
5. Call `write_file("docs/architecture/ADR-007-api-gateway.md", content)` to save it
6. Call `create_entities` + `create_relations` to add the decision to memory

---

## 7. Architecture Review Workflows

### Workflow A: "Does this design fit our architecture?"

```
User: A developer proposed using MongoDB for the new product catalog service
      because it's schema-flexible. Does this fit our architecture and constraints?
      Use sequential thinking to reason through it.
```

**AI reasoning process (via sequential thinking):**

```
Thought 1 — Retrieve context:
  search_nodes("MongoDB", "database", "constraint", "PCI")
  → Finds: PostgreSQL is standard, team has no MongoDB ops experience,
    infrastructure is standardized on RDS, PCI-DSS audit covers all data stores

Thought 2 — Identify the actual need:
  The claim is "schema-flexibility". Is the product catalog truly schemaless?
  Read existing product models... No, it has a consistent schema with ~15 fields.
  The "flexibility" argument is weak for this use case.

Thought 3 — Evaluate tradeoffs:
  FOR MongoDB: schema flexibility, document-oriented queries, JSON storage
  AGAINST MongoDB: 
    - Adds operational complexity (new DB system to maintain)
    - Requires PCI audit scope extension (even for non-payment data)
    - PostgreSQL JSONB columns can handle any "flexible" schema needs
    - Team has zero MongoDB expertise
    - Adds a new infrastructure component Stefan would need to manage

Thought 4 — Conclusion:
  PostgreSQL with JSONB columns for variable attributes is the right choice.
  The proposed MongoDB introduction solves a problem that doesn't exist here
  and introduces 4 new problems.
  
→ Recommendation: Use PostgreSQL + JSONB. Generate ADR documenting this.
```

### Workflow B: Reviewing a New Service Proposal

```
User: Review this proposed service design for the notification system:
      [pastes design doc or points to a file]
      Check it against our architectural patterns and constraints.
```

### Workflow C: Architecture Health Check

```
User: Do a high-level architecture review of the src/ directory.
      Check for any violations of our hexagonal architecture patterns.
      Look for framework code leaking into the domain layer.
```

**AI will:**
1. Read memory for hexagonal architecture constraints
2. `directory_tree("src/Domain/")` — should contain pure PHP, no framework
3. `search_files("src/Domain/", "*.php")` — scan domain files for `use Illuminate\*` or `use Laravel\*`
4. Report any violations found

---

## 8. Example Sessions

### Session 1: Evaluating CQRS for a New Feature

```
User: We're building an order reporting feature that needs to aggregate data 
      from 5 tables. Should we use CQRS for this?

AI:   [reads memory: "CQRS adopted for Order domain only in June 2024"]
      [calls sequentialthinking]
      
      Let me think through this systematically.
      
      Context from your architecture knowledge:
      - You already use CQRS in the Order domain
      - Your team noted it was "over-engineered for other domains"
      
      Problem analysis:
      The reporting feature is a pure read operation aggregating from 5 tables.
      This is exactly the "Query" side of CQRS — a read model problem.
      
      Options:
      1. Add a read model / projection for reports alongside the existing CQRS structure
      2. Use a dedicated reporting query service (no CQRS overhead, just an optimized query)
      3. Introduce a separate read database (materialized view or read replica)
      
      Tradeoffs:
      - Option 1 fits your existing CQRS pattern but adds event sourcing complexity
      - Option 2 is simple and fits your "CQRS only where needed" philosophy
      - Option 3 is premature unless you have demonstrated read performance issues
      
      Recommendation:
      Start with Option 2 — a ReportQueryService with an optimized SQL query 
      (using database views or subqueries). Only introduce CQRS projections if 
      the query becomes a performance bottleneck. This is consistent with your 
      team's past decision to avoid over-engineering.
      
      Shall I generate an ADR for this?
```

### Session 2: ADR Output

```
User: Yes, generate the ADR.

AI:   [calls write_file("docs/architecture/ADR-008-order-reporting-query-strategy.md")]
      [calls create_entities to add ADR-008 to memory]
      [calls add_observations to "Order Domain" entity: "Uses ReportQueryService for aggregation"]
      
      ADR written to docs/architecture/ADR-008-order-reporting-query-strategy.md
      
      I've also updated the architecture knowledge graph with this decision.
      Future consultations will factor it in automatically.
```

---

**Next:** [06 — Testing Assistant →](./06-testing-assistant.md)  
**Prev:** [04 — Code Review Server ←](./04-code-review-server.md)

