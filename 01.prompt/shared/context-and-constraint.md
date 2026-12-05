# Context & Constraint Design (`context-and-constraint.md`)

## 1. Purpose

This document defines how to organize context, delimit mixed inputs, and express constraints clearly so modern models can follow instructions accurately without unnecessary verbosity or ambiguity.

---

## 2. Context Organization Rules

### Rule 1: Consistent Structural Delimiters
- **Conclusion:** Use a single, consistent delimiter style (XML tags such as `<context>`, `<document>`, `<examples>` or clear Markdown headings) to separate instructions, reference material, examples, and user input.
- **Applicable Conditions:** Any prompt combining multiple information types or dynamic inputs.
- **Rationale / Source:** Reduces instruction-data confusion and improves parsing reliability across OpenAI, Anthropic, and Google models.
- **Exceptions:** Single-sentence, ad-hoc prompts with no embedded data.
- **Verification Method:** Static check for mixed delimiter styles or unseparated raw data blocks.

### Rule 2: Reference Material First, Instructions Last (Long Context)
- **Conclusion:** In long-context prompts, place all reference documents or retrieved data at the top, and place the specific task instructions and query at the end with an explicit anchor (e.g., `"Based on the documents above..."`).
- **Applicable Conditions:** Prompts containing long documents, multi-file context, or large RAG payloads.
- **Rationale / Source:** Official long-context guidance (notably Anthropic and Google) shows stronger instruction adherence when the query sits after the data.
- **Exceptions:** Short system prompts where static instructions precede a brief user message in a chat API.
- **Verification Method:** Inspect prompt layout order; compare retrieval/adherence accuracy in evaluation runs.

### Rule 3: Signal Over Volume (Avoid Context Pollution)
- **Conclusion:** Include only context that directly informs the task. Irrelevant background, outdated rules, or conflicting reference snippets degrade attention and increase hallucination risk.
- **Applicable Conditions:** All tasks, especially RAG-backed and multi-turn workflows.
- **Rationale / Source:** High-noise context forces the model to guess which facts matter.
- **Exceptions:** Exploratory tasks where the user explicitly asks the model to sift through raw, unfiltered archives.
- **Verification Method:** Audit whether every context block maps to an active dimension in the Task Object Model.

---

## 3. Constraint Expression Rules

### Rule 4: Explain the "Why" Over Stacking Negative Bans
- **Conclusion:** State constraints directly and concisely. When a constraint is non-obvious, briefly explain the underlying motivation (the *Why*) and prefer positive examples over long lists of negative prohibitions ("Do not X, never Y").
- **Applicable Conditions:** Modern general-purpose and reasoning models.
- **Rationale / Source:** Modern models generalize better from clear intent and positive demonstrations than from brittle negative lists.
- **Exceptions:** Hard compliance, legal, or safety redlines where an explicit prohibition is legally or operationally required.
- **Verification Method:** Check for redundant negative lists or persuasive filler ("It is CRITICAL that you NEVER..."); test edge-case adherence.

### Rule 5: Resolve Constraint Priority Explicitly
- **Conclusion:** Whenever two desirable qualities can conflict (e.g., *literal accuracy* vs. *natural fluency*, or *brevity* vs. *completeness*), explicitly define which takes precedence.
- **Applicable Conditions:** Any task with competing quality dimensions.
- **Rationale / Source:** Unresolved trade-offs are a primary cause of inconsistent outputs and `Constraint Defect` diagnoses.
- **Exceptions:** Single-objective constrained tasks.
- **Verification Method:** Static review for competing adjectives or mutually exclusive requirements without a tie-breaker rule.

### Rule 6: Calibrate Verbosity and Output Scope Explicitly
- **Conclusion:** Explicitly specify target length, detail level, or reporting cadence when default model brevity or verbosity does not match the use case.
- **Applicable Conditions:** Document generation, explanatory chat, and multi-step agentic workflows.
- **Rationale / Source:** Newer model generations default to concise, high-efficiency responses unless told otherwise.
- **Exceptions:** Strict schema-bound extraction or single-label classification.
- **Verification Method:** Check whether the prompt defines expected output scope; verify length distribution on sample runs.
