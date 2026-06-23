# Mobius · AgenticOS

> [!NOTE]
> An enterprise-grade AgenticOS for real project collaboration.
> Not an assistant — a self-evolving production system that grows around your needs.

---

## Table of Contents

- [Overview](#overview)
- [Key Outcomes](#key-outcomes)
- [Capabilities](#capabilities)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Configuration](#configuration)
- [Project Layout](#project-layout)
- [Code Map](#code-map)
- [Assistant & Tours](#assistant--tours)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

Mobius puts projects, tasks, execution sessions, context, and run history into a single workstation. Agents don't just answer questions; they enter code and business environments to ship, verify, deliver, and iterate.

Most agents stop at the conversation. Mobius reabsorbs code, knowledge, Memory, Skill, Extension, and research outcomes back into system capability. It builds products for you, and uses those products to rebuild itself.

```mermaid
flowchart LR
    A[An idea] --> B[Project<br/>Context container]
    B --> C[Issue<br/>Goal & acceptance]
    C --> D[Session<br/>Real execution]
    D --> E[Tests · Verify · Deliver]
    E --> F[Products · Tools · Research]
    F --> G[Memory · Skill · Extension]
    G -. Deposits back .-> B
```

> [!IMPORTANT]
> Mobius itself lives as a normal project (`imac-self-develop`). Platform improvements go through the same Issue / Session flow as everything else.

---

## Key Outcomes

> [!TIP]
> Three primary ways to put Mobius to work.

### Solo developer / one-person company

Run multiple parallel lines of work. The assistant takes natural-language requests and decomposes them into projects and tasks. Multiple Agent Sessions execute in isolated workspaces; you only confirm at key milestones. With aimux remote compute, agents run on your local hardware—no need to babysit the screen.

### Fast product development with full UI

From requirement to runnable product, entirely in the Web UI. Bundled examples serve as starting points:

| Demo | Description |
|---|---|
| PPT generator | Natural language to presentation |
| Finance news wall | Real-time fetch and visualization |
| JSON visualizer | Interactive browsing of complex structures |
| 3D physics simulation | Physics engine + frontend rendering |

Extensions allow shipping a standalone app with UI and backend logic without modifying the main code.

### Multi-agent research collaboration

Activate Research mode to assemble an agent team. A Chief Researcher plans, multiple assistants run sub-topics in parallel, collaborate asynchronously through a shared blackboard, and aggregate results into a visual research graph. Ideal for tech selection, competitive analysis, literature review.

---

## Capabilities

Seven capabilities along the same production loop.

### 01 · Always-On (`ALWAYS_ON`)

Long-horizon operation is not stretching a single conversation longer; it is letting agents truly enter a project and keep working, verifying, and delivering over weeks.

- Multi-project, day-and-night progress.
- Full message / status / stage result / failure logging.
- Code edits, tests, results, next iteration—inside the bound workspace.
- Stall detection and whipping mechanism.
- Inspect, supplement, take over, or accept at any time.

### 02 · Self-Evolving (`SELF_EVOLVING`)

Three concrete layers:

1. **User-driven** — user requests → system organizes → executes → deposits changes.
2. **Information-driven** — augment from web, docs, and history.
3. **Cognitive-driven** — propose improvements the user hasn't thought of yet.

Code, Memory, Skill, Extension, research findings, and work methods all flow back along the Möbius strip, becoming part of the system itself.

### 03 · Team Workflow (`TEAM_WORKFLOW`)

> [!NOTE]
> The team sees more than "the same project." Every team member's idea is accepted, organized, executed, and handed off through the same pipeline.

- **Context auto-injection** — project background, history, Memory, Skill, and workspace are snapshotted at Session creation.
- **Structured handoff** — summarize progress for the next member or agent.
- **Parallel isolation** — separate workspaces reduce interference.
- **Permission & audit** — centralize visibility, members, permissions, and cross-user operations.

### 04 · Multi-Agent (`MULTI_AGENT`)

The backend uses a tmux-based Agent runtime to host Codex / Claude Code. Sessions record messages, status, run markers, results, and failures. The whipping mechanism detects stalled or slacking agents.

Research scenarios: decomposition → parallel retrieval → evidence aggregation → convergence → research graph → final output. Combat-room scenarios: relay along a product line, parallel attack on hard problems, multi-angle decision analysis, broadcast stage results.

### 05 · Compute Fleet (`COMPUTE_FLEET`)

> [!TIP]
> aimux lets you treat a fleet of remote machines as a single "big machine."

Manage remote compute nodes: register hosts, probe hardware specs, test connectivity.

- Mass data processing and batch regression.
- Mass document parsing, indexing, extraction.
- Enterprise simulation, rendering, experiments.
- Multi-project, multi-line parallel R&D.

### 06 · Human-Friendly (`HUMAN_FRIENDLY`)

XiaoMo is Mobius's unified interaction agent. Understands the current page, Project, Issue, and Session. For ambiguous requests, it proposes candidates before guessing.

### 07 · Product Incubation (`PRODUCT_INCUBATION`)

Outputs are real, iterable assets:

- Pages, tools, and automated apps.
- Research reports, graphs, and decision materials.
- Personal apps, team systems, internal platforms.
- Reusable Skill, Memory, and Extension.

---

## Architecture

```mermaid
flowchart LR
    U[User] --> W[React / Vite Web]
    W --> A[Node.js / Express API]
    A --> D[(SQLite)]
    A --> T[tmux Agent Runtime]
    T --> C[Codex]
    T --> L[Claude Code]
    A --> X[Extension Gateway /ext]
    X --> E[Extension Apps]
    A --> V[code-server]
```

---

## Working Model

The base structure is `Project → Issue → Session`.

- **Project** — Workspace and long-term context container. Binds to a code directory; carries project-level Memory, Skill, Research settings, and context whitelist.
- **Issue** — Clear task unit. Describes goal, scope, constraints, and acceptance criteria.
- **Session** — One real agent execution. Pins model, language, context snapshot, initial instructions, run logs, and final result.

> [!IMPORTANT]
> Creating a Session freezes the current Issue, project context, Skill, and Memory into a snapshot. Later changes to global config do not drift an existing Session's context.

### Memory · Skill · Research

- **Memory** — High-frequency, environment-specific, private or volatile info. Startup commands, deployment caveats, SSH hosts, internal service addresses, API key locations.
- **Skill** — Stable, reusable agent craft. Playwright debugging, image generation techniques, Mobius extension dev specs, research graph generation.
- **Research** — Parallel to Issue. Multi-stage investigation, research graphs, Chief Researcher / Assistant roles. Enabling Research disables the Issue worktree.

### Extension

Extensions live in `mobius/extension/<name>/`. Frontend via project page, backend proxied via `/ext`, data in `${CORE_DATA_PATH}/extension/<name>`. The repo already includes demos for marketing pages, mobile, paper reading, PPT, data viz, mini-games, and business demos.

---

## Quickstart

### Option A · Container (recommended)

```bash
git clone https://github.com/nutshellai-tech/mobius.git
cd mobius

docker build -t imac-mobius-base:latest -f deploy/Dockerfile .
docker build -t imac-mobius-exe:latest .

docker compose up
```

### Option B · Local development

> [!WARNING]
> Requires `tmux`, Node.js `18+`, Python 3, and at least one Agent CLI (Codex or Claude Code).

```bash
git clone https://github.com/nutshellai-tech/mobius.git
cd mobius
cp .env.example .env  # fill API Key, JWT_SECRET, local paths
```

Bootstrap the admin user (once):

```bash
cd mobius
IMAC_BOOTSTRAP_USERS="admin:your-password:admin:Administrator" \
  DB_PATH=<data>/mobius.db \
  WORKSPACE_ROOT=<data>/workspace \
  node scripts/bootstrap-users.js
```

> [!NOTE]
> In container deployments this step runs automatically via `docker-entrypoint.sh`. Local dev requires running it manually once. Format: `id:password:role:display_name`, multiple users separated by `;`.

Launch:

```bash
cd ..
python3 start.py --detach
```

| Service | URL |
|---|---|
| Frontend | `http://localhost:45616` |
| Backend API | `http://localhost:45614` |
| aimux bridge | `http://localhost:45615` |
| VS Code Web | `http://localhost:45617` |

---

## Configuration

| Variable | Purpose |
|---|---|
| `ANTHROPIC_AUTH_TOKEN` | Claude Code Agent Session driver key |
| `ANTHROPIC_BASE_URL` | Agent API endpoint |
| `ASSISTANT_API_KEY` | XiaoMo chat model key |
| `ASSISTANT_API_BASE` | XiaoMo chat endpoint |
| `ASSISTANT_MODEL` | XiaoMo model |
| `JWT_SECRET` | JWT signing secret |
| `APP_DIR` / `DB_PATH` / `WORKSPACE_ROOT` | Local code, DB, and workspace paths |

Generate a `JWT_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

See [API Key Setup](docs/zhipu-key-setup.md) and [.env.example](.env.example) for full details.

---

## Project Layout

```text
mobius/
├── mobius/
│   ├── backend/              # API, Agent backend, routes, services
│   ├── extension/            # Mobius extension apps
│   ├── frontend/             # React / Vite web frontend
│   ├── scripts/              # Bootstrap and maintenance scripts
│   ├── tests/                # Backend and agent tests
│   ├── package.json          # Node.js backend deps
│   └── server.js             # Backend entry
├── deploy/                   # Podman / Compose deployment
├── docs/                     # Design, endpoint, path, ops docs
├── scripts/                  # code-server and migration scripts
├── start.py                  # Local dev launcher
└── Dockerfile
```

---

## Code Map

| Area | Entry |
|---|---|
| Assistant front-end | `mobius/frontend/src/components/assistant-chat.tsx` |
| Assistant back-end | `mobius/backend/routes/assistant.js` |
| Tour controller | `mobius/frontend/src/components/tour-controller.tsx` |
| Driver.js segmented logic | `mobius/frontend/src/services/tour.ts` |
| Generic guided-demo state | `mobius/frontend/src/services/guided-demo.ts` |
| Birthday demo state | `mobius/frontend/src/services/birthday-demo.ts` |
| Import project demo state | `mobius/frontend/src/services/project-import-demo.ts` |
| Context setup demo state | `mobius/frontend/src/services/context-setup-demo.ts` |
| Project / Issue / Session form prefill | `mobius/frontend/src/components/modals.tsx` |
| Session advance guide | `mobius/frontend/src/pages/IssuePage.tsx` |
| Python Agent driver | [mobius/backend/agents_py/README.md](mobius/backend/agents_py/README.md) |

---

## Assistant & Tours

### XiaoMo Assistant

XiaoMo is a global floating assistant. Not a Project or Issue—each user has one persistent user-level Agent Session.

First-time setup: configure model, Skill, Memory. After that, all XiaoMo conversations enter the same persistent session; the frontend refreshes messages and status periodically.

Capabilities:

- Understands the current route, Project, Issue, Session, and visible page contents.
- Searches user-visible Projects and Issues.
- Creates Project / Issue / Session when information is sufficient.
- For ambiguous requests, provides 2–4 clickable candidates instead of guessing.
- "Self-shaping" mode: creates improvement Issues inside the self-evolution project.

> [!CAUTION]
> XiaoMo can create a Session, but will **not** auto-start a business Agent. The user must confirm execution.

### Tour System

Built on Driver.js with stable `data-tour` markers. Frontend segments the full flow by route, visible modal, and local demo state, continuing across pages.

<details>
<summary>Three demo routes</summary>

1. **Birthday Invite Demo** — auto-triggers on first login. Walks through Project → Issue → Session minimal closed loop: create a static birthday page project, create the "make a static birthday invite page" Issue, create the "generate birthday invite page file" Session, guide the user to confirm execution, then clean up.

2. **Import Existing Project Demo** — uses the public TodoMVC repo. Two paths: drag-drop files via VSCode Web, or create an Issue with a Git URL + constraints and let the agent fetch and organize.

3. **Memory / Skill / Remote Compute Demo** — project-level context config. Understands Memory vs Skill, inspects user-level whitelist, adds project Memory, opens aimux authorization, and runs a context-check Session to verify the snapshot.

</details>

Tour state is stored in browser localStorage. Closing, completing, or deleting the demo project ends the corresponding state. Light mode keeps Driver.js's default highlight; dark and purple modes add a light outline to avoid heavy visual interference.

> [!WARNING]
> As of the current code state, the Birthday Invite Demo is wired to first-login auto-trigger. The Import Project Demo and Context Setup Demo have their state models and event listeners in place, but no explicit UI entry on the XiaoMo panel or navigation buttons yet.

---

## Deployment

When pulling from GitLab, use an authorized account or deployment-environment credentials. Do not embed passwords in commands or docs.

**First deploy:**

```bash
git clone -b agent_smart_dev <gitlab-imac-repo-url> imac
cd imac
cp .env.default deploy/.env
cd deploy
podman compose build
podman compose up
```

**Update deploy:**

```bash
cd imac
git pull
cp .env.default deploy/.env
cd deploy
podman compose build
podman compose down
podman compose up
```

On container start, `docker-entrypoint.sh` auto-initializes users from `IMAC_BOOTSTRAP_USERS`. See [deployment notes](deploy/README.md) and [path config](docs/path.md) for volumes and paths.

---

## Roadmap

> [!NOTE]
> As of 2026-06-08, the project overview needs to be updated. The existing README only covered early bootstrap, the whipping mechanism, Memory/Skill, and deployment fragments, missing the following recent implementation:

- ✅ XiaoMo upgraded to a persistent user-level Agent Session with configurable model, Skill, Memory.
- ✅ XiaoMo frontend pushes current page state; backend handles search / create / clarify via tool calls.
- ✅ XiaoMo supports a self-shaping entry, creating Issues inside the self-evolution project.
- ✅ Tour system expanded from a single Birthday Demo into three routes with state models and segmented logic.
- ✅ Tour system supports cross-route / modal segmentation, form prefill, context snapshot explanation, Session completion advance, and demo project cleanup.
- ⚠️ Only the Birthday Demo is wired to first-login auto-trigger; the other two routes still need explicit UI entry points.
- 🔜 Research, extension projects, and special apps should also be reflected in the overview.

---

## License

> [!IMPORTANT]
> Mobius uses a custom **Source-Available license**. Source code may be used for learning, research, education, personal projects, and internal evaluation; any commercial use requires separate authorization. See [LICENSE](LICENSE).

Commercial licensing: `business@nutshellai.cn`
