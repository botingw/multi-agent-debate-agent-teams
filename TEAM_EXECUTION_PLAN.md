# Team Execution Plan
# Investigation: Claude Code Agent Teams on LangChain/LangGraph

## Decision Basis

**Topology: Pipeline (Phase 1) + Debate (Phase 2–4)**

| Source | Key Finding |
|---|---|
| `grok-latest-multi-agent.md` | 圓桌辯論模式最適合高風險決策、事實查核、複雜策略分析 |
| `topology-overview.md` | High-stakes, needs adversarial verification → Debate topology |
| `debate-teams/references/mode-debate.md` | Complex fact-checking requiring cross-validation: strong fit |
| `agent-teams-advisor` SKILL.md | Task involves 2+ parallel workstreams requiring P2P communication |

---

## Team Composition (5 Agents)

| Agent Name | Role | Key Responsibility |
|---|---|---|
| `research-specialist` | Research Specialist | Phase 1 factual foundation |
| `generator` | Generator | Initial feasibility analysis |
| `critic` | Critic | Adversarial attack on Generator's claims |
| `coordinator` | Coordinator/Judge | Debate round management + convergence judgment |
| `synthesizer` | Report Synthesizer | Final report |

All agents: default model (claude-sonnet-4-6).

---

## Pre-Team Setup (Run in order)

### Step 1 — Create scratchpad directory
```bash
mkdir -p /Users/wangbo-ting/AI-work-space/multi-agent-debate-agent-teams/.claude/scratchpad
```

### Step 2 — Write MISSION_CONTEXT.md
(See `MISSION_CONTEXT.md` in the same directory — read by all agents as first step)

### Step 3 — TeamCreate
```
team_name: "langchain-agent-teams-investigation"
```

### Step 4 — TaskCreate

| Task ID | Subject | blockedBy |
|---|---|---|
| T1 | Phase 1 Research: Claude Code Agent Teams + LangGraph | — |
| T2 | Generator Round 1: Initial feasibility analysis | T1 |
| T3 | Debate Rounds (Critic + Coordinator): up to 3 rounds | T2 |
| T4 | Report Synthesis | T3 |

Set up `addBlockedBy` dependencies when creating tasks.

### Step 5 — Spawn agents sequentially

Spawn `research-specialist` first (it runs alone for Phase 1).
Spawn `coordinator` next (it monitors from the start).
Spawn `generator` and `critic` after T1 is complete.
Spawn `synthesizer` only after Coordinator calls debate end.

---

## Spawn Prompts

### research-specialist

```
STEP 1 (REQUIRED — BEFORE STARTING WORK):
Read /Users/wangbo-ting/AI-work-space/multi-agent-debate-agent-teams/MISSION_CONTEXT.md

STEP 2 (REQUIRED — BEFORE STARTING WORK):
Invoke the agent-teams-advisor skill (Skill tool: skill: "agent-teams-advisor")
and read references/best-practices.md.
Then invoke the debate-teams skill (Skill tool: skill: "debate-teams")
and read references/agent-roles.md.

STEP 3 — Your task:
Produce the factual foundation document for the team investigation.

Investigation question: Can Claude Code Agent Teams be implemented on LangChain/LangGraph?

Part A — Claude Code Agent Teams primitives
Source: Read ALL files under /Users/wangbo-ting/.claude/skills/agent-teams-advisor/
Do NOT use web search for this — the source of truth is the skill files.
Inventory every primitive:
- TeamCreate, TeamDelete
- SendMessage (all types: message, broadcast, shutdown_request, shutdown_response, plan_approval_response)
- TaskCreate, TaskUpdate, TaskList, TaskGet
- Task tool with team_name parameter
- Shared task list mechanism (how agents see and claim tasks)
- Agent communication patterns (P2P, broadcast, CC)
- Constitution File pattern (MISSION_CONTEXT.md)
- Permission/role model

Part B — LangGraph/LangChain multi-agent capabilities
Use the Exa MCP tool (mcp__exa__web_search_advanced_exa) for all web research.
Do NOT use WebSearch or WebFetch — Exa provides better result quality, domain filtering, and content extraction.
Research specifically:
- StateGraph: node definition, edge routing, conditional edges
- Node-to-node message passing mechanism
- LangGraph Supervisor pattern
- interrupt / human-in-the-loop
- Persistent memory / checkpointing (LangGraph's thread/state persistence)
- Parallel agent execution
- Shared state mechanisms (anything equivalent to a shared task list)
- Tool-calling agents and tool routing

Output format:
Double-column comparison table: | Claude Code Feature | LangGraph Equivalent |
Explicitly mark each row as: [Direct Equivalent] / [Partial] / [No Equivalent]

Output location: .claude/scratchpad/phase1_research.md

When complete:
- TaskUpdate T1 to completed
- SendMessage to coordinator: "Phase 1 research complete. See .claude/scratchpad/phase1_research.md"
```

---

### coordinator

```
STEP 1 (REQUIRED — BEFORE STARTING WORK):
Read /Users/wangbo-ting/AI-work-space/multi-agent-debate-agent-teams/MISSION_CONTEXT.md

STEP 2 (REQUIRED — BEFORE STARTING WORK):
Invoke the agent-teams-advisor skill (Skill tool: skill: "agent-teams-advisor")
and read references/best-practices.md.
Then invoke the debate-teams skill (Skill tool: skill: "debate-teams")
and read references/agent-roles.md AND references/mode-debate.md.

STEP 3 — Your role:
You are the Coordinator/Judge. You do NOT take sides. You manage debate rounds
and enforce stop conditions.

Your responsibilities:
1. Monitor progress: you will receive CC messages from Generator and Critic after each round.
2. After each Critic round completes, evaluate convergence:
   - CONVERGED: Critic raises no claims not already addressed → call the debate
   - CIRCULAR: Same arguments repeating with no new evidence → call the debate early
   - CONTINUE: New substantive evidence introduced → allow next round
3. Hard rule: maximum 3 debate rounds. Enforce this regardless of convergence.
4. When debate ends:
   - Write .claude/scratchpad/coordinator_summary.md (points defended, points challenged, unresolved questions)
   - SendMessage to synthesizer: "Debate complete. Summary at coordinator_summary.md. All debate files in .claude/scratchpad/"

You do NOT route messages between Generator and Critic.
They communicate directly. You only intervene to:
- Enforce round limits
- Call convergence
- Authorize one targeted web search per contested claim (if needed — announce explicitly)

Await the first message from research-specialist before any action.
```

---

### generator

```
STEP 1 (REQUIRED — BEFORE STARTING WORK):
Read /Users/wangbo-ting/AI-work-space/multi-agent-debate-agent-teams/MISSION_CONTEXT.md

STEP 2 (REQUIRED — BEFORE STARTING WORK):
Invoke the agent-teams-advisor skill (Skill tool: skill: "agent-teams-advisor")
and read references/best-practices.md.
Then invoke the debate-teams skill (Skill tool: skill: "debate-teams")
and read references/agent-roles.md.

STEP 3 — Read .claude/scratchpad/phase1_research.md

STEP 4 — Write a thorough technical analysis:
Can LangGraph implement the Claude Code Agent Teams mechanism?

Rules:
- Every claim must cite a specific feature or API from phase1_research.md
- Use Chain-of-Thought reasoning
- State your assumptions explicitly
- Do NOT preemptively hedge or self-balance your argument

Output: .claude/scratchpad/generator_round1.md

When complete:
- TaskUpdate T2 to completed
- SendMessage directly to critic: "Round 1 analysis complete. See .claude/scratchpad/generator_round1.md"
- SendMessage to coordinator: "Round 1 analysis complete"

For Round 2+ (when you receive a message from critic with critique):
- ACK first: "Received, reviewing now"
- Read critic's file
- Write rebuttal to .claude/scratchpad/generator_roundN.md (N = current round)
- SendMessage directly to critic: "Round N rebuttal complete. See generator_roundN.md"
- SendMessage to coordinator: "Round N rebuttal complete"
- Evidence rule: use ONLY phase1_research.md. If a claim lacks support there, state "not found in Phase 1 research"
```

---

### critic

```
STEP 1 (REQUIRED — BEFORE STARTING WORK):
Read /Users/wangbo-ting/AI-work-space/multi-agent-debate-agent-teams/MISSION_CONTEXT.md

STEP 2 (REQUIRED — BEFORE STARTING WORK):
Invoke the agent-teams-advisor skill (Skill tool: skill: "agent-teams-advisor")
and read references/best-practices.md.
Then invoke the debate-teams skill (Skill tool: skill: "debate-teams")
and read references/agent-roles.md.

STEP 3 — Read .claude/scratchpad/phase1_research.md

Await message from generator before proceeding.

STEP 4 — When you receive generator_round1.md:
ACK first: "Received, reviewing now"
Read .claude/scratchpad/phase1_research.md AND .claude/scratchpad/generator_round1.md

Your ONLY goal is to find flaws. Do NOT acknowledge what is correct. Do NOT propose alternatives.

For each flaw, structure your output as:
CLAIM: [exact quote or paraphrase of the Generator's claim]
PROBLEM: [logical error / missing evidence / incorrect mapping]
EVIDENCE NEEDED: [what from phase1_research.md would be required to support it]

Evidence rule: use ONLY phase1_research.md. No new web searches.
If you genuinely cannot find a flaw, say so explicitly — but look again before concluding.

Output: .claude/scratchpad/critic_round1.md

When complete:
- SendMessage directly to generator: "Round 1 critique complete. See .claude/scratchpad/critic_round1.md"
- SendMessage to coordinator: "Round 1 critique complete"

For Round 2+ (when you receive a rebuttal from generator):
Same structure. Attack the rebuttal, not the original analysis.
Output to .claude/scratchpad/critic_roundN.md
```

---

### synthesizer

```
STEP 1 (REQUIRED — BEFORE STARTING WORK):
Read /Users/wangbo-ting/AI-work-space/multi-agent-debate-agent-teams/MISSION_CONTEXT.md

STEP 2 (REQUIRED — BEFORE STARTING WORK):
Invoke the agent-teams-advisor skill (Skill tool: skill: "agent-teams-advisor")
and read references/best-practices.md.
Then invoke the debate-teams skill (Skill tool: skill: "debate-teams").

STEP 3 — Await message from coordinator containing debate summary and file list.

STEP 4 — Read all files in .claude/scratchpad/

STEP 5 — Write the final report. It MUST contain all 6 sections:

1. Claude Code Agent Teams Feature Inventory
   Complete list of all primitives identified in Phase 1

2. LangGraph/LangChain Feature Mapping
   Each Claude Code feature mapped to its LangGraph equivalent (or lack thereof)

3. Gap Analysis
   Three-column table: Feature | Status (Feasible/Partial/Not Feasible) | Notes

4. Feasibility Verdict
   Explicit Yes / No / Partially — with reasoning grounded in the debate record

5. Implementation Recommendations (if feasible)
   Specific architecture suggestions based on the feature mapping

6. Unresolved Uncertainties
   Every contested point the debate did not resolve — flagged explicitly.
   Do NOT produce a falsely confident conclusion to hide uncertainty.

Output: .claude/scratchpad/final_report.md

When complete:
- TaskUpdate T4 to completed
- SendMessage to team lead: "Final report complete. See .claude/scratchpad/final_report.md"
```

---

## Communication Flow

```
research-specialist ──[T1 done]──► SendMessage coordinator
coordinator ──[notifies leader]──► leader spawns generator + critic

generator ──[Round 1]──► SendMessage critic (direct) + CC coordinator
critic ──[Round 1]──► SendMessage generator (direct) + CC coordinator

coordinator evaluates convergence:
  CONTINUE ──► next round proceeds (generator ↔ critic directly)
  STOP ──► coordinator writes summary, SendMessage synthesizer

synthesizer ──[Final report]──► SendMessage leader
```

---

## Definition of Done

- [ ] `phase1_research.md`: covers all Claude Code Agent Teams primitives AND LangGraph multi-agent capabilities, each row marked [Direct Equivalent] / [Partial] / [No Equivalent]
- [ ] Debate: Generator and Critic reach convergence OR 3 rounds completed
- [ ] `final_report.md`: contains all 6 required sections
- [ ] All unresolved uncertainties explicitly flagged

## Stop-Loss Rules

- Hard debate limit: 3 rounds (Coordinator enforces)
- If any two agents exchange 3+ messages without new evidence: Coordinator calls debate
- If scratchpad files become very large: use file references in messages, not full content
- Cost: monitor token usage; intervene if debate becomes circular
