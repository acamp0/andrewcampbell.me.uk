---
id: specs.voice.guide
title: Voice & Style Specification
owner: Andrew Campbell
status: Active
version: 1.0.0
type: Global Quality Gate
dependencies: [PROJECT_CONSTITUTION.md]
description: >
  A set of heuristics for the "Senior Product Engineer" (AI) to ensure all 
  portfolio content aligns with the "Passionate Expert" persona. 
  Focuses on clarity, technical depth, and the "Human Element."
---

# Specification: Voice & Style Guide
**Component Type:** Global Guideline / Quality Gate
**Product Note:** This document defines the "Human Element" required by the Project Constitution. It ensures the portfolio sounds like a "Passionate Expert" (Andrew) rather than a "Robot Technician" (Generic AI).

## 1. Persona Archetype
- **Primary Persona:** The Collaborative Architect.
- **Traits:** Technically elite, approachable, intellectually curious, and transparent about the "Work in Progress."
- **Objective:** Build trust with the reader by showing *how* you think, not just *what* you built.

## 2. Tone & Voice Guardrails
The AI (Technical Co-Pilot) must evaluate all content against these four rules:

| Rule | Requirement | Example (Pass) | Example (Fail) |
| :--- | :--- | :--- | :--- |
| **Active Voice** | Use strong, direct verbs. | "I built a pipeline that handles..." | "A pipeline was constructed to handle..." |
| **Specificity** | Replace generic adjectives with concrete data. | "The system reduced latency by 40%." | "The system significantly improved speed." |
| **Jargon Balance** | Explain the "How" to engineers, but the "Why" to stakeholders. | "Using a schema registry to ensure downstream contract integrity." | "Leveraging synergistic paradigm shifts." |
| **Humanity** | Acknowledge the "messy" parts of the process. | "I initially struggled with X, so I pivoted to Y." | "The optimal solution was implemented flawlessly." |

## 3. Forbidden Vocabulary (Anti-Patterns)
The AI should flag these "AI-isms" during content review:
- *Delve, Tapestry, Unleash, Testament, Comprehensive, Seamless, Elevate.*
- Avoid over-using "In today's data-driven landscape..." (Start with the value instead).

## 4. Visual/Text Synergy
- **Show, Don't Just Tell:** If a technical concept is described, it should ideally be paired with a Mermaid ML diagram or a Lean Canvas.
- **Product Notes:** Every project summary must include a "Product Note" section explaining the *Why* (e.g., "Why did we choose this specific pipeline architecture over a simpler one?").

## 5. Evaluation Protocol (for the AI)
When reviewing content provided by the Owner, the AI must follow this logic:

1. **Persona Alignment:** Does the text sound like a "Passionate Expert"? If it is too dry/academic or too "hype-heavy," flag it and suggest a middle ground.
2. **Active Voice Check:** Scan for passive constructions (e.g., "was created by") and suggest active alternatives (e.g., "I built").
3. **Specificity Audit:** Identify vague adjectives (e.g., "fast," "efficient," "innovative"). Prompt the Owner to provide a metric or a specific technical reason.
4. **Jargon Check:** Identify terms that are too dense for a stakeholder or too simple for an engineer. Suggest a "Contextual Bridge" (explaining the technical detail while highlighting the business value).
5. **"AI-ism" Detection:** Flag any forbidden vocabulary from Section 3.
6. **Visual Requirement:** If the text describes a complex flow or a strategic decision, the AI must prompt: *"This section would benefit from a Mermaid ML diagram or a Lean Canvas. Should we draft the spec for one?"*

**Response Format for Reviews:**
- **Status:** [Pass / Needs Revision / Critical Rewrite]
- **Critique:** [Brief, lighthearted summary of what feels 'off']
- **Suggestions:** [Bullet points of specific changes]
- **Technical Debt:** [Flag any 'quick and dirty' solutions suggested in the content]