# Skills Improvement Notes
# Based on: Planning session for LangGraph investigation team
# Date: 2026-02-20

This file documents gaps found in `agent-teams-advisor` and `debate-teams` skills
during a real planning session. Each issue includes the source of discovery,
the specific file to fix, and a concrete recommendation.

---

## agent-teams-advisor

---

### Issue 1: P2P Communication Is Not Documented

**File to fix:** `references/best-practices.md`

**How it was discovered:**
During spawn prompt design, the Coordinator was described as "forwarding messages"
between Generator and Critic. The user correctly challenged this — agents can
communicate directly via SendMessage with a `recipient` field.
The skill never mentions this capability.

**Current state:**
`best-practices.md` describes the Manager-Worker Pattern and structured communication
formats, but all examples imply top-down or hub-spoke communication
(manager delegates to workers). There is no mention of direct peer-to-peer messaging.

**Recommendation:**
Add a section to `best-practices.md` under "Role Assignment and Collaboration":

> **Peer-to-Peer (P2P) Communication**
> Agents can send messages directly to each other using SendMessage with a specific
> `recipient` name. This is the default for debate and negotiation workflows where
> two agents need to exchange substantive content without routing through the leader.
>
> Best practice: for workflows where multiple parties need visibility (e.g., debate),
> agents should CC the Coordinator/Leader on substantive messages while sending
> the primary message directly to the intended recipient.
>
> The hub-and-spoke pattern (all messages through leader) is an anti-pattern for
> peer workflows — it creates an unnecessary bottleneck and increases latency.

---

### Issue 2: Leader-Only vs. Agent-Mandatory Reference Files Not Distinguished

**File to fix:** `references/skill-propagation-templates.md`

**How it was discovered:**
When designing spawn prompts, the question arose: which skill reference files
should each agent actually read? The skill says "read best-practices.md" but
does not clarify that `topology-overview.md`, `best-scenarios.md`, and `intro.md`
are leader planning tools — not agent operating manuals.

**Current state:**
The spawn prompt template says "invoke agent-teams-advisor and read
references/best-practices.md" without explaining why those specific files and
not others. Agents may wonder if they should read topology-overview.md too.

**Recommendation:**
Add a reference table to `skill-propagation-templates.md`:

> **Which files should agents read?**
>
> | File | For Leader | For Agents | Purpose |
> |---|---|---|---|
> | `best-practices.md` | ✓ | ✓ (mandatory) | Communication protocols, ACK rules, anti-patterns |
> | `topology-overview.md` | ✓ | ✗ | Topology selection — leader planning only |
> | `best-scenarios.md` | ✓ | ✗ | Task fit evaluation — leader planning only |
> | `intro.md` | ✓ | ✗ | Architecture overview — leader planning only |
> | `skill-propagation-templates.md` | ✓ | ✗ | Spawn prompt templates — leader use only |

---

### Issue 3: Coordinator Role Ambiguity — Agent or Human Leader?

**File to fix:** `references/best-practices.md` (Commander's Rules section)

**How it was discovered:**
The original plan assumed "Leader = Coordinator" for debate round management.
This required the human leader to manually read both agents' outputs after each
round, judge convergence, and send messages — high-effort active management.
The correct design (discovered during planning) is to spawn a dedicated Coordinator
agent who manages rounds autonomously.

**Current state:**
`best-practices.md` describes the "Manager-Worker Pattern" but frames the manager
as a project manager agent focused on task decomposition. It does not address
the Coordinator/Judge role in debate-topology teams, or clarify when a dedicated
Coordinator agent should be used vs. the human leader managing directly.

**Recommendation:**
Add to `best-practices.md` under Commander's Rules:

> **When to Spawn a Coordinator Agent**
> For debate-topology teams, spawn a dedicated Coordinator/Judge agent rather
> than managing rounds manually as the human leader. The Coordinator agent:
> - Receives CC messages from debating agents after each round
> - Evaluates convergence based on defined criteria
> - Enforces round limits
> - Triggers the synthesis phase
>
> The human leader's role becomes supervision, not active round management.
> Manual coordination by the leader is error-prone and creates a bottleneck —
> the leader must be present and attentive after each round.

---

## debate-teams

---

### Issue 4: Generator Isolation Advice Is Over-General

**File to fix:** `references/agent-roles.md`

**How it was discovered:**
`agent-roles.md` says: "Do NOT tell the Generator there will be a Critic —
this causes preemptive hedging." This was initially interpreted as a constraint
for the entire debate process, creating a perceived design tension (Gap 2 in
planning session). The user correctly pointed out that Critic and Generator
naturally interact — it would be impossible and counterproductive to hide the
Critic's existence throughout.

**Current state:**
The advice reads as a general rule without a specified scope, making it easy
to over-apply.

**Recommendation:**
Clarify the scope explicitly in `agent-roles.md`:

> **Generator isolation applies only to the initial spawn prompt (Round 1).**
> Do not mention the Critic in the Generator's spawn prompt so that Round 1
> output is produced without preemptive self-censorship. Once the debate begins
> (Round 2+), Generator will naturally discover the Critic through direct
> communication — this is expected and correct. The isolation serves only to
> get an unhedged first output; it is not a constraint for the full debate.

---

### Issue 5: Pre-Debate Research Specialist Role Not Documented

**File to fix:** `references/mode-debate.md`

**How it was discovered:**
The investigation task required a Research Specialist to produce a factual
foundation document before the Generator and Critic could debate meaningfully.
This is a Pipeline-then-Debate hybrid topology. Neither `debate-teams` nor
`agent-teams-advisor` documents this pattern.

**Current state:**
`mode-debate.md` describes the debate topology in isolation. It does not address
the common case where a debate team needs a shared factual foundation that both
Generator and Critic work from — which requires a pre-debate research phase.

**Recommendation:**
Add a section to `mode-debate.md`:

> **Pipeline + Debate Hybrid**
> For investigation and research tasks, the debate topology often requires a
> pre-debate research phase to establish a shared factual foundation.
>
> Pattern:
> 1. Research Specialist (Pipeline step): produces a structured comparison document
> 2. Generator reads the research → produces initial analysis
> 3. Critic reads the same research → attacks the analysis
>
> Why this matters: if Generator and Critic do their own independent research,
> they may find different sources and the debate becomes about data discrepancy
> rather than analytical quality. A shared research foundation ensures the
> debate focuses on interpretation and reasoning.
>
> Evidence rule for debate phase: Generator and Critic should be constrained
> to the shared research document during debate rounds. This prevents the debate
> from becoming a second research phase and keeps token costs controlled.

---

### Issue 6: Activation Sequence in topology-overview.md Is Easy to Skip

**File to fix:** `topology-overview.md` (in `agent-teams-advisor` skill)

**How it was discovered:**
The planning session proceeded as follows: `agent-teams-advisor` was invoked,
`topology-overview.md` was read, Debate topology was selected, and the plan was
written — but `debate-teams` skill was NOT invoked before the plan was drafted.
The Activation Sequence says "STOP. Invoke it now... Do not continue planning
until you have read the skill output." This instruction was not followed, and
the initial plan contained several errors that would have been avoided
(e.g., wrong role names: "Advocate" instead of "Generator/Critic",
Coordinator role design, Generator isolation scope).

**Current state:**
The Activation Sequence is written clearly but positioned as a numbered list
within a larger reference file. It is easy to read and then continue working
without actually stopping to invoke the skill.

**Recommendation:**
Two changes to `topology-overview.md`:

1. Move the Activation Sequence to the top of the file, before the comparison matrix.
2. Add a concrete consequence statement:

> **⚠ STOP HERE before writing any plan.**
> If the Specialized Skill column shows a skill name (not "Coming soon" or "—"),
> invoke it NOW using the Skill tool before continuing.
>
> Consequence of skipping: your plan will use incorrect role names, wrong
> communication patterns, and miss topology-specific constraints. Experience
> from real planning sessions shows that skipping this step consistently
> produces plans with 3–5 structural errors that must be corrected before
> team launch.

---

## Cross-Skill Issue

---

### Issue 7: No Documented Pattern for Role-Specific Skill Reading

**Files to fix:** Both skills' spawn prompt templates

**How it was discovered:**
Different roles need to read different reference files. The Coordinator needs
`mode-debate.md`; the Generator and Critic only need `agent-roles.md`;
the Synthesizer needs less than the debating agents. The current spawn prompt
template is one-size-fits-all.

**Current state:**
`skill-propagation-templates.md` provides a single spawn prompt template that
says "read references/best-practices.md" without role differentiation.
For debate teams, this means every agent gets the same instruction, even though
their actual reading needs differ.

**Recommendation:**
Add a role-differentiated reading table to `debate-teams` skill (or `references/agent-roles.md`):

> **Required reading by role:**
>
> | Role | agent-teams-advisor | debate-teams |
> |---|---|---|
> | Research Specialist | `best-practices.md` | `agent-roles.md` |
> | Generator | `best-practices.md` | `agent-roles.md` |
> | Critic | `best-practices.md` | `agent-roles.md` |
> | Coordinator/Judge | `best-practices.md` | `agent-roles.md` + `mode-debate.md` |
> | Report Synthesizer | `best-practices.md` | skill intro only |

---

## Summary

| # | Issue | Severity | Skill | File |
|---|---|---|---|---|
| 1 | P2P communication not documented | High | agent-teams-advisor | best-practices.md |
| 2 | Leader vs. agent file distinction missing | Medium | agent-teams-advisor | skill-propagation-templates.md |
| 3 | Coordinator-as-agent pattern undocumented | High | agent-teams-advisor | best-practices.md |
| 4 | Generator isolation scope over-general | Medium | debate-teams | agent-roles.md |
| 5 | Pipeline+Debate hybrid not documented | Medium | debate-teams | mode-debate.md |
| 6 | Activation Sequence easy to skip | High | agent-teams-advisor | topology-overview.md |
| 7 | No role-specific reading guidance | Low | both | spawn prompt templates |
