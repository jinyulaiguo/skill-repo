# Task Modeling (`task-modeling.md`)

## 1. Purpose

Task modeling is the mandatory first step before constructing a prompt (`Prompt Designer`) or diagnosing an existing one (`Prompt Evaluator`). Its goal is to extract the true operational requirements of a task rather than reacting to surface-level wording.

---

## 2. The 10-Dimension Task Object Model

Use the following 10 dimensions to analyze and represent a task:

| Dimension | Core Question | Scope & Examples |
| :--- | :--- | :--- |
| **Task** | What is the model fundamentally expected to accomplish? | Core objective (e.g., classify support tickets, synthesize legal risk), not the user's draft phrasing. |
| **Input** | What data will the model receive at runtime? | Plain text, structured JSON, multi-turn history, images, documents, or dynamic template variables. |
| **Outcome** | What final deliverable must be produced? | Format, audience, tone, length, and downstream consumer (human reader vs. automated parser). |
| **Context** | What background knowledge is required to succeed? | Domain rules, reference documents, user state, or situational background. |
| **Constraints** | What rules must be followed and what is strictly forbidden? | Hard business rules, compliance boundaries, style restrictions, and scope limits. |
| **Capabilities** | What external tools or resources can the model access? | Function calls, APIs, RAG search, code execution, or multimodal vision/audio processing. |
| **Autonomy** | Which decisions may the model make independently? | Task decomposition, tool selection, handling ambiguity, or deciding when to stop/escalate. |
| **Acceptance Criteria** | What makes an output demonstrably acceptable? | Observable quality bars, accuracy thresholds, required fields, or failure conditions. |
| **Runtime Boundary** | Which responsibilities belong outside the prompt? | Authentication, tool permissions, schema validation, retries, and persistent state. |
| **Model Target** | Which model (if any) will execute this prompt? | Defaults to a modern general-purpose model unless a specific family/version is named. |

---

## 3. Discovery & On-Demand Modeling Rules

The 10-dimension model is an **analytical framework, not a mandatory questionnaire or output template**.

1. **Proportional Depth:** Only model dimensions that materially affect the design or diagnosis.
   - *Simple task (e.g., sentiment classification):* Focus on `Task`, `Input`, `Outcome`, and `Constraints`.
   - *Complex task (e.g., autonomous research agent):* Model all 10 dimensions, emphasizing `Capabilities`, `Autonomy`, `Acceptance Criteria`, and `Runtime Boundary`.
2. **Explore First, Ask Second:** If a question can be answered by inspecting existing project files, codebase, schemas, tool definitions, or current prompts, **explore the project instead of asking the user**.
3. **Walk the Design Tree Along the Frontier:** Treat unresolved requirements as a dependency tree. In each turn, ask only the independent questions on the current **frontier** whose upstream dependencies are already settled. Never ask downstream questions that depend on an unanswered upstream decision.
4. **Always Provide a Recommended Answer:** Attach a concrete recommended answer to every question, phrased so the user can accept it with a simple `yes`.
5. **Separate Grillable from Ungrillable:**
   - **Grillable:** Scope, downstream consumer, failure modes, constraint priority tie-breakers, autonomy tier, and runtime boundaries. Resolve these through questioning.
   - **Ungrillable:** Empirical model performance, subtle wording preferences, or latency/accuracy trade-offs. Record these as hypotheses for external testing rather than debating them in the abstract.
6. **Exit & Confirmation:** Stop interviewing once the frontier is empty (no unresolved high-leverage assumptions remain) or when the user explicitly requests to fast-track. Surface the modeled task and confirm before proceeding.

---

## 4. Standard Task Specification Summary

When surfacing the modeled task to the user (e.g., in `Prompt Designer` outputs or `Prompt Evaluator` baselines), summarize only the active dimensions:

- **Objective:** Concise statement of the core task.
- **Input:** Expected runtime input type and structure.
- **Expected Outcome:** Deliverable format, audience, and key quality bar.
- **Key Constraints:** Non-negotiable rules or exclusions.
- **Target Model & Runtime:** Specified model (or `Model-Agnostic`) and relevant external boundaries.
- **Assumptions:** Any inferred defaults that the user should verify.
