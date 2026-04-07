# Skills Improvement Notes — Post-Execution Issues
# Based on: langchain-agent-teams-investigation retrospective
# Date: 2026-02-20

This file captures skill improvement issues discovered AFTER the team ran,
through retrospective analysis. It is separate from `SKILLS_IMPROVEMENT_NOTES.md`
which captured issues found BEFORE the team launched (during planning).

---

## debate-teams

---

### Issue A: No Convergence Gate in Generator's Protocol

**File to fix:** `debate-teams/references/agent-roles.md` + Constitution File template

**How it was discovered:**
Generator wrote `generator_round3.md` before the Coordinator called convergence after Round 2. Timeline evidence:
- 18:22:18 — Generator sent Round 3 complete to coordinator
- 18:22:33 — Coordinator called debate done

Generator responded to `critic_round2.md` directly without waiting for the Coordinator's CONTINUE/STOP signal. This produced an unplanned Round 3 (which happened to be analytically useful, but was not an intentional outcome).

**Current state:**
`agent-roles.md` describes the Coordinator's responsibility to enforce round limits and call convergence, but does not specify that Generator must wait for an explicit signal. The Constitution File template in `skill-propagation-templates.md` (agent-teams-advisor) does not include a convergence gate in Generator's hard constraints.

**Recommendation:**

Add to `agent-roles.md` under Generator prompt design principles:

> **Convergence gate (Round 2+):** After sending each rebuttal and notifying Coordinator, immediately go idle. Do NOT begin the next round until you receive an explicit message from Coordinator containing either CONTINUE (proceed to next round) or STOP (debate is over). If you do not receive a signal within a reasonable time, send a brief message to Coordinator: "Awaiting your convergence decision."

Add to `debate-teams` Constitution File template:

> **Coordinator → Generator/Critic convergence signal:**
> After each Critic round, Coordinator MUST send an explicit message to BOTH Generator and Critic before either party proceeds. The message must contain one of:
> - `DECISION: CONTINUE — [brief reason]` → Generator may begin next rebuttal
> - `DECISION: STOP — [brief reason]` → Debate is over; both parties go idle
>
> Generator must NOT begin Round N+1 until this signal is received. This is mandatory.

---

### Issue B: Coordinator's Convergence Decision Not Broadcast to All Parties

**File to fix:** `debate-teams/references/mode-debate.md` (Coordinator responsibilities section)

**How it was discovered:**
The Coordinator called debate convergence via idle notification summaries and wrote `coordinator_summary.md`, but did not explicitly notify all debating agents via SendMessage. Generator only knew the debate was over through indirect signals (coordinator idle summary + its own assessment). This is directly related to Issue A above.

**Current state:**
`mode-debate.md` Coordinator responsibilities list (4 items) includes "Synthesize the final answer" but does not specify the communication requirement when calling convergence.

**Recommendation:**

Add to the Coordinator responsibilities list in `mode-debate.md`:

> **5. Announce convergence explicitly to all debating agents.**
> When calling convergence (STOP), Coordinator MUST send a direct message to each debating agent (Generator, Critic) before writing coordinator_summary.md. The announcement must:
> - State the decision (STOP)
> - State the reason (converged / round limit reached / circular)
> - Instruct each agent to go idle
>
> Writing coordinator_summary.md is NOT sufficient notification. Agents cannot read files — they need messages.

---

### Issue C: Explicit Concession Taxonomy Not Required in Generator Spawn Prompt

**File to fix:** `debate-teams/references/agent-roles.md`

**How it was discovered:**
The Generator in this session voluntarily used an explicit concession taxonomy ("I concede / I partially concede / I maintain") in Round 2, which made the debate dramatically more efficient. The Critic could focus on non-conceded points; the Coordinator could track convergence by counting active objections. This was not required by the spawn prompt — the Generator did it naturally. It should be required.

**Current state:**
`agent-roles.md` describes the Generator's prompt design principles but does not specify a required structure for Round 2+ rebuttals.

**Recommendation:**

Add to `agent-roles.md` under Generator prompt design principles:

> **Required structure for Round 2+ rebuttals:**
> Begin every rebuttal round with an explicit concession declaration:
>
> ```
> CONCESSIONS THIS ROUND:
> - CONCEDE: Objection [N] — [one sentence why]
> - PARTIALLY CONCEDE: Objection [N] — [what you accept, what you maintain]
> - MAINTAIN: Objection [N] — [one sentence why]
> ```
>
> This structure allows the Coordinator to track convergence quantitatively (how many active objections remain?) and allows the Critic to focus only on non-conceded points. Failing to use this structure forces all parties to re-read the full rebuttal to determine your position.

---

### Issue D: Coordinator Summary Format Not Standardized

**File to fix:** `debate-teams/references/mode-debate.md`

**How it was discovered:**
The Coordinator in this session produced an excellent structured summary with sections for defended points, challenged points, unresolved questions, agreed-upon gap inventory, and a recommendation to the synthesizer. This structure was entirely the Coordinator's own initiative — it was not required by the spawn prompt or skill documentation. It should be standardized.

**Current state:**
`mode-debate.md` states the Coordinator should "Synthesize the final answer by integrating the strongest points from both sides" and "Flag remaining open questions explicitly" — but gives no template.

**Recommendation:**

Add to `mode-debate.md` under Coordinator responsibilities:

> **coordinator_summary.md required format:**
>
> ```markdown
> ## Debate Metadata
> - Rounds completed: N of [max]
> - Termination reason: [CONVERGED / ROUND LIMIT / CIRCULAR]
>
> ## Points Generator Successfully Defended
> [Numbered list]
>
> ## Points Critic Successfully Challenged
> [Numbered list]
>
> ## Unresolved Questions
> [Numbered list — points where debate did not reach agreement or evidence was insufficient]
>
> ## Agreed-Upon Summary
> [What both sides accept as established, stated without partisan framing]
>
> ## Recommendation to Synthesizer
> [What the synthesizer needs to know to write the final report]
> ```
>
> The unresolved questions section is mandatory. A coordinator_summary.md without it will produce a synthesizer output that overstates confidence.

---

## agent-teams-advisor

---

### Issue E: No Retrospective Reminder in Leader's Execution Checklist

**File to fix:** `references/best-practices.md` (Commander's Rules section)

**How it was discovered:**
This is the most significant process failure in this session. The Leader sent shutdown requests immediately after confirming the final report, without conducting the retrospective. The `best-practices.md` Post-Sprint Retrospective section explicitly requires it, but the Leader had no checklist reminder. All agent conversation histories were permanently deleted with TeamDelete.

**Current state:**
`best-practices.md` has a Post-Sprint Retrospective section (well-written) but it appears as a standalone section at the end, not integrated into the Commander's Rules or any shutdown checklist. There is nothing in the flow that says "do this before shutdown."

**Design tension:**
The retrospective guidance explicitly says "Do NOT announce the retrospective before or during execution" (to avoid behavior bias). This means it cannot be in spawn prompts. But it also means the only reminder mechanism is a Leader-side checklist — and that checklist is currently missing.

**Recommendation:**

Add to `best-practices.md` Commander's Rules as a new numbered rule:

> **4. Run Retrospective Before Shutdown (MANDATORY)**
>
> Before sending any shutdown_request to any agent, ask each agent the three retrospective questions from the Post-Sprint Retrospective section below. Skipping this loses all agent-side feedback permanently — conversation histories are deleted on TeamDelete and cannot be recovered.
>
> **Shutdown checklist:**
> - [ ] Final deliverable confirmed (all DoD items checked)
> - [ ] Retrospective questions sent to each agent individually
> - [ ] Retrospective responses collected and recorded
> - [ ] THEN send shutdown_request
>
> If you skip the retrospective and shut down agents, you can still conduct a partial leader-perspective retrospective from scratchpad files and observable evidence (idle notification summaries, message timestamps). But this cannot replace agent-reported experience.

Also add to `TEAM_EXECUTION_PLAN.md` template (if a template exists or is created):

> **STEP: Run retrospective before shutdown**
> After final deliverable is confirmed and before any shutdown_request:
> Ask each agent privately (separate messages per agent):
> Q1: Friction points experienced during the session
> Q2: Decision points and information gaps
> Q3: Reusable patterns for other teams
> Record responses in RETROSPECTIVE.md.

---

## Summary

| # | Issue | Severity | Skill | File |
|---|---|---|---|---|
| A | No convergence gate in Generator protocol | High | debate-teams | agent-roles.md + Constitution template |
| B | Coordinator convergence not broadcast to all parties | High | debate-teams | mode-debate.md |
| C | Concession taxonomy not required in spawn prompt | Medium | debate-teams | agent-roles.md |
| D | Coordinator summary format not standardized | Medium | debate-teams | mode-debate.md |
| E | No retrospective reminder in leader checklist | High | agent-teams-advisor | best-practices.md |
