# Final Investigation Report: Can Claude Code Agent Teams Be Implemented on LangGraph/LangChain?

**Investigation team**: research-specialist, generator, critic, coordinator, synthesizer
**Methodology**: Structured adversarial debate (2 rounds) over a factual research foundation
**Date**: 2026-02-20

---

## Section 1: Claude Code Agent Teams Feature Inventory

The following is the complete set of primitives identified during Phase 1 research, organized by category.

### 1.1 Team Lifecycle Management

| Primitive | Description |
|---|---|
| **TeamCreate** | Creates a named team with shared state under `.claude/teams/<team_name>/`. Each agent gets an independent context window. |
| **TeamDelete** | Tears down the team, removing shared state files. |
| **Agent Spawning** | Team lead spawns agents sequentially or in parallel. Each agent is an independent Claude session with its own context. Spawn prompts define role and instructions. |
| **Agent Idle State** | Agents go idle when waiting for messages. Idle agents consume no compute. |
| **Agent Shutdown** | Graceful shutdown via `shutdown_request`/`shutdown_response` negotiation. Target agent can approve or reject. |

### 1.2 Communication Primitives (SendMessage Types)

| Message Type | Description |
|---|---|
| **message** (P2P direct) | Send to a single named teammate. Primary communication primitive. |
| **broadcast** | Send the same message to all teammates at once. Expensive (N deliveries). Reserved for critical announcements. |
| **shutdown_request** | Request a teammate to gracefully shut down. |
| **shutdown_response** | Approve or reject a shutdown request. Requires `request_id`. |
| **plan_approval_response** | Approve or reject a teammate's plan when `plan_mode_required` is set. |

### 1.3 Task Management Primitives

| Primitive | Description |
|---|---|
| **TaskCreate** | Create a task with subject, description, activeForm. Status starts as `pending`, no owner. |
| **TaskUpdate** | Update status (`pending` -> `in_progress` -> `completed` or `deleted`), owner, metadata, and dependencies via `addBlocks`/`addBlockedBy`. |
| **TaskList** | List all tasks with summary info (id, subject, status, owner, blockedBy). |
| **TaskGet** | Retrieve full task details by ID. |
| **Task tool with team_name** | Delegate work to a subagent scoped to the team's shared state. |

### 1.4 Shared Infrastructure

| Feature | Description |
|---|---|
| **Shared Task List** | All agents share a single task board. Agents claim tasks by setting `owner`. Dependencies (`addBlockedBy`) model convergence points and auto-unblock. |
| **Shared Scratchpad** | `.claude/scratchpad/` directory. Agents write outputs to files and notify others to read. Avoids pasting full content in messages (~60% context savings). |
| **Constitution File** | `MISSION_CONTEXT.md` in project root. Single source of truth for objectives, constraints, roles, communication protocol, DoD, and prohibitions. Convention-based, not system-enforced. |

### 1.5 Permission and Role Model

| Feature | Description |
|---|---|
| **Prompt-based roles** | Roles assigned via spawn prompts and Constitution File. No system-level RBAC enforcement. |
| **plan_mode_required** | Can require agents to get plan approval before execution. |
| **Per-agent tool access** | Each agent has access to the full tool set; restriction is prompt-based only. |

### 1.6 Environment and Operational Features

| Feature | Description |
|---|---|
| **Feature flag** | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` to enable. |
| **Independent context windows** | Each agent is a separate Claude session with its own context window. No mutual interference. |
| **tmux/Zellij monitoring** | Terminal multiplexer for real-time visibility into multiple agents. |
| **Cost monitoring** | `claude cost --limit $N` for budget enforcement. |
| **P2P mesh communication** | Any agent can message any other agent directly, enabling mesh topology. |
| **ACK/Turn-taking protocol** | Convention: send ACK before substantive reply; no second message before receiving response to first. |

---

## Section 2: LangGraph/LangChain Feature Mapping

Each Claude Code feature is mapped to its LangGraph equivalent. Status reflects the Phase 1 research assessment; debate revisions are noted where applicable.

| # | Claude Code Feature | LangGraph Equivalent | Phase 1 Status | Debate Revision |
|---|---|---|---|---|
| 1 | **TeamCreate** | `StateGraph` compilation + checkpointer + shared state schema | Partial | No change. Graph topology fixed at compile time; no dynamic membership. |
| 2 | **TeamDelete** | No direct equivalent; manual cleanup | No Equivalent | **Reclassified**: Trivial cleanup logic, not an architectural gap. |
| 3 | **Agent Spawning** | `add_node()` for static nodes; subgraphs for isolation; `Send()` for dynamic spawning | Partial | Debate revised: `Send()` + parameterized generic nodes is a viable workaround. Downgraded from "Hard Constraint" to moderate limitation. |
| 4 | **P2P Direct Messaging** | Shared state read/write (no built-in P2P) | No Equivalent | Debate refined: Implementable via per-agent mailbox state keys with list-append reducers for fixed agent sets. Real gap is push vs. poll delivery semantics, not centralization. |
| 5 | **Broadcast** | No equivalent | No Equivalent | No change. Can be simulated by writing to all mailbox keys. Lacks delivery semantics. |
| 6 | **Shutdown Negotiation** | No equivalent | No Equivalent | No change. Not implementable within LangGraph proper. |
| 7 | **Plan Approval** | `interrupt()` + `Command(resume=)` for human approval | Partial | No change. Designed for HITL, not agent-to-agent. Can be simulated with state + interrupt. |
| 8 | **TaskCreate** | Custom state fields | No Equivalent | No change. Must be built as custom state logic. |
| 9 | **TaskUpdate** | Custom state reducers | No Equivalent | No change. Dependency resolution (`addBlockedBy` auto-unblock) has no analog. |
| 10 | **TaskList/TaskGet** | Custom state queries | No Equivalent | No change. |
| 11 | **Task Delegation** | Subgraph invocation or Agents-as-Tools | Partial | No change. No concept of team-scoped delegation. |
| 12 | **Shared Task List** | Shared state with custom task schema | No Equivalent | No change. Claiming, ownership, and dependency resolution all need custom implementation. |
| 13 | **Shared Scratchpad** | Shared state dictionary or file I/O via tools | Partial | No change. File I/O tools solve this almost completely. Minimal residual gap. |
| 14 | **Constitution File** | System prompts per node; shared state field loaded at start | Partial | No change. Can load constitution into `state["constitution"]` at graph start. |
| 15 | **Agent Lifecycle** | Graph execution lifecycle (start, interrupt, end) | Partial | No change. No idle state, no shutdown negotiation within a single graph. |
| 16 | **Permission/Role Model** | System prompts with role instructions | Direct Equivalent | No change. Both systems use prompt-based enforcement. LangGraph adds per-node tool restriction. |
| 17 | **Independent Context Windows** | Subgraphs with isolated state | Partial | Debate clarified: Subgraphs approximate but do not replicate separate OS processes. Phase 1 research explicitly states true independent contexts do not exist in LangGraph. |
| 18 | **P2P Mesh Communication** | Hub-and-spoke via Supervisor; custom state channels | No Equivalent | Debate refined: Mailbox pattern enables mesh for fixed agent sets. Graph topology constraints apply. |
| 19 | **ACK/Turn-taking** | Implicit in graph edge ordering | No Equivalent | **Reclassified**: Protocol convention, not a system primitive, even in Claude Code. Turn-taking is implicit in LangGraph's graph topology. |
| 20 | **Cost Monitoring** | LangSmith tracing; custom token counting | Partial | No change. |
| 21 | **Conditional Routing** | `add_conditional_edges()` with router function | Direct Equivalent | No change. |
| 22 | **Checkpointing** | `MemorySaver`, `PostgresSaver`, `RedisSaver` | Direct Equivalent | No change. LangGraph's checkpointing may be more mature. |
| 23 | **Human-in-the-Loop** | `interrupt()` + `Command(resume=)` | Direct Equivalent | No change. LangGraph HITL is first-class. |
| 24 | **Parallel Execution** | Fan-out edges, supersteps, `Send()` API | Direct Equivalent | No change. |
| 25 | **Loop Detection** | `recursion_limit`; custom node logic | Partial | No change. Structural loop detection exists; semantic circular-argument detection does not. |
| 26 | **Groupthink Detection** | No equivalent | No Equivalent | **Removed from gap count**: Gap in both systems equally. Not a LangGraph-specific deficiency. |

---

## Section 3: Gap Analysis

Incorporating debate-validated corrections: #26 removed (gap in both systems), #2 reclassified as trivial, #19 reclassified as protocol convention.

| Feature Category | Status | Assessment |
|---|---|---|
| **Workflow Orchestration** (Conditional routing, parallel execution, checkpointing, HITL) | Directly Implementable | Core LangGraph primitives. No custom work needed. These are arguably more mature in LangGraph than in Claude Code. |
| **Permission/Role Model** | Directly Implementable | Both systems use prompt-based enforcement. LangGraph adds per-node tool restriction as a bonus. |
| **Shared Scratchpad** | Directly Implementable | File I/O tools make this trivial. Convention can be established identically. |
| **Constitution File** | Directly Implementable | Load into shared state at graph start. Agents read from `state["constitution"]`. |
| **TeamCreate / Team Container** | Requires Custom Engineering | `StateGraph` + state schema + checkpointer serves as the team container. No dynamic membership, but adequate for fixed teams. |
| **Agent Spawning (parameterized)** | Requires Custom Engineering | `Send()` + parameterized generic nodes. Viable for spawning instances of pre-defined node types with different configurations. Cannot spawn truly new agent types at runtime. |
| **P2P Messaging (mailbox pattern)** | Requires Custom Engineering | Per-agent inbox state keys with list-append reducers. Functional for fixed, known agent sets. Push vs. poll delivery gap remains: agents only read messages when the graph routes to them. |
| **Broadcast** | Requires Custom Engineering | Write to all mailbox keys. Straightforward but lacks delivery confirmation semantics. |
| **Plan Approval (agent-to-agent)** | Requires Custom Engineering | State + interrupt + resume pattern. Works but converts agent-to-agent interaction into a HITL-style flow. |
| **Task Management System** (TaskCreate/Update/List/Get, dependencies, ownership) | Requires Custom Engineering | Significant engineering effort. Custom state schema, reducers for concurrent updates, dependency resolution engine, ownership claiming with conflict resolution. No fundamental blocker -- standard patterns, but substantial code. |
| **Task Delegation (team-scoped)** | Requires Custom Engineering | Agents-as-Tools or subgraph invocation. Team scope is implicit via shared state. |
| **Cost Monitoring** | Requires Custom Engineering | LangSmith integration or custom callback-based token tracking. |
| **Loop Detection (semantic)** | Requires Custom Engineering | `recursion_limit` handles structural loops. Semantic circular-argument detection needs custom NLP logic. |
| **TeamDelete** | Requires Custom Engineering | Trivial: clear state, remove checkpoints, tear down resources. Reclassified from "gap" to routine cleanup. |
| **Agent Lifecycle Independence** (idle waiting, shutdown negotiation) | Not Implementable in LangGraph Proper | Agents cannot passively wait for messages. They execute when routed and return. Shutdown negotiation (agent refuses to stop) has no analog. These require process-level agent independence that LangGraph's execution model does not support. |
| **Independent Agent Processes** (separate OS processes, separate context windows) | Not Implementable in LangGraph Proper | Subgraphs approximate isolated state but share the parent graph's execution thread. True independent context windows as separate processes do not exist in LangGraph (per Phase 1 research, explicitly stated). |
| **Dynamic Agent Type Spawning** (new roles at runtime with corresponding infrastructure) | Not Implementable in LangGraph Proper | Graph topology is fixed at compile time. `Send()` can dynamically spawn instances of existing node types, but cannot create new node types or corresponding state keys (e.g., new mailbox keys) at runtime. |

---

## Section 4: Feasibility Verdict

### Verdict: Partially Feasible

This verdict is grounded in the debate record, which converged after 2 rounds with both Generator and Critic agreeing on the gap inventory (though disagreeing on severity characterization).

### What maps directly to LangGraph (use as-is)

The workflow orchestration layer is well-served by LangGraph primitives:
- **Conditional routing** via `add_conditional_edges()`
- **Parallel execution** via fan-out edges, supersteps, and the `Send()` API
- **State persistence** via checkpointers (`MemorySaver`, `PostgresSaver`, `RedisSaver`)
- **Human-in-the-loop** via `interrupt()` + `Command(resume=)`
- **Role assignment** via system prompts per node (with per-node tool restriction as bonus)

The debate specifically validated that **debate topology maps well to LangGraph's alternating-node model**. Claude Code's debate is also strictly alternating turns (ACK-before-response, no second message before receiving a response), making LangGraph's `generator_node -> critic_node -> coordinator_node -> loop` structurally isomorphic.

### What requires significant but achievable custom engineering

- **P2P messaging via mailbox pattern**: Per-agent inbox state keys with list-append reducers. Works for fixed agent sets. The debate validated this as implementable with known LangGraph primitives, though no production evidence was found.
- **Task management system**: Custom state schema with TaskCreate/Update/List/Get semantics, dependency resolution, and ownership claiming. Significant code, standard patterns, no fundamental blocker.
- **Constitution file loading**: Inject into shared state at graph start.
- **Shutdown simulation**: State-based flag checking via conditional edges. Functional but loses the conversational quality of Claude Code's negotiation.

### What cannot be implemented within LangGraph proper

- **Agent lifecycle independence**: Agents cannot idle-wait for messages or autonomously decide to reject shutdown. LangGraph agents execute when routed and return -- they have no independent lifecycle.
- **True process-level agent isolation**: Each Claude Code agent is a separate OS process with its own context window. LangGraph subgraphs approximate isolated state but share the parent graph's execution thread.
- **Dynamic agent type spawning with infrastructure**: New agent types cannot be added to a running graph. New state keys (e.g., mailbox keys for new agents) cannot be created at runtime.

### The threshold question

The debate raised but did not resolve a critical definitional question: **at what point does "built on LangGraph" become "built on a custom framework using LangGraph as a foundation"?**

If the implementation requires:
- A custom mailbox-based messaging system
- A custom task management engine with dependency resolution
- A custom shutdown negotiation protocol
- Custom middleware for message routing, task management, and dependency resolution

...all running on top of LangGraph's state management and graph execution, then LangGraph is providing the execution substrate, not the agent-teams abstraction. The answer to "can it be implemented on LangGraph" depends on whether the questioner means "using LangGraph as the primary framework" or "using LangGraph as one component in a larger custom system."

The debate did not resolve this threshold. It is a question of definition, not of engineering.

---

## Section 5: Implementation Recommendations

Based on Layers 1-4 only. Layer 5 (external orchestration with message brokers) was withdrawn from the investigation scope during the debate, because it reduces LangGraph to a per-agent execution wrapper and no longer constitutes "implementing on LangGraph."

### Layer 1: Use LangGraph Primitives As-Is

These features map directly and need no custom work:

- `StateGraph` for workflow definition
- `add_conditional_edges()` for routing decisions
- Checkpointers (`MemorySaver` for dev, `PostgresSaver`/`RedisSaver` for production) for state persistence
- `interrupt()` + `Command(resume=)` for human-in-the-loop
- Fan-out edges and `Send()` API for parallel execution
- System prompts per node for role assignment
- `recursion_limit` for structural loop prevention

### Layer 2: Custom State Schema

The Generator proposed a `TeamState` TypedDict in Round 1, which the Critic challenged in Objection 9 (per-agent keys conflict with dynamic spawning). The revised recommendation for a **fixed, known agent set** (which is the case for debate topology):

```python
from typing import TypedDict, Annotated
from langgraph.graph import add_messages

class TeamState(TypedDict):
    # Constitution
    constitution: str  # Loaded from MISSION_CONTEXT.md at graph start
    team_name: str

    # Per-agent inboxes (one key per known agent, each with list-append reducer)
    inbox_generator: Annotated[list[dict], lambda a, b: a + b]
    inbox_critic: Annotated[list[dict], lambda a, b: a + b]
    inbox_coordinator: Annotated[list[dict], lambda a, b: a + b]
    inbox_synthesizer: Annotated[list[dict], lambda a, b: a + b]

    # Task board
    tasks: list[dict]  # {id, subject, description, status, owner, blocked_by, blocks}
    task_id_counter: int

    # Agent registry
    agents: dict[str, dict]  # agent_name -> {role, status}

    # Per-agent conversation histories (independent contexts)
    context_generator: Annotated[list, add_messages]
    context_critic: Annotated[list, add_messages]
    context_coordinator: Annotated[list, add_messages]
    context_synthesizer: Annotated[list, add_messages]

    # Scratchpad (or use file I/O tools for large artifacts)
    scratchpad: dict[str, str]  # filename -> content
```

**Open design question (Unresolved Question #1)**: This schema uses per-agent inbox keys, which requires all agents to be known at compile time. For dynamic agent sets, the alternative is a single `mailboxes: dict[str, list[dict]]` key -- but this reintroduces the nested-dict concurrent mutation problem that the Critic identified in Objection 9. The debate did not resolve this tension. For debate topology specifically (fixed agent set), the per-agent key approach is sound.

### Layer 3: Custom Middleware

Four middleware components are needed:

**MessageRouter**: A node that runs before each agent node. Reads from the agent's inbox key in state, injects messages into the agent's context, and clears the inbox after reading.

**TaskManager**: Helper functions exposed as tools to agents: `create_task()`, `update_task()`, `list_tasks()`, `get_task()`. These mutate the `tasks` field in state and must handle concurrent updates correctly (e.g., two agents trying to claim the same task).

**DependencyResolver**: A post-update hook triggered after any `update_task()` call. Checks if completed tasks unblock downstream tasks (by removing the completed task ID from `blocked_by` lists). When all blockers are cleared, the downstream task becomes available.

**ShutdownNegotiator**: State-based protocol. Agent A sets a `shutdown_request` flag targeting Agent B. On Agent B's next execution, it checks the flag and can set `shutdown_response: "approved"` or `shutdown_response: "rejected"` with a reason. A conditional edge routes based on the response. This simulates negotiation through state mutations -- functional but lacks the real-time conversational quality of Claude Code's approach.

### Layer 4: Graph Topology (Debate-Specific)

For implementing a debate team topology in LangGraph:

```
START
  -> load_constitution (loads MISSION_CONTEXT.md into state)
  -> research_phase (research-specialist node)
  -> generator_node (reads phase1_research from scratchpad, writes analysis)
  -> critic_node (reads generator output, writes critique)
  -> coordinator_node (evaluates convergence)
      -> [conditional: continue_debate?]
          -> YES: generator_node (loop for next round)
          -> NO: [conditional: debate_complete?]
              -> YES: synthesizer_node (reads all debate materials, writes final report)
                  -> END
```

Each agent node is implemented as either:
- **An isolated-state subgraph** with its own `MessagesState` for conversation history, or
- **A function node** that reads from its dedicated context key in the parent state

The coordinator node implements the stop conditions:
- Round limit (maximum 3 rounds)
- Convergence detection (critic has no new objections)
- Override (coordinator judges further rounds produce diminishing returns)

The debate validated that this alternating-node model is structurally isomorphic to Claude Code's debate topology, where turn-taking is also strictly alternating.

---

## Section 6: Unresolved Uncertainties

This section lists all 5 unresolved questions from the debate coordinator's summary. Each question represents a point where the debate did not reach agreement or where neither side provided sufficient evidence for resolution.

### Unresolved Question 1: Per-Agent Inbox Keys vs. Dynamic Spawning

**The question**: The per-agent inbox key design (e.g., `inbox_generator: list`) requires all agents to be known at compile time. This conflicts with dynamic agent spawning via `Send()`. If a new agent is spawned dynamically, it has no corresponding inbox key in the state schema. The alternative -- a single `mailboxes: dict[str, list]` key -- has unresolved concurrency issues with nested dict mutations.

**Evidence needed to resolve**: A demonstration or documented example of LangGraph handling concurrent writes to nested dictionary state keys via custom reducers, OR a pattern for dynamically extending a TypedDict schema at runtime.

**Why it matters**: If the mailbox pattern only works for fixed agent sets, then the implementation is constrained to use cases where all agents are known at design time. This directly limits the generality of the "Partially feasible" verdict. For debate topology (fixed agents), this is not a problem. For general-purpose agent teams with dynamic membership, this is potentially a hard blocker.

### Unresolved Question 2: Severity of the Passive-Waiting Gap

**The question**: The Generator rated push-based message delivery as "Moderate" severity and agent lifecycle independence (idle waiting) as "Moderate-to-High." The Critic argued these are the same underlying constraint -- agents cannot passively wait -- with inconsistent severity ratings. The correct unified severity was not established.

**Evidence needed to resolve**: Performance benchmarks comparing poll-on-turn messaging (LangGraph) vs. push-based messaging (Claude Code) for debate and other multi-agent topologies. Specifically: does the poll-on-turn model introduce meaningful latency or functional limitations beyond theoretical concerns?

**Why it matters**: If the passive-waiting gap is High severity, it means any topology requiring real-time agent responsiveness (e.g., agents reacting to events from multiple other agents) is fundamentally impaired. If it is Moderate, the mailbox-with-polling approach is adequate for most structured topologies like debate.

### Unresolved Question 3: "Narrower Gap" vs. "More Precisely Defined Gap"

**The question**: The Generator's Round 2 concessions improved the analytical precision of the gap assessment (better understanding of what the gaps are). The Critic argued this was conflated with reduced severity (gaps being smaller). The debate did not resolve whether the corrected analysis genuinely reduces implementation difficulty or merely describes the same difficulty more accurately.

**Evidence needed to resolve**: An actual implementation attempt. Only building the system would reveal whether the more precise gap definition translates to less engineering work or merely better documentation of the same amount of work.

**Why it matters**: The feasibility verdict's practical value depends on whether "Partially feasible" means "achievable with moderate effort" or "achievable with the same large effort, just better understood." These lead to very different resource allocation decisions.

### Unresolved Question 4: Production Viability of the Mailbox Pattern

**The question**: The Generator admitted "no evidence of production use" for the mailbox pattern in LangGraph. The Critic flagged this but did not argue it is impossible. Neither side introduced evidence about real-world LangGraph deployments using mailbox-style P2P messaging.

**Evidence needed to resolve**: Case studies or production reports from LangGraph deployments that implement agent-to-agent messaging via shared state keys. Alternatively, stress-testing the mailbox pattern under concurrent writes with LangGraph's reducer mechanism to validate correctness and performance.

**Why it matters**: The entire P2P messaging implementation -- which is critical for debate topology and any non-supervisor topology -- depends on this unvalidated pattern. If it fails under production conditions (message loss, race conditions, state bloat), the feasibility of non-trivial multi-agent topologies on LangGraph degrades significantly.

### Unresolved Question 5: The "Implementing On LangGraph" Threshold

**The question**: If 40-50% of the implementation is custom state logic, custom middleware, and custom task management code running on top of LangGraph primitives, at what point does the answer shift from "implemented on LangGraph" to "implemented on a custom framework that uses LangGraph as a foundation"?

**Evidence needed to resolve**: This is a definitional question, not an empirical one. The stakeholder requesting this investigation must decide what threshold satisfies their use case. Possible framings:
- **Strict**: "Implemented on LangGraph" means using LangGraph APIs and patterns with minimal custom code. Under this definition, the verdict is closer to "Not feasible" for the full Agent Teams feature set.
- **Moderate**: "Implemented on LangGraph" means LangGraph provides the execution substrate (state management, graph execution, checkpointing) and custom code provides the domain logic. Under this definition, the verdict is "Partially feasible."
- **Loose**: "Implemented on LangGraph" means LangGraph is used anywhere in the stack. Under this definition, even Layer 5 (external orchestration with LangGraph as per-agent wrapper) would qualify. The debate withdrew Layer 5 from scope precisely because this definition was judged too loose.

**Why it matters**: This is the single most important framing question for the entire investigation. The same technical reality -- "you can build it but you have to write a lot of custom code on top of LangGraph" -- can support a verdict of "feasible" or "not feasible" depending on where the threshold is drawn. The investigation cannot answer this question; the stakeholder must.
