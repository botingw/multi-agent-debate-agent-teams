# Phase 1 Research: Feature Comparison
# Claude Code Agent Teams vs LangGraph/LangChain

## Part A: Claude Code Agent Teams Primitives Inventory

### A1. Team Lifecycle Management

| Primitive | Description |
|---|---|
| **TeamCreate** | Creates a named team (`team_name` parameter). Establishes shared communication and task files under `.claude/teams/<team_name>/`. Each agent gets an independent context window. |
| **TeamDelete** | Tears down the team, removing shared state files. |
| **Agent Spawning** | Team lead spawns agents sequentially or in parallel. Each agent is a fully independent Claude session with its own context. Spawn prompts define the agent's role and initial instructions. |
| **Agent Idle State** | Agents go idle when waiting for messages. This is normal behavior, not inaction. Idle agents consume no compute. |
| **Agent Shutdown** | Graceful shutdown via `SendMessage` with `type: "shutdown_request"`. The target agent can approve or reject via `type: "shutdown_response"`. |

### A2. Communication Primitives (SendMessage)

| Message Type | Description |
|---|---|
| **message** (P2P direct) | Send a message to a single specific teammate by name. Requires `recipient`, `content`, `summary` fields. This is the primary communication primitive. |
| **broadcast** | Send the same message to ALL teammates at once. Expensive (N teammates = N deliveries). Reserved for critical team-wide announcements only. |
| **shutdown_request** | Request a specific teammate to gracefully shut down. Teammate receives the request and can approve or reject. |
| **shutdown_response** | Respond to a shutdown request. `approve: true` terminates the agent. `approve: false` with a reason continues work. Requires `request_id`. |
| **plan_approval_response** | Approve or reject a teammate's plan when that teammate has `plan_mode_required` set. Requires `request_id`, `recipient`, `approve`, and optional `content` for feedback. |

### A3. Task Management Primitives

| Primitive | Description |
|---|---|
| **TaskCreate** | Create a task with `subject`, `description`, `activeForm`. Tasks are created with status `pending` and no owner. Supports `metadata` field. |
| **TaskUpdate** | Update task status (`pending` -> `in_progress` -> `completed`, or `deleted`). Can also update `subject`, `description`, `activeForm`, `owner`, `metadata`. Supports dependency management via `addBlocks` and `addBlockedBy`. |
| **TaskList** | List all tasks with summary info: `id`, `subject`, `status`, `owner`, `blockedBy`. Used to find available work and check progress. |
| **TaskGet** | Retrieve full task details by ID, including `description`, `blocks`, `blockedBy`. |
| **Task tool with team_name** | Delegates work to a subagent within the team context. The `team_name` parameter scopes the subagent to the team's shared state. |

### A4. Shared Task List Mechanism

- All agents in a team share a single task board (stored under `.claude/teams/<team_name>/`)
- Any agent can read any task via TaskList/TaskGet
- Agents claim tasks by setting `owner` to their name via TaskUpdate
- Task dependencies (`addBlockedBy`) model convergence points: downstream tasks auto-unblock when all upstream tasks complete
- TaskUpdate is the most reliable way to communicate progress (more reliable than chat messages)

### A5. Agent Communication Patterns

| Pattern | Description |
|---|---|
| **P2P Direct Messaging** | Agents message each other directly without routing through the team lead. Primary communication mode. |
| **Broadcast** | One-to-all messaging for critical announcements. Expensive and used sparingly. |
| **CC Pattern** | Agents send substantive messages to their direct counterpart AND copy the coordinator. Not a built-in primitive but a protocol convention. |
| **ACK-before-response** | Protocol rule: send "Received, reviewing now" before composing a substantive reply. Prevents crossed messages and premature follow-ups. |
| **Turn-taking** | One party sends a substantive message; the other must ACK and respond before the first sends another. No second message before receiving a response to the first. |
| **Inbox mechanism** | Every agent has its own inbox; other agents write messages into it. Messages are delivered automatically. |

### A6. Constitution File Pattern

- A `MISSION_CONTEXT.md` file in the project root serves as the single source of truth
- All agents must read this file as their first step
- Contents: Objective, Architecture/Context, Hard Constraints per Role, Communication Protocol, Definition of Done (with owners), Prohibitions
- When agents disagree, they refer back to this file to settle disputes
- This is NOT enforced by the system; it is a convention that agents follow because their spawn prompt instructs them to

### A7. Shared Memory / Scratchpad

- `.claude/scratchpad/` directory that all agents can read and write to
- Agent A writes output to a scratchpad file, then notifies Agent B to read it
- Avoids pasting full content into messages (saves tokens, reduces context consumption by ~60%)
- Files are persistent across the session; any agent can read any file at any time

### A8. Permission / Role Model

- Roles are assigned via spawn prompts and the Constitution File (not enforced by system-level permissions)
- Each agent receives a system prompt defining its role, responsibilities, and constraints
- The team lead is the main terminal session; it does not write code but decomposes tasks and assigns work
- There is NO system-level enforcement of role boundaries. An agent instructed to "only review" could still write code. Enforcement is purely prompt-based.
- `plan_mode_required` can be set on agents to require plan approval before execution

### A9. Environment and Operational Features

- Feature flag: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` to enable
- Shared state stored under `.claude/teams/` directory
- tmux/Zellij for monitoring multiple agents simultaneously
- Cost monitoring: `claude cost --limit $N`
- Each agent has independent context window (no mutual interference)

---

## Part B: LangGraph/LangChain Multi-Agent Capabilities

### B1. StateGraph: Core Orchestration Primitive

- **StateGraph** is the fundamental building block. Defines a workflow as nodes (functions) connected by edges.
- **Node definition**: Any Python function that takes state and returns state updates. Nodes can be LLM calls, tool calls, or entire subgraphs.
- **Edge routing**: Static edges (`add_edge`) define fixed transitions. Conditional edges (`add_conditional_edges`) route based on state values or function return values.
- **Conditional edges**: A router function inspects state and returns the name of the next node. Supports multiple branches.
- **Entry point**: `set_entry_point()` or `add_edge(START, "node_name")`.
- **Terminal**: `add_edge("node_name", END)`.
- **Compile**: `builder.compile()` produces an executable graph. Can include a checkpointer for persistence.

### B2. Node-to-Node State Passing

- All nodes share a single **typed state object** (TypedDict or MessagesState).
- Nodes read from state, perform work, and return a dictionary of state updates.
- **Reducers** define how concurrent updates merge (e.g., appending to a list vs. overwriting).
- State is passed automatically between nodes via the graph's internal mechanism. There is no explicit "send message" — nodes communicate by reading/writing shared state.
- **MessagesState**: A pre-built state class with a `messages` list, commonly used for chat-based workflows.

### B3. LangGraph Supervisor Pattern

- **`create_supervisor`** from `langgraph_supervisor` library: Creates an LLM-powered coordinator that routes tasks to specialized worker agents.
- Supervisor delegates tasks to workers; workers communicate exclusively with the supervisor (NOT P2P).
- Supports multiple hierarchical levels (supervisors of supervisors).
- **Two implementation approaches:**
  1. **Agents as Nodes**: Workers are distinct graph nodes. Full state is passed to each worker (pro: full context; con: token-heavy).
  2. **Agents as Tools** (modern production standard): Workers are wrapped as tool functions. Supervisor calls them like tools. Only the specific request is passed (pro: token-efficient; con: workers lack full conversation context).
- The supervisor inspects shared state (e.g., `next_agent` field) and routes via conditional edges.

### B4. Interrupt / Human-in-the-Loop

- **`interrupt()` function**: Programmatically pauses graph execution inside a node's logic. Raises a `GraphInterrupt` exception.
- When interrupted, current state is saved via the checkpointer. Execution can resume hours or days later.
- **Resume**: `graph.invoke(Command(resume="value"), thread_config)` — passes human input back.
- **`Command` object**: Supports dynamic routing (`Command(goto="node_name")`) and state updates.
- **Interaction patterns**: Approve/reject workflows, state review and editing (`graph.update_state(config, values)`), tool argument validation.
- **Static breakpoints**: `interrupt_before` / `interrupt_after` on specific nodes (older approach).
- **Dynamic interrupts**: `interrupt(payload)` inside node logic based on runtime conditions (modern approach).
- **Idempotency requirement**: When resuming, the entire node re-executes from the beginning. Logic before `interrupt()` must be idempotent.

### B5. Persistent Memory / Checkpointing

- **Checkpointer**: Saves state snapshots at every "super-step" (between node transitions).
- **Thread ID**: Unique label for each execution run. Required for persistence.
- **MemorySaver**: In-memory checkpointer for development/demos.
- **Production checkpointers**: PostgresSaver, RedisSaver for durable persistence across restarts.
- **State history**: `graph.get_state_history(config)` returns all intermediate snapshots (time travel).
- **Fault tolerance**: If a workflow crashes, it resumes from the last checkpoint (not from scratch).
- **State inspection**: `graph.get_state(config)` returns the current state for any thread.

### B6. Short-Term vs Long-Term Memory

- **Short-Term (Checkpointer)**: Scoped to a `thread_id`. Enables fault tolerance and HITL. Lost if a new thread starts.
- **Long-Term (Store interface)**: `InMemoryStore` / `PostgresStore`. Survives across threads and conversations. Supports namespacing (`(user_id, "memories")`) and semantic search on stored data.

### B7. Parallel Agent Execution

- **Fan-out pattern**: Multiple edges from a single node to multiple destination nodes. The graph auto-detects this and executes destinations concurrently in a "superstep."
- **Superstep**: An execution unit grouping nodes that run concurrently. All must complete before the graph proceeds.
- **Reducers**: Required when parallel nodes update the same state key (to merge updates properly).
- **`max_concurrency`**: Configuration parameter to limit how many nodes run at once.
- **Map-Reduce via Send API**: `Send("node_name", state)` dynamically creates parallel tasks at runtime. Number of tasks determined by state, not fixed at design time.
- **`defer=True`**: Parameter on `add_node()` to delay a node's execution until all pending tasks complete (synchronization barrier).
- **Error handling in supersteps**: If one parallel node fails, the entire superstep fails atomically. With checkpointing, only failing branches retry on resume.

### B8. Subgraphs (Modular Agent Architecture)

- Complete, self-contained graphs embedded as nodes within a parent graph.
- **Shared state subgraphs**: Parent and child share state keys. Communication is automatic.
- **Isolated state subgraphs**: Child has its own schema. Requires explicit state transformation at boundaries.
- Each subgraph can have its own checkpointer for independent memory.
- Subgraph state accessible via `graph.get_state(config, subgraphs=True)` (only when interrupted).

### B9. Tool-Calling Agents

- **`create_react_agent`** (being replaced by `create_agent`): Pre-built agent that uses ReAct pattern (reason + act loop).
- Agents are equipped with tools (Python functions decorated with `@tool`).
- **ToolNode**: A graph node that executes tool calls requested by the LLM.
- Tools can themselves be other agents (Agents-as-Tools pattern).
- Tool routing: The LLM decides which tool to call based on the tool's description and the current task.

### B10. Built-in Agent Communication Primitives

- **LangGraph has NO built-in equivalent to SendMessage.** There is no P2P direct messaging between agents.
- Agent "communication" happens exclusively through shared state mutations. Agent A writes to state; Agent B reads from state.
- The **Supervisor pattern** is hub-and-spoke: workers talk to the supervisor, not to each other.
- The **`Command(goto="node")`** object can route execution to a specific node with state updates, but this is control flow, not messaging.
- There is no broadcast mechanism. There is no inbox per agent. There is no message delivery notification.

---

## Feature Comparison Table

| # | Claude Code Agent Teams Feature | LangGraph/LangChain Equivalent | Status | Gap Notes |
|---|---|---|---|---|
| 1 | **TeamCreate** (named team, shared state under `.claude/teams/`) | `StateGraph` compilation with shared state schema + checkpointer | **Partial** | LangGraph creates a graph, not a "team." No concept of a named team that agents join dynamically. The graph topology must be defined at design time; agents cannot be added/removed at runtime. |
| 2 | **TeamDelete** | No direct equivalent | **No Equivalent** | LangGraph graphs are compiled objects. There is no "delete team" operation. Cleanup is manual. |
| 3 | **Agent Spawning** (independent context per agent) | `add_node()` for static nodes; subgraphs for isolated agents; `Send()` for dynamic spawning | **Partial** | Nodes are functions, not independent LLM sessions with their own context windows. Subgraphs with isolated state and separate checkpointers come closest, but they still share a parent graph's execution model. True independent context windows (like separate Claude sessions) do not exist in LangGraph. |
| 4 | **SendMessage (P2P direct)** | Shared state read/write | **No Equivalent** | LangGraph has no direct agent-to-agent messaging. Agents communicate only through shared state. There is no concept of a named recipient, message delivery, or inbox. Fundamental architectural difference: Claude Code uses message-passing concurrency; LangGraph uses shared-state concurrency. |
| 5 | **SendMessage (broadcast)** | No equivalent | **No Equivalent** | No broadcast primitive. All nodes that read shared state will see updates, but there is no targeted "send to all" mechanism with delivery semantics. |
| 6 | **SendMessage (shutdown_request/response)** | No equivalent | **No Equivalent** | No graceful agent shutdown negotiation. Graph execution is controlled by edges and the END node, not by inter-agent negotiation. An agent cannot refuse to shut down. |
| 7 | **SendMessage (plan_approval_response)** | `interrupt()` + `Command(resume=)` for human approval; no agent-to-agent approval | **Partial** | LangGraph's interrupt/resume is designed for human-in-the-loop, not agent-to-agent plan approval. An agent cannot programmatically send a plan to another agent for approval and receive a structured response. Could be simulated by writing a plan to state, interrupting, and having another node (or human) resume. |
| 8 | **TaskCreate** | Custom state fields (e.g., `tasks: list[dict]`) | **No Equivalent** | No built-in task management system. Would need to be implemented as custom state logic. |
| 9 | **TaskUpdate** (status, owner, dependencies) | Custom state reducers | **No Equivalent** | No built-in task status tracking, ownership, or dependency management. `addBlockedBy` dependency resolution has no analog. |
| 10 | **TaskList / TaskGet** | Custom state queries | **No Equivalent** | No built-in task board. Would need custom implementation within the state schema. |
| 11 | **Task tool with team_name** (delegate to subagent) | Subgraph invocation or Agents-as-Tools pattern | **Partial** | LangGraph supports calling subgraphs or agent-tools, but there is no concept of scoping a delegation to a named team's shared state. |
| 12 | **Shared Task List** (agents claim tasks, track dependencies) | Shared state with custom task schema | **No Equivalent** | Must be built from scratch. LangGraph's shared state could hold a task list, but the claiming mechanism (optimistic locking, ownership) and dependency resolution (`addBlockedBy` auto-unblock) would need custom implementation. |
| 13 | **Shared Scratchpad** (`.claude/scratchpad/` file I/O) | Shared state dictionary; or external file storage via tools | **Partial** | LangGraph state serves as an in-memory scratchpad. However, Claude Code's scratchpad is file-based (agents read/write actual files on disk), which provides persistence beyond graph execution and allows arbitrarily large artifacts. LangGraph state is limited by memory and context window. External file I/O could be added via tools. |
| 14 | **Constitution File** (MISSION_CONTEXT.md) | System prompts per node/agent | **Partial** | LangGraph agents get system prompts, but there is no single-source-of-truth file that all agents read. Each agent's prompt is defined separately. A shared document could be loaded into state at graph start, but the "living constitution" pattern (agents re-read it during disputes) is not native. |
| 15 | **Agent Lifecycle** (spawn, idle, shutdown negotiation) | Graph execution lifecycle (start, pause/interrupt, end) | **Partial** | LangGraph has start/interrupt/resume/end. But agents do not have independent lifecycles. They execute when the graph routes to them and stop when they return. There is no "idle" state where an agent waits for messages. There is no shutdown negotiation. |
| 16 | **Permission/Role Model** (prompt-based role enforcement) | System prompts with role instructions | **Direct Equivalent** | Both systems enforce roles via prompts, not system-level permissions. Neither has true RBAC. LangGraph can additionally restrict tool access per node (a node only sees the tools it was given). |
| 17 | **Independent Context Windows** (each agent = separate Claude session) | Subgraphs with isolated state | **Partial** | Subgraphs can have isolated state, but within a single graph execution they share a thread. True independent LLM sessions (like separate Claude Code processes) require running multiple graph instances or external orchestration. |
| 18 | **P2P Mesh Communication** (any agent can message any other) | Hub-and-spoke via Supervisor; or custom state channels | **No Equivalent** | LangGraph's Supervisor pattern is explicitly hub-and-spoke (workers talk to supervisor only). There is no built-in mesh/P2P topology. Could be simulated with a shared `messages` state key where agents write addressed messages and poll for their own, but this lacks delivery guarantees and real-time notification. |
| 19 | **ACK-before-response / Turn-taking protocol** | No built-in protocol | **No Equivalent** | Graph execution order is determined by edges, not by inter-agent negotiation. Turn-taking is implicit in graph topology (edges define who goes next). There is no need for ACK because execution is synchronous within the graph. |
| 20 | **Cost Monitoring** (`claude cost --limit`) | LangSmith tracing; custom token counting | **Partial** | LangSmith provides tracing and cost visibility. Custom token budgets can be implemented per node. But there is no single built-in cost limit command equivalent to `claude cost --limit`. |
| 21 | **Conditional Edge Routing** | `add_conditional_edges()` with router function | **Direct Equivalent** | LangGraph's conditional edges are a core primitive. A router function inspects state and returns the next node name. Functionally equivalent to how Claude Code's team lead decides which agent to activate next. |
| 22 | **Checkpointing / State Persistence** | `MemorySaver`, `PostgresSaver`, `RedisSaver` | **Direct Equivalent** | LangGraph's checkpointing is a first-class feature. Saves state at every super-step. Supports fault tolerance, time travel, and resumption. This is arguably more mature than Claude Code's file-based persistence. |
| 23 | **Human-in-the-Loop** | `interrupt()` + `Command(resume=)` | **Direct Equivalent** | LangGraph was built with HITL as a first-class citizen. Supports approve/reject, state editing, and tool argument validation. More flexible than Claude Code's approach (which relies on the user interacting with the team lead terminal). |
| 24 | **Parallel Execution** | Fan-out edges, supersteps, Send API, `max_concurrency` | **Direct Equivalent** | LangGraph supports both static parallelism (fan-out) and dynamic parallelism (Send API / map-reduce). Superstep model ensures synchronization. |
| 25 | **Loop Detection / Stop-Loss** | Max iterations config; custom node logic | **Partial** | LangGraph supports `recursion_limit` on graph compilation. Custom stop conditions can be coded into conditional edges. But there is no built-in "loop detection" that identifies circular arguments between agents. |
| 26 | **Groupthink Detection** | No equivalent | **No Equivalent** | This is a meta-level concern about agent behavior quality. Neither system has automated groupthink detection. In Claude Code, the team lead monitors for this manually. |

---

## Summary Statistics

| Status | Count |
|---|---|
| **Direct Equivalent** | 5 (Permission/Role Model, Conditional Routing, Checkpointing, HITL, Parallel Execution) |
| **Partial** | 10 (TeamCreate, Agent Spawning, plan_approval, Task delegation, Scratchpad, Constitution File, Agent Lifecycle, Independent Contexts, Cost Monitoring, Stop-Loss) |
| **No Equivalent** | 11 (TeamDelete, P2P Messaging, Broadcast, Shutdown Negotiation, TaskCreate, TaskUpdate, TaskList/TaskGet, Shared Task List, Mesh Communication, ACK/Turn-taking, Groupthink Detection) |

---

## Key Architectural Differences

### 1. Communication Model: Message-Passing vs Shared-State
- **Claude Code Agent Teams**: Message-passing concurrency. Agents are independent processes with inboxes. They send discrete messages to named recipients. This enables P2P mesh topology.
- **LangGraph**: Shared-state concurrency. All nodes read/write a single state object. "Communication" is implicit through state mutations. This naturally produces hub-and-spoke (Supervisor) topology.

This is the most fundamental architectural difference. Claude Code's P2P messaging is not just a feature — it enables patterns like the CC protocol, broadcast, shutdown negotiation, and real-time collaboration between agents. LangGraph's shared-state model is fundamentally different and cannot easily replicate message-passing semantics.

### 2. Agent Independence: Processes vs Functions
- **Claude Code**: Each agent is an independent Claude session (separate process, separate context window, separate memory).
- **LangGraph**: Each "agent" is a function (node) within a single graph execution. Subgraphs provide some isolation but still share the parent's execution thread.

### 3. Dynamism: Runtime vs Design-Time
- **Claude Code**: Agents can be spawned and shut down at runtime. The team composition can change during execution.
- **LangGraph**: Graph topology is fixed at compile time. The Send API allows dynamic task spawning, but the set of node types is fixed. You cannot add a new type of agent to a running graph.

### 4. Task Management: Built-in vs Build-Your-Own
- **Claude Code**: First-class TaskCreate/TaskUpdate/TaskList/TaskGet primitives with status tracking, ownership, and dependency management.
- **LangGraph**: No built-in task management. Must be implemented as custom state logic.

---

## Sources

### Part A (Claude Code Agent Teams)
- `/Users/wangbo-ting/.claude/skills/agent-teams-advisor/SKILL.md`
- `/Users/wangbo-ting/.claude/skills/agent-teams-advisor/references/intro.md`
- `/Users/wangbo-ting/.claude/skills/agent-teams-advisor/references/best-practices.md`
- `/Users/wangbo-ting/.claude/skills/agent-teams-advisor/references/best-scenarios.md`
- `/Users/wangbo-ting/.claude/skills/agent-teams-advisor/references/topology-overview.md`
- `/Users/wangbo-ting/.claude/skills/debate-teams/references/agent-roles.md`
- SendMessage tool documentation (system prompt)
- TaskCreate/TaskUpdate/TaskList/TaskGet tool documentation (system prompt)

### Part B (LangGraph/LangChain)
- LangGraph Supervisor library announcement (LangChain changelog, Feb 2025)
- "Building Intelligent Multi-Agent Systems with LangGraph" (Sheesikram, Dec 2025)
- "Different Ways to Create Supervisor Agents Using Langgraph" (Chaopeter Yang, Feb 2026)
- "Persistence in LangGraph: Building AI Agents with Memory" (Feroz Khan, Aug 2025)
- "Architecting Human-in-the-Loop Agents" (Burak Degirmencioglu, Dec 2025)
- "Making it easier to build human-in-the-loop agents with interrupt" (LangChain blog, Dec 2024)
- "Scaling LangGraph Agents: Parallelization, Subgraphs, and Map-Reduce" (Lina Faik, Nov 2025)
- "LangGraph in Practice: Orchestrating Multi-Agent Systems" (Valentina Vianna, Nov 2025)
