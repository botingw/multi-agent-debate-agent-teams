# Post-Sprint Retrospective
# Team: langchain-agent-teams-investigation
# Date: 2026-02-20

## Methodology Note

This retrospective was NOT conducted with agents before shutdown — that was a process failure by the Leader (see `SKILLS_IMPROVEMENT_NOTES_POST_EXECUTION.md` Issue 1). The agents' conversation histories have been deleted with TeamDelete. This retrospective is reconstructed from:

- Observable evidence: scratchpad files, idle notification summaries, message timestamps
- Leader's direct observations during the session
- generator_round3.md (produced outside the official debate scope but still available)

It cannot replace agent-reported experience. The Q1/Q2/Q3 framework from `best-practices.md` is used, but answers reflect the Leader's observer perspective except where scratchpad content reveals agent-side reasoning.

---

## Q1 — Friction Points

*"At which points did you experience friction — wasted messages, unclear ownership, waiting without knowing why, or duplicated work?"*

### Friction 1: Generator wrote Round 3 before Coordinator called convergence

**What happened (reconstructed from timestamps):**
- 18:20:01 — Generator completed Round 2, CC'd coordinator: "Round 2 rebuttal complete, debate converging"
- 18:21:03 — Critic completed Round 2, CC'd coordinator
- 18:22:18 — Generator sent Round 3 complete, CC'd coordinator: "ready for convergence judgment"
- 18:22:33 — Coordinator idle notification: "[to critic] Debate called, converged after Round 2"

Generator had already written `generator_round3.md` **before** the Coordinator called convergence. This means the Generator responded directly to `critic_round2.md` without waiting for the Coordinator's CONTINUE/STOP signal.

**Cost**: One unnecessary Round 3 of compute. Generator_round3.md was produced, read by the synthesizer, and provided additional analytical value (especially the fixed-topology vs dynamic-topology distinction in Objection 9) — but it was not planned debate output.

**Root cause**: `MISSION_CONTEXT.md` did not specify that Generator must wait for Coordinator's explicit CONTINUE or STOP signal before writing Round N+1. The document described the Coordinator's role but did not define a blocking gate in the Generator's protocol.

**What would have prevented it**: Add to MISSION_CONTEXT.md under Generator's hard constraints: "After sending each rebuttal, do NOT begin the next round until you receive an explicit CONTINUE or STOP signal from coordinator. Go idle and wait."

---

### Friction 2: Coordinator's convergence decisions communicated only via idle notification summaries

**What happened:**
The Coordinator's key decisions — "debate continues" and "debate called after Round 2" — were visible to the Leader only via idle notification summary fields (e.g., `"[to critic] Debate called, converged after Round 2"`). There was no explicit SendMessage to generator, critic, and synthesizer announcing the decision.

This created ambiguity: the Leader had to infer the Coordinator's state from summaries. It's also why Friction 1 happened — the Generator had no explicit signal to wait for.

**Root cause**: Constitution File defined Coordinator's responsibilities but did not specify what explicit communications Coordinator must send when calling convergence — only that it should write `coordinator_summary.md` and notify the synthesizer. It did not require notifying the debating agents.

**What would have prevented it**: Add to MISSION_CONTEXT.md under Coordinator's hard constraints: "When calling convergence or stop, you MUST send a direct message to generator AND critic announcing the decision BEFORE writing coordinator_summary.md. Do not only CC. Both parties must receive an explicit stop signal."

---

### Friction 3: Retrospective not conducted before shutdown

**What happened:**
The Leader sent shutdown requests immediately after confirming final_report.md was complete. No retrospective questions were asked. The skill (`best-practices.md`) explicitly requires a post-sprint retrospective, but the Leader had no checklist reminder to do this before shutdown.

**Cost**: Retrospective had to be reconstructed from observable evidence. Agent-side friction points (what the generator, critic, coordinator, and synthesizer actually experienced) are permanently unavailable.

**Root cause**: Nothing in the Leader's execution process prompted the retrospective. The skill's instructions say "do not announce before or during execution" (to avoid behavior bias), which means it cannot be in spawn prompts — but there was also no reminder mechanism in the leader's shutdown checklist.

**What would have prevented it**: A mandatory step in `TEAM_EXECUTION_PLAN.md` between "wait for final report" and "send shutdown_request": "**STEP N (REQUIRED): Before shutting down any agent, send retrospective questions to each agent individually.** Use the questions from `agent-teams-advisor/references/best-practices.md`. Wait for responses before proceeding to shutdown."

---

### Friction 4: High volume of idle notifications made progress tracking noisy

**What happened:**
Multiple idle notification cycles occurred during normal handoffs — coordinator ACK'd messages and went idle, generator went idle multiple times between rounds, research-specialist had two idle cycles after completing T1. This created noise in the message stream that made it harder to track actual progress vs. waiting states.

**Cost**: Cognitive overhead for the Leader. No functional impact on the work.

**Root cause**: Normal agent behavior (agents go idle after each turn). The issue is that the Leader had no structured way to distinguish "idle because waiting for a message" from "idle because I just processed something trivial."

**What would have prevented it**: This is partially inherent to the system. Mitigation: require agents to include a `state` field in their CC messages to coordinator (e.g., `STATE: waiting_for_critic` vs `STATE: task_complete`) so the Leader can track actual state rather than inferring from idle summaries.

---

## Q2 — Decision Points and Information Gaps

*"List every decision point where you had to choose between multiple approaches."*

*(Leader perspective only — agent-side decision points unavailable)*

### Decision 1: Spawn generator and critic simultaneously or sequentially

**Decision**: Simultaneously after T1 completed.
**Information used**: The critic's spawn prompt instructed it to read phase1_research.md and then wait for a message from generator. Spawning simultaneously meant critic did its mandatory reading (phase1_research.md + skill files) in parallel with generator writing Round 1.
**Tool/documentation that helped**: best-practices.md's "Shared Readiness Gates for Converging Parallel Work" pattern confirmed that parallel spawn with messaging is safe when dependencies are managed through messages rather than task locks.
**What was missing**: No explicit guidance on whether to spawn the critic before or after T2 completes (the task dependency only blocked T3, not the critic's spawn). This required judgment.

---

### Decision 2: Whether to include generator_round3.md in synthesizer's reading list

**Decision**: Yes, include it.
**Information used**: generator_round3.md was produced and contained the Objection 9 resolution (fixed-topology vs dynamic-topology mailbox distinction) and the merged Objection 11 severity assessment — both were analytically valuable for the final report.
**Tool/documentation that helped**: None directly. This was a judgment call.
**What was missing**: A defined protocol for handling debate output produced outside the official round structure. The coordinator called convergence after Round 2 but Round 3 already existed. There was no guidance on whether extra-protocol output should be included or excluded.

---

### Decision 3: Not intervening when coordinator called convergence after Round 2

**Decision**: Accept the coordinator's convergence judgment.
**Information used**: critic_round2.md's 5 objections were refinements of existing themes (internal consistency checks) rather than new factual challenges. The coordinator's summary identified this correctly. Both parties had independently signaled "debate converging" in their CC messages.
**Tool/documentation that helped**: mode-debate.md's convergence criteria: "Debate ends when Critic has no new objections" and "CIRCULAR: Same arguments repeating with no new evidence."
**What was missing**: A way to verify the coordinator's convergence judgment independently without re-reading all files myself. A structured convergence scorecard (listing each objection as resolved/unresolved) would have made this more verifiable.

---

### Decision 4: Shut down agents without conducting retrospective

**Decision**: Incorrect — shut down immediately after final report confirmed.
**Information used**: None (the retrospective requirement was not in the Leader's active checklist).
**What was missing**: A retrospective reminder step in TEAM_EXECUTION_PLAN.md between report confirmation and shutdown.

---

## Q3 — Reusable Patterns

*"What would be useful for a DIFFERENT team working on a DIFFERENT task?"*

### Pattern 1: Structured Phase 1 research foundation before debate

For any investigation debate, invest in a dedicated Phase 1 research document before spawning Generator and Critic. The research document should use explicit status labels (e.g., [Direct Equivalent] / [Partial] / [No Equivalent]) to give the debate a shared analytical vocabulary.

**Why it worked**: The Generator's Round 1 analysis could cite specific rows and status labels from phase1_research.md. The Critic's objections could quote specific evidence from the same document. Without this shared foundation, the debate would have spent rounds arguing about facts rather than interpreting them. The evidence rule ("debate agents may only use phase1_research.md") also constrained the debate scope and prevented it from becoming a second research phase.

**Reuse scope**: Any investigation or analysis debate where facts are disputed. Not needed for code review debates where the artifact under review is the shared foundation.

---

### Pattern 2: Explicit concession taxonomy in Generator's spawn prompt

The Generator's Round 2 opened with: "I concede Objections 2, 4, 5, and 8 in full or in substantial part. I partially concede Objections 3 and 6. I maintain my position on Objections 1 and 7."

This explicit taxonomy (concede / partially concede / maintain) made the debate dramatically more efficient. The Critic could immediately focus Round 2 on non-conceded points. The Coordinator could track convergence by counting remaining active objections.

**Reuse scope**: All debate topologies. Should be added to the Generator's spawn prompt template as a required structure for Round 2+ rebuttals.

---

### Pattern 3: Coordinator summary as structured handoff document

The coordinator_summary.md format — (1) points Generator defended, (2) points Critic challenged, (3) unresolved questions, (4) agreed-upon gap inventory, (5) recommendation to synthesizer — was a highly effective structured handoff to the synthesizer. The synthesizer could produce a coherent final report without re-reading all debate files from scratch.

**Reuse scope**: Any debate topology. Should be standardized in the debate-teams skill as the required format for coordinator_summary.md.

---

### Pattern 4: Unresolved questions as first-class output

Both the coordinator summary and the final report treated unresolved questions as an explicit output category equal in importance to resolved findings. The 5 unresolved questions in the final report (Section 6) were as analytically valuable as the conclusions — they precisely located where the investigation hit the limits of available evidence.

**Reuse scope**: All investigation and research tasks. The synthesizer's spawn prompt should always require a "what we don't know" section with equal prominence to "what we found."

---

### Pattern 5: "Precision vs severity" as an anti-pattern to detect

Objection 13 introduced a critical distinction: **improved analytical precision ≠ reduced gap severity**. When a Generator concedes framing errors (e.g., "I was wrong to say centralized"), it clarifies the gap but does not make the gap smaller. Conflating precision improvement with severity reduction is a common Generator failure mode.

**Reuse scope**: All debate topologies. This should be added to the Critic's spawn prompt as a specific thing to watch for: "If the Generator concedes framing errors and then claims the gap is 'narrower,' challenge this. Ask: did the framing error change the actual engineering difficulty, or only the description of it?"

---

### Pattern 6: Evidence rule constrains debate scope effectively

Restricting debate-phase evidence to the Phase 1 research document (with coordinator-authorized exceptions for targeted searches) kept the debate focused. Neither Generator nor Critic used the rule as an excuse to avoid hard questions — both said "not found in Phase 1 research" when appropriate, which was itself informative (it flagged gaps in the research foundation).

**Reuse scope**: Any debate where the research foundation is known to be limited. The coordinator-authorized exception mechanism provided a safety valve without opening the debate to unrestricted new research.

---

## Summary: What to Feed Back into Skills

**To debate-teams skill (spawn prompts / Constitution File template):**
- Generator Round 2+ must use explicit concession taxonomy (concede / partially concede / maintain)
- Generator must wait for Coordinator's CONTINUE/STOP signal before writing next round
- Coordinator must send explicit stop signal to ALL debating agents, not just write coordinator_summary.md
- Coordinator summary format should be standardized (defended / challenged / unresolved / agreed inventory / recommendation)

**To agent-teams-advisor best-practices.md (Leader checklist):**
- Add mandatory retrospective step between final deliverable confirmation and shutdown_request
- Define what "convergence gate" means in team coordination terms

**To SKILLS_IMPROVEMENT_NOTES_POST_EXECUTION.md:**
- Full write-up of retrospective process failure and how to prevent it
- Convergence gate missing from Constitution File template
