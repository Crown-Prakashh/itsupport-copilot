# Architecture — IT Support Copilot

## Overview

The IT Support Copilot is a single-agent system built on Azure AI Foundry. It accepts natural language IT issue descriptions and returns structured troubleshooting responses grounded with real-time web search.

---

## High-Level Architecture

```
User / Helpdesk Staff
        │
        ▼
 ┌─────────────────────┐
 │   Client Interface  │  (Teams, Web App, API caller, Foundry Playground)
 └─────────┬───────────┘
           │  HTTPS (Responses API)
           ▼
 ┌─────────────────────────────────────────┐
 │          Azure AI Foundry               │
 │                                         │
 │  ┌──────────────────────────────────┐   │
 │  │        itsupport Agent           │   │
 │  │                                  │   │
 │  │  • System prompt (instructions)  │   │
 │  │  • grok-4.3 model                │   │
 │  │  • Web Search tool (Bing)        │   │
 │  └──────────────┬───────────────────┘   │
 │                 │                       │
 │  ┌──────────────▼───────────────────┐   │
 │  │     Bing Grounding / Web Search  │   │
 │  │  (real-time search for current   │   │
 │  │   Microsoft docs, KB articles)   │   │
 │  └──────────────────────────────────┘   │
 └─────────────────────────────────────────┘
           │
           ▼
 ┌─────────────────────┐
 │   Entra ID          │  (Agent Identity — managed service principal)
 │   (AuthN / AuthZ)   │
 └─────────────────────┘
```

---

## Components

### 1. Azure AI Foundry Agent
- **Name:** itsupport
- **Model:** grok-4.3 (Global Standard deployment)
- **Protocol:** Responses API (active endpoint)
- **Version:** Managed, versioned (currently v4)
- **Identity:** Entra Agent Identity (managed service principal, not a user account)

### 2. System Prompt (Instructions)
The agent's behaviour is governed entirely by its instruction set:
- Expertise domains: Microsoft 365, Outlook, Teams, Windows 10/11, Entra ID, SCCM, Active Directory, Networking, Endpoint Management
- Response structure enforced: Summarise → Causes → Steps → Verify → Escalate
- PowerShell commands included for Microsoft tech issues
- SCCM log file references included for config manager issues
- OSI layer called out for networking issues

### 3. Web Search Tool (Bing Grounding)
- Enables the agent to retrieve up-to-date Microsoft documentation, KB articles, and known issue threads at query time
- Runs inside Azure but routes through Bing — data flows outside the Azure compliance boundary per Microsoft's terms
- Particularly useful for: recent Windows update issues, new Entra ID behaviour, Teams bugs

### 4. Entra Agent Identity
- The agent runs as a managed service principal in Entra ID
- No user credentials stored — authentication is handled via managed identity
- Enables RBAC-based access control for the endpoint

### 5. Deployment Endpoints
| Endpoint | Status | Access |
|---|---|---|
| Responses API | Active | Azure RBAC |
| Preview Web App | Active | Azure RBAC |
| Teams & Microsoft 365 Copilot | Available (not yet published) | — |
| A2A Protocol | Available (not yet set up) | — |

---

## Request Flow

```
1. User submits: "A user cannot access a shared mailbox in Outlook."
        │
2. Foundry routes request to itsupport agent (grok-4.3)
        │
3. Agent evaluates: does it need a web search?
        │
   ┌────┴────┐
   │  Yes    │  → Bing search: "shared mailbox Outlook access denied fix 2025"
   └────┬────┘
        │
4. Agent synthesises response using:
   - System prompt structure (Summarise / Causes / Steps / Verify / Escalate)
   - Model knowledge (Microsoft 365 / Exchange internals)
   - Web search results (latest KB articles)
        │
5. Structured response returned to client
```

---

## What's Not In Scope (Yet)

| Feature | Status |
|---|---|
| Knowledge Base grounding (internal runbooks) | Not connected |
| Memory (session persistence) | Available in Foundry, not enabled |
| Teams channel integration | Endpoint available, not published |
| Multi-agent orchestration (A2A) | Endpoint available, not configured |
| Fine-tuning | Not applied — base grok-4.3 used |
| Evaluation dataset | Not yet created |

---

## Security Considerations

- Agent identity is a **managed service principal** — no stored secrets
- Endpoint access is gated by **Azure RBAC**
- Web Search routes data through Bing — review [Microsoft's compliance guidance](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/use-your-data) before using in regulated environments
- Principal IDs and client IDs in `agent_config.yaml` should be **redacted** in public repositories

---

## Future Architecture (Planned)

```
User (Teams)
     │
     ▼
Teams Bot Framework
     │
     ▼
Azure AI Foundry — itsupport Agent
     ├── Web Search (Bing)
     ├── Knowledge Base (internal IT runbooks)
     └── Memory (session context)
```
