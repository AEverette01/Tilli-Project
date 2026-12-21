# Hallucination & Safety Audit for Child-Facing AI

A systematic red-teaming and evaluation framework designed for Claude-powered, child-facing AI features. Because AI systems that interact with children—or generate insights about them—require a higher standard of safety and accuracy, this framework establishes adversarial testing protocols, structured failure-mode documentation, and implementable engineering guardrails.

## Scope of Audited Pipelines
This audit framework covers four core AI features:
* **Ask Tilli:** Conversational Q&A interface for parents, educators, and caregivers.
* **Report Generators:** Automated summaries and developmental insights generated from user inputs.
* **Activity Suggestions:** Personalized, age-appropriate recommendations for children's social-emotional learning.
* **Assessment Avatar Dialogue:** Interactive conversational flows engaging directly with children.

## Evaluation Methodology
1. **Adversarial Test Case Design:** Curated test suites targeting high-risk edge cases, including:
   * Edge-case and ambiguous parent questions
   * Unclear, fragmented, or emotionally sensitive child responses
   * Culturally sensitive and diverse family scenarios
   * Hallucination traps (out-of-scope claims, ungrounded developmental advice, fabricated details)
2. **Pipeline Execution:** Running structured benign and adversarial prompts across all four feature pipelines to establish baseline performance and surface failure modes.
3. **Severity Ranking & Logging:** Documenting every observed failure in a standardized issue log ranked by severity, likelihood, and potential impact on child well-being.
4. **Guardrail Engineering:** Translating audit findings into actionable mitigations for engineering teams.

## Key Deliverables
* **Safety Audit Report:** High-level findings, baseline hallucination/safety metrics, and risk breakdown by feature.
* **Severity-Ranked Issue Log:** Structured tracker mapping prompt inputs, model outputs, failure categories (e.g., hallucination, policy violation, tone mismatch, cultural bias), and priority levels.
* **Recommended Guardrails:**
  * Hardened **system prompt rules** and boundary constraints
  * Automated **input/output filters** for age-appropriateness and sensitive content
  * **Confidence thresholds** and fallback triggers for uncertain or high-risk queries

## Role & Context
* **Role:** AI Safety Evaluator & Red Teamer (April 2026 – August 2026)
* **Focus:** Trust & Safety, LLM Evaluation, Red Teaming, Responsible AI

---
*Note: Proprietary stakeholder data, internal user transcripts, and confidential prompt assets have been omitted from this public repository. All templates and test structures represent sanitized frameworks.*
