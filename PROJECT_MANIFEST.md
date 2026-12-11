# Project Manifest: Andrew Campbell's Portfolio Site

## 1. Core Identity
- **Owner:** Andrew Campbell (Data Product Manager)
- **Mission:** Showcase technical depth in data products (pipelines, semantic modeling, BI) while projecting an approachable, "Passionate Expert" persona.
- **Tone:** Lighthearted but professional. Human, not robotic.

## 2. Tech Stack
- **SSG/Engine:** Quartz 5
- **Source of Truth:** Obsidian Vault
- **Deployment:** GitHub Pages & GitHub Actions
- **Diagramming:** Mermaid ML

## 3. Development Methodology
- **Approach:** Specification-Driven Development.
- **Workflow:** Each page or component requires a corresponding Specification File before development begins.
- **Naming:** Semantic and descriptive.
- **Version Control:** Conventional Commits.

## 4. Project Structure (Context Map)
*The following directory structure holds the specifications for this project:*
- `/specs/pages/` - Individual page specifications (Objectives, Content, Visuals).
    - home.md
        - *Focus:* High-level value proposition and "The Hook."
        - *Visual:* "Current Status" card (showing your current learning/projects) and quick links to core pillars.
    - about.md
        - *Focus:* The "Human Element." Your journey from "Technician" to "Product Leader."
        - *Visual:* A timeline of your career evolution.
    - pipelines.md
        - *Focus:* "Flow" and "Integrity." Showcasing how you move data from raw to reliable.
        - *Visual:* Mermaid ML flowcharts showing pipeline architecture and error-handling logic.
    - analytics.md
        - *Focus:* "User Needs." Transitioning from "Data" to "Decisions."
        - *Visual:* Mockup dashboards or Mermaid ML sequence diagrams showing a user request flowing into a specific insight.
    - product.md
        - *Focus:* "Prioritisation" and "Value Delivery." How you manage the lifecycle of a data product.
        - *Visual:* A Lean Canvas or a prioritization matrix (MoSCoW) for a hypothetical project.
    - stategy.md
        - *Focus:* The "How" of your thinking. Showcase the Wardley Maps and strategic frameworks.
        - *Visual:* Interactive or high-fidelity Wardley Maps (via Mermaid ML).
    - logs.md
        - *Focus:* "Work in Progress." Documenting the journey of building this site and learning new tools.
        - *Structure:* Short, timestamped entries
- `/specs/components/` - Reusable UI/Visual components (Mermaid ML definitions, etc.).
- `/specs/voice/` - Voice & Style guide for content review.
    - voice.md
        - A set of heuristics for the "Senior Product Engineer" (AI) to ensure all portfolio content aligns with the "Passionate Expert" persona. Focuses on clarity, technical depth, and the "Human Element.

## 5. Active Project State
- **Current Milestone:** [e.g., Defining Site Map / Initializing About Page Spec]
- **Current Focus:** [e.g., Architecture Design]

## 6. Immutable Rules
- Flag all technical debt immediately.
- No hardcoded secrets.