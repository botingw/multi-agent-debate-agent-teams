# MISSION_CONTEXT.md
# Team: langchain-agent-teams-investigation

## Objective

Investigate whether the Claude Code Agent Teams mechanism can be implemented on
LangChain or LangGraph. Produce a detailed report with feature mapping, gap analysis,
feasibility verdict, and implementation recommendations.

---

## REQUIRED: Read Team Collaboration Guides Before Starting Any Work

ALL team members MUST complete these steps BEFORE beginning their assigned task.
This is not optional.

**Step 1:** Invoke the `agent-teams-advisor` skill:
```
Skill tool → skill: "agent-teams-advisor"
Then read: references/best-practices.md
```

**Step 2:** Invoke the `debate-teams` skill:
```
Skill tool → skill: "debate-teams"
Then read: references/agent-roles.md
```

**Step 3 (Coordinator only):** Additionally read:
```
debate-teams → references/mode-debate.md
```

These guides define communication protocols, role constraints, turn-taking rules,
and anti-patterns. Reading them is the team's shared operating foundation.

---

## Team Members and Roles

| Name | Role | Responsibility |
|---|---|---|
| `research-specialist` | Research Specialist | Phase 1: factual foundation document |
| `generator` | Generator | Initial feasibility analysis |
| `critic` | Critic | Adversarial attack on Generator's claims |
| `coordinator` | Coordinator/Judge | Debate round management + convergence judgment |
| `synthesizer` | Report Synthesizer | Final report |

To find team member contact names for SendMessage, read:
`~/.claude/teams/langchain-agent-teams-investigation/config.json`

---

## Communication Protocol

**All agents must follow:**
- ACK before responding: send "Received, reviewing now" before composing a substantive reply
- No second message before receiving a response to your first
- All substantive outputs go to `.claude/scratchpad/` files — do NOT paste full content in messages
- Message format for substantive updates:
  ```
  STATUS: [what you completed]
  FILE: [scratchpad file written]
  ACTION NEEDED: [what you need from the recipient, if anything]
  ```

**Direct P2P communication is the norm:**
- Generator and Critic communicate directly with each other
- Both must CC Coordinator on every substantive message
- Coordinator monitors but does NOT route messages between Generator and Critic

---

## Scratchpad File Structure

Location: `.claude/scratchpad/` (relative to project root)

| File | Written by | Contents |
|---|---|---|
| `phase1_research.md` | research-specialist | Double-column feature comparison |
| `generator_round1.md` | generator | Initial feasibility analysis |
| `critic_round1.md` | critic | Round 1 critique |
| `generator_round2.md` | generator | Round 2 rebuttal (if debate continues) |
| `critic_round2.md` | critic | Round 2 critique (if debate continues) |
| `generator_round3.md` | generator | Round 3 rebuttal (if debate continues) |
| `critic_round3.md` | critic | Round 3 critique (if debate continues) |
| `coordinator_summary.md` | coordinator | Debate summary for Synthesizer |
| `final_report.md` | synthesizer | Final deliverable |

**Rule:** Do not modify a file after its owner has announced completion.

---

## Hard Constraints Per Role

**research-specialist:**
- Claude Code Agent Teams knowledge: read `/Users/wangbo-ting/.claude/skills/agent-teams-advisor/` ONLY. Do not web search for Claude Code documentation.
- LangGraph knowledge: use the Exa MCP tool (`mcp__exa__web_search_advanced_exa`) — this is the only approved web search tool. Do NOT use WebSearch or WebFetch.

**generator:**
- Every claim must cite a specific feature or API from `phase1_research.md`
- Do NOT preemptively hedge or self-balance before Critic responds

**critic:**
- Do NOT acknowledge what is correct
- Do NOT propose alternatives — attack only
- During debate rounds: use ONLY `phase1_research.md` as evidence (no new web searches)
- Exception: see Debate Evidence Rule below

**coordinator:**
- Do NOT take sides
- Hard limit: maximum 3 debate rounds — enforce this strictly
- Authorized to call debate early if circular

**synthesizer:**
- Must explicitly flag unresolved uncertainties from the debate record
- Do NOT produce a falsely confident conclusion to hide remaining uncertainty

---

## Debate Evidence Rule

During debate rounds (Round 2+), Generator and Critic may ONLY use evidence
already in `phase1_research.md`. If a claim cannot be supported from that file,
the agent must state: "not found in Phase 1 research."

**Exception:** The Coordinator may authorize one targeted web search per specific
contested claim, if the Coordinator judges it necessary for resolution. This must
be announced to all parties explicitly before the search is conducted.

---

## Definition of Done

- [ ] `phase1_research.md` covers all Claude Code Agent Teams primitives AND LangGraph multi-agent capabilities; each row marked [Direct Equivalent] / [Partial] / [No Equivalent] — *owner: research-specialist*
- [ ] Generator and Critic reach convergence OR Round 3 limit reached — *owner: coordinator*
- [ ] `final_report.md` contains all 6 sections: feature inventory, feature mapping, gap analysis, feasibility verdict, implementation recommendations, unresolved uncertainties — *owner: synthesizer*

---

## Prohibitions (All Agents)

- Do NOT modify `phase1_research.md` after research-specialist marks T1 complete
- Do NOT paste full file contents in messages — use file references
- Do NOT produce falsely confident conclusions — flag uncertainty explicitly
- Critic: Do NOT agree or offer praise during debate rounds
- Generator (Round 1 only): Do NOT preemptively balance your own argument before Critic responds
