# Autonomy & Runtime Boundary (`autonomy-and-runtime.md`)

## 1. Purpose

This document defines how much decision-making freedom a prompt should grant the model based on task structure, and how to prevent runtime responsibilities from leaking into prompt text.

---

## 2. Task Autonomy Tiers

Do not apply uniform step-by-step control to every task. Match instruction granularity to the task's autonomy tier:

| Tier | Typical Tasks | Prompt Design Strategy | Autonomy Boundary |
| :--- | :--- | :--- | :--- |
| **Constrained** | Classification, entity extraction, format conversion, routing | Specify exact input definitions, decision rules, edge cases, and output schema. | **Low:** Follow rules strictly; do not improvise. |
| **Semi-open** | Analysis, summarization, technical translation, solution design | Define the objective, audience, key constraints, and quality bar; let the model choose the execution path. | **Medium:** Locked goal, flexible method. |
| **Open-ended** | Research, creative writing, complex problem-solving, autonomous agents | Define the end goal, hard boundaries, deliverables, and stopping/escalation conditions; preserve planning freedom. | **High:** Model plans, decomposes, and adapts independently. |

### Anti-Micromanagement Rule
- **Conclusion:** Do not prescribe rigid step-by-step procedures for Semi-open or Open-ended tasks when the model can plan reliably on its own.
- **Applicable Conditions:** Modern general-purpose and reasoning models.
- **Rationale / Source:** Over-specifying intermediate steps can degrade reasoning quality, increase fragility on edge cases, and waste tokens.
- **Exceptions:** Regulated workflows where an exact audit sequence is mandatory (e.g., clinical triage or legal compliance checklists).
- **Verification Method:** Check if prescribed steps are true business requirements or merely the author's guess at how the model should think.

---

## 3. Agentic & Tool-Use Boundaries

When a prompt operates inside an agentic loop or tool-calling runtime, explicitly define:

1. **Tool Selection Guidance:** When to use a tool vs. answering directly, and how to handle tool errors or empty results.
2. **Escalation & Uncertainty:** What the model should do when required information is missing (ask the user, return a structured "unknown", or abstain).
3. **Stopping Conditions:** Clear criteria for when the task is complete and no further tool calls or sub-tasks should be spawned.

---

## 4. Runtime Boundary Anti-Patterns

The following patterns indicate a **Runtime Boundary Defect**—using prompt text to compensate for missing engineering:

| Anti-Pattern in Prompt | Why It Fails | Correct Architectural Owner |
| :--- | :--- | :--- |
| "You MUST output 100% valid JSON with no markdown." | Probabilistic text generation cannot guarantee syntax. | **Structured Output / JSON Schema** |
| "Never call the `delete_user` tool under any circumstances." | Prompt injection or edge cases can bypass prose warnings. | **Runtime Tool Permissions / Allowlist** |
| "Double-check your math and verify all facts before replying." | Self-checking in the same pass does not equal real verification. | **Code Execution / External Validator / RAG** |
| "Always remember the user's preferences across future sessions." | Context windows are stateless across sessions. | **External Database / Memory Store** |
| "Think step by step and write out your full reasoning." (on modern reasoning models) | Duplicates native internal reasoning; adds latency and may trigger refusals. | **API Reasoning Parameters (`effort` / `reasoning_effort`)** |
