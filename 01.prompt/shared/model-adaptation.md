# Model Adaptation (`model-adaptation.md`)

## 1. Purpose

This document isolates vendor-specific and generation-specific prompting guidance from the core specification.

- **Default Behavior:** Both `Prompt Designer` and `Prompt Evaluator` operate in **Model-Agnostic Mode** unless the user explicitly names a target model.
- **Hot-Swappable Layer:** When new model generations are released, update only the relevant vendor card below without modifying core skill workflows.

---

## 2. Model-Agnostic Baseline (Default)

When no target model is specified, apply these universal modern practices:
- Write direct, concise instructions without persuasive filler or emotional appeals.
- Use consistent structural delimiters (XML tags or Markdown headings).
- Place long reference materials before task instructions.
- Avoid legacy manual Chain-of-Thought boilerplate unless step-by-step output is a user-facing deliverable.
- Offload strict syntax to schemas and hard boundaries to runtime controls.

---

## 3. Vendor Adaptation Cards

### 3.1 OpenAI (GPT-5 / Reasoning Series)
- **Applicable:** GPT-5 family, o-series reasoning models (2025–2026)
- **Core Style:** Goal-oriented and concise ("Less is More"). Excels at high-precision instruction following and agentic task planning.
- **Structure:** Clean Markdown sections or XML tags; pair with native **Structured Outputs** for strict schemas.
- **Reasoning Control:** Control reasoning depth via the `reasoning_effort` API parameter. Do not add manual "think step by step" prompts.
- **Key Levers:** Explicitly define agentic autonomy boundaries, tool-calling stop conditions, and when to report progress vs. execute silently.

### 3.2 Anthropic (Claude 5 / Opus / Fable Series)
- **Applicable:** Claude 5 family, Opus, Fable series (2025–2026)
- **Core Style:** Direct, literal, and highly responsive to **motivation (explaining *why* a rule exists)** and concrete positive examples.
- **Structure:** **XML tags** (`<context>`, `<instructions>`, `<examples>`) are natively well-parsed and strongly recommended for separating sections.
- **Reasoning Control:** Control depth via `effort` and `thinking` API parameters. **Avoid** instructing the model to write out its internal thinking process in the final response (can degrade quality or trigger safety/extraction refusals).
- **Key Levers:** Explicitly calibrate output verbosity, progress-update cadence in long tool chains, and sub-agent dispatch limits; avoid overly ornate or rhetorical style cues unless requested.

### 3.3 Google (Gemini 3 Series)
- **Applicable:** Gemini 3 family (2025–2026)
- **Core Style:** Precise, direct, and low-fluff. Avoid persuasive or overly wordy language. Treats multimodal inputs (text, image, audio, video) as first-class citizens.
- **Structure:** XML tags or Markdown headings both work well, provided the **format is strictly consistent** within the same prompt.
- **Long Context & Decomposition:** Place all reference data/documents first, followed by the task instructions at the end. For highly complex workflows, prefer chaining focused prompts over overloading a single prompt.
- **Key Levers:** Gemini 3 defaults to concise, direct answers—explicitly specify if you want detailed explanations, conversational tone, or extended document length.
