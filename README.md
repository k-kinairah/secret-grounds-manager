<p align="center">
  <img src="./docs/readme-assets/secret-grounds-header.svg" width="100%" alt="Secret Grounds — Gaming café management and voice-assisted operations"/>
</p>

**Secret Grounds** is the management system for a real internet and gaming café in the Philippines. It brings together the operations of 15 customer PCs, walk-in and member time, cash payments, sales, and the cashier on duty.

The system combines a FastAPI backend, a Next.js cashier dashboard, and a real-time Windows PC client. Its **Shift Assistant**, built as an Alexa+ / Amazon hackathon project, adds voice-based access to shop information and staff-approved actions.

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#shift-assistant">Shift Assistant</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#run-the-demo-windows">Run the demo</a> ·
  <a href="#tests">Tests</a>
</p>

## Cashier dashboard

<p align="center">
  <a href="./docs/readme-assets/cashier-dashboard.webp"><img src="./docs/readme-assets/cashier-dashboard.webp" width="100%" alt="Actual Secret Grounds cashier dashboard with PC status, sessions, operator and sales overview; personal and sales details redacted"/></a>
</p>

<sub>Actual application screenshot. Customer/operator names and the shift sales amount have been masked for privacy.</sub>

## Features

| Area | Capabilities |
| --- | --- |
| PC management | Real-time availability and session monitoring across 15 customer PCs; remote commands and per-PC acknowledgement. |
| Sessions & billing | Walk-in and member time, session timers, payment handling and time extensions. |
| Membership | Member management and customer-side member login. |
| Shift operations | Sales tracking, operator on duty, handover notes, and read-only cash-drawer checking through the assistant. |
| AI assistance | Push-to-talk queries, contextual shop answers, and prepared actions with explicit confirmation. |

## System components

| Component | Technologies | Responsibility |
| --- | --- | --- |
| `server/` | FastAPI, SQLite | Sessions, payments, members, sales, remote PC commands. |
| `dashboard/` | Next.js | PC grid, sessions, memberships, sales, operator on duty, staff voice interface. |
| `client/` | PC client, WebSocket | Lock screen, session timer, member login, and backend-issued commands. |
| `assistant/mcp_server/` | Model Context Protocol (MCP) | Read-only shop tools and action proposals. |
| `assistant/agent/` | [Strands Agents](https://strandsagents.com), Claude Haiku 4.5 on Amazon Bedrock | Conversation, handover notes, drawer check, and agent orchestration. |

## Shift Assistant

Built for the Alexa+ / Amazon hackathon, the Shift Assistant lets staff query and operate the shop through voice. Staff hold the microphone button or Spacebar, ask a question, and hear the answer.

| Example request | What the assistant does |
| --- | --- |
| "How are we doing today compared to yesterday?" | Reads sales information. |
| "Which sessions are running out soon?" | Reads active session information. |
| "Who's on PC 7?" | Reads PC and session information. |
| "Any notes from the last shift?" | Retrieves handover notes. |
| "Check my drawer" | Performs a read-only cash check against amounts collected while on duty. |
| "Send PC 1 a message: your food is ready." | Prepares a message for staff confirmation. |
| "Add one hour to PC one." | Prepares a time extension for staff confirmation. |
| "Tell everyone we close in fifteen minutes." | Prepares an announcement for staff confirmation. |

### Human approval and action boundaries

**The model cannot execute an action by itself.**

1. A staff member makes a voice or text request.
2. The agent retrieves shop information through MCP read tools, or uses a `propose_*` tool to prepare an action.
3. The MCP server calls the backend using a read-only, GET-only token.
4. A proposed action appears in the dashboard with **Confirm** and **Cancel** controls.
5. Only a staff member's confirmation runs it, using their own login.
6. The final response reports what each PC actually acknowledged, including failures.

Example: *"Shown on 13 of 15 PCs. PC-01 got it but couldn't show it: …"*

The assistant's dashboard page (`/assistant`) uses browser speech recognition and speech output, live “Checking: …” chips, confirm/cancel cards, handover notes and an “On duty” card.

See [assistant/README.md](assistant/README.md) for the tools, safety rules, configuration, tests, and two-PC filming guidance.

### Shift Assistant in action

The following captures show the actual application interface. Personal details, handover notes, and sensitive financial amounts are hidden. Each image illustrates a separate example of the workflow.

**01 — Query live shop information**

<p align="center">
  <a href="./docs/readme-assets/assistant-conversation.webp"><img src="./docs/readme-assets/assistant-conversation.webp" width="100%" alt="Shift Assistant answering a question about active PC sessions, with a tool status chip and voice controls"/></a>
</p>

The assistant checks active sessions and answers in conversational language. The interface shows the tool consulted, along with voice controls and shift context.

**02 — Prepare an action for human approval**

<p align="center">
  <a href="./docs/readme-assets/confirm-card.webp"><img src="./docs/readme-assets/confirm-card.webp" width="100%" alt="Add-time confirmation card showing the target PC, package, cost and Confirm or Cancel choices"/></a>
</p>

A proposed extension displays the target PC, duration and billing impact before staff decide. This screenshot shows a pending proposal, not an executed action.

**03 — Display a customer PC announcement**

<p align="center">
  <a href="./docs/readme-assets/announcement-popup.webp"><img src="./docs/readme-assets/announcement-popup.webp" width="62%" alt="Secret Grounds PC client displaying a closing-time announcement"/></a>
</p>

A separate announcement example shows the message as it appears on the customer PC client.

**04 — Read-only drawer reconciliation**

<p align="center">
  <a href="./docs/readme-assets/drawer-check.webp"><img src="./docs/readme-assets/drawer-check.webp" width="100%" alt="Shift Assistant comparing counted cash with expected collections; amounts redacted"/></a>
</p>

The assistant asks for the counted cash, compares it with expected collections, and reports discrepancies without changing payment records.

## Architecture

### Read and proposal path

```mermaid
flowchart LR
    Browser["Browser /assistant<br/>Voice + text"] --> Dashboard["Next.js dashboard server<br/>Checks staff login"]
    Dashboard --> Agent["Strands Agent :8781"]
    Agent --> Bedrock["Claude Haiku 4.5<br/>Amazon Bedrock"]
    Agent --> MCP["MCP server :8765"]
    MCP -->|"GET-only token"| API["FastAPI backend :8000"]
    API --> DB[("SQLite")]
    API <-->|"WebSocket"| PCs["Customer PC clients"]
```

### Staff-approved action path

```mermaid
flowchart LR
    Proposal["Agent prepares action"] --> Card["Dashboard confirmation card"]
    Card --> Decision{"Staff decision"}
    Decision -->|"Cancel"| Stop["No action"]
    Decision -->|"Confirm"| Server["Dashboard server<br/>Operator's own login"]
    Server --> Backend["FastAPI backend"]
    Backend <-->|"Commands + acknowledgements"| Clients["PC clients"]
    Backend --> Result["Actual per-PC delivery results"]
```

The diagrams represent the provided implementation: the MCP token is read-only, and confirmed action execution uses the operator's own login through the dashboard server. The model does not bypass that approval route.

## Run the demo (Windows)

The demo runs on your PC using **fresh, fake shop data**. It never touches a real shop database, and the live ports (18001/3001) are never used.

### Prerequisites

- Windows
- [Python 3.14](https://www.python.org/downloads/) (`py -3.14`)
- [Node.js 24](https://nodejs.org/)
- Git
- Chrome or Edge
- An **Amazon Bedrock API key** with access to Claude Haiku 4.5

### 1. One-time setup

Clone the repository if needed:

```powershell
git clone https://github.com/k-kinairah/secret-grounds-manager.git
cd secret-grounds-manager
```

From the repository root, open PowerShell. This creates three virtual environments and installs the dashboard dependencies:

```powershell
py -3.14 -m venv .venv; .\.venv\Scripts\python.exe -m pip install -r server\requirements.txt
cd assistant\mcp_server; py -3.14 -m venv .venv; .\.venv\Scripts\python.exe -m pip install -r requirements.txt; Copy-Item .env.example .env; cd ..\..
cd assistant\agent; py -3.14 -m venv .venv; .\.venv\Scripts\python.exe -m pip install -r requirements.txt; Copy-Item .env.example .env; cd ..\..
cd dashboard; npm ci; cd ..
```

### 2. Configure the assistant

Both `.env` files are gitignored. **Never commit your credentials.**

In `assistant\mcp_server\.env`, set `SG_ASSISTANT_TOKEN` to a long random value. Generate one with:

```powershell
py -3.14 -c "import secrets; print(secrets.token_urlsafe(32))"
```

In `assistant\agent\.env`, configure the Bedrock provider and AU cross-region inference profile:

```dotenv
SG_AGENT_PROVIDER=bedrock
SG_AGENT_BEDROCK_REGION=ap-southeast-2
SG_AGENT_MODEL_ID=au.anthropic.claude-haiku-4-5-20251001-v1:0
AWS_BEARER_TOKEN_BEDROCK=<your Bedrock API key>
```

### 3. Start the demo

```powershell
powershell -ExecutionPolicy Bypass -File assistant\demo\start-demo.ps1
```

Allow 2–4 minutes while the script seeds a busy week of demo data and the dashboard compiles. It then opens `http://127.0.0.1:3000/assistant`.

### 4. Sign in and try the assistant

On the “Who's in charge right now?” screen, sign in as:

- **Demo operator:** Tyrone
- **Demo password:** `sg-demo-2026`

This password exists only in the throwaway demo database.

Allow microphone access. Hold the microphone button or Spacebar to speak, or use the text interface. Try a read-only question, then propose a message and accept or cancel its confirmation card.

### 5. Stop the demo

```powershell
powershell -ExecutionPolicy Bypass -File assistant\demo\stop-demo.ps1
```

Optional switches for `start-demo.ps1`:

| Switch | Purpose |
| --- | --- |
| `-Lan` | Film with a second PC. |
| `-NoFakePcs` | Disable simulated PCs. |
| `-NoBrowser` | Skip opening the browser. |
| `-ForcePopupFailure` | Demonstrate an honest delivery failure. |

Full instructions: [assistant/README.md — Run the demo in one command](assistant/README.md#run-the-demo-in-one-command).

## What's real and what's simulated in the demo

| Real | Simulated |
| --- | --- |
| Backend, MCP server, agent and dashboard: the same code as the shop. | Shop data: 24 fake members, a week of fake sales, and fake sessions generated through the backend into a new database. |
| Claude Haiku 4.5 on Amazon Bedrock: every answer is a live model call. | PC-02 through PC-15: `assistant/demo/fake_pcs.py` connects as real clients do and reports its simulated acknowledgements honestly (for example, "displayed (simulated PC)" or "received (simulated PC, test mode: nothing powered off)"). |
| **PC-01:** the real Secret Grounds client on this laptop in test mode. Messages and announcements pop up; added time changes its timer. | Power commands: in test mode nothing is ever shut down or restarted. |
| Confirm-before-acting flow and per-PC delivery results. | Demo data and the simulated client environment. |

## Suggested demonstration

For a short technical walkthrough:

1. Open the cashier dashboard and show the PC grid, sessions and membership tools.
2. On the assistant page, ask about sales or sessions.
3. Prepare a message or a time extension and show the confirmation card.
4. Cancel a proposal to demonstrate that nothing runs without approval.
5. Confirm a new action and show the real per-PC acknowledgement.
6. Explain which components are live and which data or clients are simulated in the demo.

## Tests

- Backend and client smoke tests: `tests/` (`.\.venv\Scripts\python.exe tests\smoke_*.py`).
- MCP server and agent: pytest suites.
- Dashboard: `npx tsx` tests.

See [assistant/README.md — Tests](assistant/README.md#tests).

## Project links

- [Detailed Shift Assistant documentation](assistant/README.md)
- [Developer GitHub profile](https://github.com/k-kinairah)
- [Portfolio](https://cinie.vercel.app)
