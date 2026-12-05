# Design Decision & Layer Allocation (`design-decision.md`)

## 1. Purpose

Effective prompt engineering is not about packing all available information into a prompt. It is about **architectural allocation**: deciding which layer of an AI system should own each piece of information, rule, or capability.

This document defines the allocation matrix and decision rules shared by `Prompt Designer` (to decide what to include or exclude) and `Prompt Evaluator` (to detect misplaced responsibilities).

---

## 2. System Layer Allocation Matrix

Before writing an instruction into a prompt, determine its optimal home across the system stack:

| Information or Capability | Primary Carrier | Rationale |
| :--- | :--- | :--- |
| Core objective, role framing, and high-level behavioral rules | **Prompt (System / Developer)** | Sets the highest-priority behavioral direction for the model. |
| Per-request dynamic data and user inputs | **Context / User Input** | Keeps static instructions decoupled from untrusted or changing data, reducing prompt injection risk. |
| Large reference corpora, domain manuals, and frequently updated facts | **RAG / External Context** | Prevents prompt bloat and allows knowledge updates without re-deploying prompts. |
| Tool invocation permissions, rate limits, and execution safety | **Runtime / Tool Configuration** | Security and access control must be enforced deterministically, never by natural-language politeness. |
| Deterministic business rules, math, and exact lookups | **Application Code** | Deterministic logic belongs in deterministic software, not probabilistic text generation. |
| Strict output formats, field types, and enum values | **Structured Output / Schema** | API-level grammar/schema enforcement is far more reliable than prose formatting instructions. |
| Output correctness, factual verification, and compliance checks | **Validator / External Evaluation** | Independent verification outperforms asking the model to "double-check its own work." |
| Multi-step workflow state and persistent user memory | **Runtime / State / Database** | Context windows are transient; durable state belongs in external storage. |
| Reasoning depth, verbosity defaults, and sampling behavior | **Model / API Parameters** | Native controls (e.g., `effort`, `reasoning_effort`, `temperature`) outperform text-based persuasion. |

---

## 3. Core Allocation Rules

### Rule 1: Offload Deterministic Logic and Hard Boundaries to Code/Runtime
- **Conclusion:** Never use prompt instructions as the sole enforcement mechanism for security permissions, exact calculations, or rigid business rules.
- **Applicable Conditions:** All production AI systems and agentic workflows.
- **Rationale / Source:** LLMs are probabilistic. Natural-language prohibitions ("Never call the delete API") can be bypassed by edge cases or prompt injection.
- **Exceptions:** Lightweight prototyping or human-in-the-loop chat where no external runtime exists (must be explicitly documented as a temporary limitation).
- **Verification Method:** Static review for security/validation phrases in the prompt; runtime testing with adversarial inputs.

### Rule 2: Enforce Structure via Schema, Explain Semantics via Prompt
- **Conclusion:** Use API-level Structured Outputs / JSON Schema to enforce syntax and types; use the prompt only to explain *what* the fields mean and *how* to populate them.
- **Applicable Conditions:** Tasks requiring machine-readable outputs (JSON, XML, typed payloads) on models/APIs that support structured outputs.
- **Rationale / Source:** Official guidance across OpenAI, Anthropic, and Google prioritizes native schema constraints over prose instructions like "Output ONLY valid JSON without markdown backticks."
- **Exceptions:** Target models or environments without native structured output support (in which case, pair explicit format instructions with a deterministic parser/retry loop in code).
- **Verification Method:** Check whether the prompt redundantly describes syntax already covered by a schema, or relies solely on prose for strict parsing.

### Rule 3: Separate Static Instructions from Dynamic Data
- **Conclusion:** Keep reusable task instructions in the system/developer prompt and inject per-request documents, records, or user queries as clearly delimited user/context inputs.
- **Applicable Conditions:** Any prompt executed repeatedly across varying inputs or untrusted user content.
- **Rationale / Source:** Mixing instructions and raw data increases the risk of instruction override (prompt injection) and complicates version control and caching.
- **Exceptions:** One-off, ad-hoc single-turn prompts written directly by an end user.
- **Verification Method:** Static inspection to confirm dynamic variables are isolated and delimited from core instructions.

### Rule 4: Prefer Native Parameters Over Prompt Boilerplate
- **Conclusion:** Control reasoning depth, output constraints, and tool-use modes via API parameters whenever available, rather than adding verbose natural-language nudges.
- **Applicable Conditions:** Modern foundation and reasoning models exposing native controls (e.g., reasoning effort, structured outputs, tool-choice flags).
- **Rationale / Source:** Capability Internalization Axiom—legacy boilerplate adds latency/token cost and can conflict with native model tuning.
- **Exceptions:** Models that lack the corresponding API parameter.
- **Verification Method:** Audit prompt text for legacy nudges (e.g., "think step by step", "be 100% sure") that duplicate native parameters.

---

## 4. Quick Triage Questions

When deciding whether a requirement belongs in the prompt, ask:

1. **Is this a security or permission boundary?** → Move to **Runtime / Tool Config**.
2. **Must this be 100% deterministic or mathematically exact?** → Move to **Code / Tool**.
3. **Is this a strict syntactic format?** → Move to **Structured Output / Schema** (keep only semantic guidance in the prompt).
4. **Does this knowledge change frequently or exceed a few paragraphs?** → Move to **RAG / Context**.
5. **Does the model API already expose a parameter for this?** → Move to **API Parameters**.

If the answer to all five is **No**, the requirement likely belongs in the **Prompt**.
