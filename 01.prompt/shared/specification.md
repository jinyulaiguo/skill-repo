# Modern Prompt Design Specification (v0.1)

## 1. Purpose & Scope

This specification defines the shared theoretical foundation, architectural boundaries, and decision-making standards used by both **Prompt Designer** and **Prompt Evaluator**.

- **What this specification is:** A model-agnostic engineering framework for task modeling, system boundary allocation, and prompt design/diagnosis.
- **What this specification is not:** A static list of prompt templates, stylistic tricks, or scoring rubrics.
- **Relationship to Skills:** `Prompt Designer` and `Prompt Evaluator` share the knowledge in `shared/` but maintain independent workflows. They do not invoke each other automatically and cannot substitute for one another.

---

## 2. Core Axioms

All prompt design and evaluation decisions must adhere to three foundational axioms:

### Axiom 1: Prompt as a System Component
A prompt is one component within an AI software architecture, not a universal substitute for engineering. Never convert responsibilities that belong to deterministic code, schema validation, tool permissions, state management, or external evaluation into additional natural-language instructions.

### Axiom 2: Capability Internalization First
As foundation models evolve, legacy prompting techniques (e.g., manual Chain-of-Thought boilerplate, persuasive filler, natural-language JSON enforcement) are progressively internalized into native model capabilities or API parameters. **Always prefer native capabilities and API/runtime controls over prompt text.**

### Axiom 3: Static Analysis Is Not Dynamic Evaluation
Static inspection of a prompt can identify logical contradictions, missing information, boundary violations, and potential risks. It **cannot** prove or quantify real-world runtime performance (e.g., accuracy gains, latency, or cross-model superiority). Empirical verification belongs strictly to an external evaluation system.

---

## 3. Meta-Structure for Design Rules

Because model capabilities evolve rapidly, design recommendations must never be treated as permanent dogma. Every normative rule across this specification and its companion documents should be framed with five explicit attributes:

1. **Conclusion:** The recommended design or diagnostic practice.
2. **Applicable Conditions:** The task types, model generations, or runtime environments where the rule holds.
3. **Rationale / Source:** Official vendor guidance, architectural principles, or empirical engineering evidence.
4. **Exceptions:** Boundary cases where the rule should not be applied.
5. **Verification Method:** How to confirm effectiveness via static review or external runtime testing.

---

## 4. Shared Architecture Principles

1. **Task-First Design:** Understand and model the underlying task before writing or critiquing prompt text. Never evaluate a prompt in isolation from its intended task.
2. **Model-Agnostic by Default:** Assume a modern general-purpose foundation model unless the user explicitly specifies a target model. Apply vendor-specific adaptations only on demand.
3. **Proportional Control:** Match instruction granularity and model autonomy to the nature of the task. Avoid unnecessary step-by-step micromanagement when the model can plan reliably.
4. **Evidence-Based Diagnosis:** Separate confirmed textual defects from potential risks and untested hypotheses.

---

## 5. Knowledge Map (`shared/`)

This specification serves as the entry point to the shared knowledge base:

| File | Responsibility |
| :--- | :--- |
| `task-modeling.md` | The 10-dimension Task Object Model and on-demand modeling rules. |
| `design-decision.md` | Allocation rules deciding what belongs in Prompt vs. Context, RAG, Schema, Code, or Runtime. |
| `context-and-constraint.md` | Structuring context, delimiters, long-context layout, and effective constraint expression. |
| `autonomy-and-runtime.md` | Task autonomy tiers (Constrained / Semi-open / Open-ended) and runtime boundary anti-patterns. |
| `model-adaptation.md` | Default model-agnostic baseline and versioned adaptation cards for OpenAI, Anthropic, and Google models. |
| `terminology.md` | Canonical definitions for shared concepts, defect categories, and evidence statuses. |
