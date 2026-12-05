# Shared Terminology (`terminology.md`)

Canonical definitions shared by `Prompt Designer` and `Prompt Evaluator`.

## Core Concepts

- **Task Object Model:** The 10-dimension analytical framework (`Task`, `Input`, `Outcome`, `Context`, `Constraints`, `Capabilities`, `Autonomy`, `Acceptance Criteria`, `Runtime Boundary`, `Model Target`) used to understand a task before designing or evaluating a prompt.
- **Design Tree & Frontier:** A dependency-ordered model of task decisions. The **Frontier** is the set of currently independent, unresolved questions whose upstream dependencies are already settled.
- **Grillable vs. Ungrillable:**
  - *Grillable:* Logical, architectural, scope, and boundary questions that can be resolved through structured questioning before writing or evaluating a prompt.
  - *Ungrillable:* Empirical model behaviors (e.g., exact accuracy, subtle phrasing sensitivity, latency) that cannot be settled through discussion and must be handed off to external testing.
- **Runtime Boundary:** The architectural line separating what belongs in prompt text from what belongs in deterministic code, schemas, tool permissions, state management, or external validators.
- **Capability Internalization:** The process by which legacy prompting techniques (e.g., manual CoT, format nudges) become native model behaviors or API parameters.
- **Static Diagnosis:** Evaluation performed strictly on prompt text and stated task requirements, without executing the prompt against live models or test datasets.
- **Dynamic Evaluation:** Empirical testing of a prompt using real model calls, test datasets, benchmarks, and regression suites (owned by an external evaluation system, not these Skills).

## Defect Taxonomy (8 Dimensions)

Used by `Prompt Evaluator` to classify issues (for localization, not mandatory scoring):

1. **Task Defect:** The core objective is unclear, incorrect, or self-contradictory.
2. **Context Defect:** Required background information is missing, polluted with noise, or poorly positioned.
3. **Constraint Defect:** Constraints are missing, mutually conflicting without priority, or overly restrictive.
4. **Autonomy Defect:** Unnecessary step-by-step micromanagement, or missing decision/escalation boundaries.
5. **Instruction Defect:** Ambiguous wording, redundancy, legacy boilerplate, or factually incorrect instructions.
6. **Output Defect:** Deliverable requirements are vague, unactionable, or unverifiable.
7. **Runtime Boundary Defect:** Responsibilities belonging to code, schemas, tools, or runtime state are improperly delegated to prompt text.
8. **Model Compatibility Defect:** Prompt design conflicts with the capabilities, API controls, or known tendencies of the specified target model.

## Severity Levels

- **Critical:** Directly prevents task completion or causes severe operational/safety failure. Must fix.
- **High:** Highly likely to degrade output quality or reliability. Fix with priority.
- **Medium:** May degrade results in specific edge cases or scenarios. Recommended to fix.
- **Low:** Readability, maintainability, or minor redundancy issues. Fix as needed.

## Evidence Status

Every diagnostic finding must carry one of three epistemic statuses:

- **Confirmed:** Verifiable directly from the prompt text and explicit task requirements (e.g., contradictory constraints, missing input placeholder).
- **Potential:** A reasonable risk based on engineering principles or vendor guidance, whose actual impact has not yet been empirically proven.
- **Untested:** Cannot be judged from static text alone; requires live model runs or benchmark data.
