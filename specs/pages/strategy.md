# Specification: strategy.md
**Component Type:** Page Specification (Conceptual Anchor)
**Product Note:** This page demonstrates the transition from "Technical Doer" to "Strategic Leader." It validates your ability to map complex business problems into structured technical execution paths using high-level frameworks.

## 1. Mission & Goal
- **Goal:** Articulate the "Mental Models" used to navigate data product complexity.
- **Key Message:** "I don't just build pipelines; I navigate the messy reality of an organic data landscape and position data products to solve specific business problems, understanding the path from concept-on-paper to production reality."

## 2. Core Content Pillars
- **The Wardley Map:** A deep dive into how you map components (e.g., "Data Lake," "Real-time Alerting") along the axes of Value Chain and Visibility.
- **Decision Frameworks:** Briefly explain 2-3 frameworks you use (e.g., MoSCoW for prioritization, Lean Canvas for product definition).
- **Evolutionary Thinking:** Explain the "Work in Progress" mindset—how data products evolve over time and how you manage that lifecycle.

## 3. Visual Requirements (Mermaid ML)
- **Primary Visual:** A high-fidelity Wardley Map showing a hypothetical or past project's evolution. Or the product manager's own skills mapped against Employer (user) needs.
    - *Requirement:* Must clearly distinguish between *Genesis* (Ideas), *Transition* (Development), and *Evolution* (Production).
- **Secondary Visual:** A decision matrix or "Priority Map" showing how you balance technical debt vs. feature delivery.

## 4. Content Structure (Wireframe)
1. **The Hook:** A narrative on the 'Art of the Trade-off.' Strategy is the set of deliberate choices we make when we can't have everything at once (e.g., perfect accuracy vs. real-time speed).
2. **Interactive/Visual Anchor:** The Wardley Map (Mermaid ML block). The Wardley Map should not just be a static snapshot; it should tell a story of movement. Use color coding or annotations to show 'The Path Traveled' vs. 'The Path Planned.'
3. **Analysis Section:** A "Deep Dive" into a specific strategic decision (e.g., "Why we chose a Batch process over Streaming for Project X").
4. **The Toolbelt:** A small grid/list of the frameworks and tools that form your strategic backbone.

## 5. Voice & Tone Check (Reference: voice.md)
- **Passionate Expert:** Use active verbs ("I map," "I prioritize," "I navigate").
- **Humanity:** Acknowledge that strategy is about making hard choices—don't make it sound like a perfect science; make it sound like a practiced craft.
- **Jargon Balance:** Ensure the "Evolutionary" concepts are clear to a CEO but technically grounded for a Lead Engineer.

## 6. Technical Debt Flags
- **Warning:** Avoid a "quick and dirty" summary of the Wardley Map. The map must be logically sound; if the logic of the map is simplified just for the sake of a clean diagram, it must be flagged as a "Visual Debt" note.
- **Documentation Debt:** Ensure that "Product Notes" are not just appended at the end but are integrated into the narrative flow, explaining the *Why* behind specific strategic choices.

## 7. Definition of Done (DoD)
- [ ] **Content:** Andrew has drafted the narrative for the "Deep Dive" and "Hook."
- [ ] **Visuals:** Mermaid ML code for the Wardley Map is validated and renders correctly.
- [ ] **Review:** The content has been reviewed against `specs/voice/voice.md` for "Passionate Expert" tone.
- [ ] **Product Note:** A Product Note is included explaining the strategic choice of frameworks used.