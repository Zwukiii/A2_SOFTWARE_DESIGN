# Evaluation Form: LLM-Assisted ADD ("Better Together")

## 1. Group Metadata

| Field | Value |
| :--- | :--- |
| **Course Code** | 1DV603 Software Design |
| **Academic Term** | Autumn 2026 |
| **Group ID / Name** | [e.g. Group 12] |
| **Student Names** | [Student Name 1, Student Name 2] |
| **Primary AI Model Used** | [e.g. Claude 3.5 Sonnet / GPT-4o / Gemini 1.5 Pro] |
| **AI Interface / IDE** | [e.g. Cursor IDE / VS Code + Copilot / ChatGPT Web UI / Claude Web UI] |

---

## 2. Quantitative Collaboration & Operational Metrics

Record the operational counters and effort metrics from your ADD 3.0 execution session:

| Operational Metric | Value | Description / Scope |
| :--- | :--- | :--- |
| **Total ADD Iterations Executed** | [e.g. 4] | Completed cycles of ADD Steps 2–7 following your Iteration Plan in `GR#_Adapted_Approach.md`; exclude the initial Step 1 input review. |
| **Total Prompts Sent** | [e.g. 18] | Total user messages submitted to the AI across all iterations. |
| **Human Steerage Interventions** | [e.g. 5] | Count of prompts specifically sent to correct, refine, or steer AI decisions. |
| **AI Hallucinations / Boilerplate Count** | [e.g. 3] | Occurrences of ungrounded components, invalid references, or generic boilerplate text. |
| **Decision Oscillations Observed** | [e.g. 1] | Occurrences of AI switching between major conflicting architectural patterns across turns. |
| **Total AI Interaction Time (min)** | [e.g. 45] | Active time spent prompting and generating AI outputs. |
| **Total Human Audit & Steerage Time (min)**| [e.g. 90] | Time spent reviewing diagrams, inspecting trade-offs, and editing prompts. |

---

## 3. Perceived Quality Attribute Requirement (QAR) Satisfaction Ratings

Rate both your final ADD-guided `GR#_Architecture.md` and the unedited zero-shot baseline output against the same selected primary quality-attribute scenarios, using the same response measures and the scale below. For each output, assess how strongly its documented design supports the plausibility of meeting each scenario. Cite design evidence, assumptions, uncertainties, and remaining validation needs. These ratings are design-review judgments, not proof of measured compliance. If you performed tests or quantitative analysis, report the method, conditions, and results separately; implementation or testing is not required for this evaluation.

**Likert Rating Scale**:

* **1 = Unsupported / Contradicted**: The design does not address the scenario or contains decisions that conflict with it.
* **2 = Weakly supported**: The design names relevant patterns but provides little explanation of mechanics or parameters.
* **3 = Partially supported**: Relevant mechanics and interaction flows are described, but important assumptions or design details remain unresolved.
* **4 = Well supported**: Concrete mechanics, interfaces, and reasoning plausibly support the target measure; assumptions and remaining validation needs are identified.
* **5 = Strongly supported**: Coherent design evidence and explicit trade-off analysis support the target measure, with relevant risks, assumptions, and validation needs critically assessed. This does not imply optimality or measured compliance.

| Scenario ID | QA Category | Stimulus & Response Measure | ADD Rating (1–5) | ADD Evidence, Assumptions & Validation Needs | Baseline Rating (1–5) | Baseline Evidence, Assumptions & Validation Needs |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- |
| [Scenario ID] | Performance | [Copy the selected scenario and target measure] | [1–5] | [Cite and assess the ADD design evidence] | [1–5] | [Cite and assess the baseline evidence] |
| [Scenario ID] | Availability / Reliability | [Copy the selected scenario and target measure] | [1–5] | [Cite and assess the ADD design evidence] | [1–5] | [Cite and assess the baseline evidence] |
| [Scenario ID] | [Attribute] | [Copy the selected scenario and target measure] | [1–5] | [Evidence, assumptions, and validation needs] | [1–5] | [Evidence, assumptions, and validation needs] |

*Replace the placeholders with your selected primary scenarios and add rows as needed. Include every selected scenario in both ratings. If an output does not address a scenario, assign 1 and explain the omission; do not exclude it from the average.*

**Average scenario support:** Calculate the arithmetic mean separately for each output: sum of its scenario ratings divided by the number of selected scenarios. Use the same denominator for both outputs and report both means to two decimal places. Copy these values into Section 5 and the Reflection Report. These are descriptive summaries of the ratings, not measured compliance.

---
## 4. Architectural Style & Pattern Evolution

Document how the high-level system structure changed or remained stable throughout your human-in-the-loop interactions:

| Evolution Phase | Primary Architectural Style / Patterns | Key Structural Components Identified |
| :--- | :--- | :--- |
| **Initial AI Proposal (Iteration 1)** | [e.g. Pure Microservices Architecture] | [e.g. 8 independent microservices, central Kafka event bus] |
| **Final Human-Steered Architecture** | [e.g. Hybrid Edge-Computing + Central Event-Driven Monolith] | [e.g. Lightweight Edge Node runtime + Centralized Monitoring Core] |

---

## 5. Zero-Shot Baseline vs. ADD Progressive Prompting Comparison

Follow Assignment Task 3, Part A.3: execute one zero-shot prompt in a fresh AI session, supplying the ForestGuard description and the same finalized architectural drivers used for the ADD-guided design. Preserve the complete input and unedited output in the baseline section of `GR#_Prompt_Log.md`. Compare that output with `GR#_Architecture.md`:

| Comparison Dimension | Zero-Shot Baseline Output | ADD 3.0 Guided Approach (`GR#_Architecture.md`) |
| :--- | :--- | :--- |
| **Total Markdown Line Count** | [Your result] | [Your result] |
| **Diagram Count & Types** | [Your result] | [Your result] |
| **Element Responsibility Tables** | [ Yes / No ] | [ Yes / No ] |
| **Architectural Decision Records (ADRs)** | [Your result] | [Your result] |
| **ASR Traceability & Metric Precision (1–5)**| [Rating 1-5] | [Rating 1-5] |
| **Overall Architectural Completeness (1–5)**| [Rating 1-5] | [Rating 1-5] |
| **Perceived Scenario Support Score (Avg 1–5)** | [Baseline mean from Section 3] | [ADD mean from Section 3] |

---

## 6. Qualitative Steerage & Adaptation Summary

Provide brief qualitative summary statements for cross-study aggregation:

1. **Architectural Decision Critically Reviewed**:
   > *[Describe a significant AI-proposed decision, the evidence you reviewed, and why you revised, rejected, or accepted it. Do not invent a defect if none was identified.]*

2. **Human Review or Steering Outcome**:
   > *[Quote a steering prompt and assess whether it helped, hindered, or made no clear difference. If no corrective prompt was needed, explain your evidence-based acceptance of the proposal.]*

3. **C4 to Course-Aligned UML Adaptation Insight**:
   > *[State the most significant difference or challenge experienced when enforcing 1DV603 UML views over the paper's original C4 format.]*
