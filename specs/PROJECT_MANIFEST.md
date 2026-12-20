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
- **Version control:** Conventional Commits.

## 4. Project Structure (Context Map)
*The following directory structure holds the specifications for this project, organized by the Dual-Track Architecture:*

### Track Alpha: Data Product (The "What" - Business Value)
*Focus: Functional Requirements, OKRs, User Needs, and Data Entities.*
- `/specs/pages/product.md`
    - *Focus:* Prioritization and Value Delivery. How you manage the lifecycle of a data product.
        - *Visual:* A Lean Canvas or a prioritization matrix (MoSCoW) for a hypothetical project.
- `/specs/pages/analytics.md`
    - *Focus:* "User Needs." Transitioning from "Data" to "Decisions."
    - *Visual:* Mockup dashboards or Mermaid ML sequence diagrams showing a user request flowing into a specific insight.
- `/specs/pages/strategy.md`
        - *Focus:* The "How" of your thinking. Showcase the Wardley Maps and strategic frameworks.
        - *Visual:* Interactive or high-fidelity Wardley Maps (via Mermaid ML).

### Track Beta: Data Platform (The "How" - Engineering Integrity)
*Focus: Non-Functional Requirements (NFRs), Tooling, Infrastructure, and Scalability.*
- `/specs/pages/pipelines.md`
    - *Focus:* "Flow" and "Integrity." Showcasing how you move data from raw to reliable.
    - *Visual:* Mermaid ML flowcharts showing pipeline architecture and error-handling logic.
- `/specs/pages/infrastructure.md` (New)
    - *Focus:* The "Plumbing." Tool selection, compute orchestration, and data lineage.
    - *Visual:* A "Data Tooling" map showing the tech stack ecosystem.

### Navigation & Identity
- `/specs/pages/home.md`
    - *Focus:* High-level value proposition and "The Hook."
    - *Visual:* "Current Status" card and quick links to both Product and Platform tracks.
- `/specs/pages/about.md`
    - *Focus:* The "Human Element." Your journey from "Technician" to "Product Leader."
    - *Visual:* A timeline of your career evolution.
- `/specs/pages/logs.md`
        - *Focus:* "Work in Progress." Documenting the journey of building this site and learning new tools.
    - *Structure:* Short, timestamped entries.

- `/specs/components/` - Reusable UI/Visual components (Mermaid ML definitions, etc.).
- `/specs/voice/` - Voice & Style guide for content review.
    - `voice.md` - A set of heuristics for the "Senior Product Engineer" (AI) to ensure all portfolio content aligns with the "Passionate Expert" persona.

## 5. Active Project State
- **Current Milestone:** Implementing Dual-Track Bifurcation in Site Map.
- **Current Focus:** Architecture Design (Separating Functional vs. Non-Functional Requirements).
## 6. Immutable Rules
- Flag all technical debt immediately.
- No hardcoded secrets.