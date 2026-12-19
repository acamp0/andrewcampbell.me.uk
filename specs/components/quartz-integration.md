---
id: specs.components.quartz-integration
title: Quartz Integration Specification
owner: Andrew Campbell
status: Active
version: 1.0.0
type: Component Specification
dependencies:
  - ../PROJECT_CONSTITUTION.md
  - ../PROJECT_MANIFEST.md
description: >
  Integrate Quartz 5 as the site's web application layer while keeping the
  existing Obsidian content vault as the source of website content.
---

# Specification: Quartz Integration

## Product Note

Quartz turns the existing Obsidian vault into the published website. Keeping the
vault's files directly in Quartz's standard `content/` directory lets the
application use its default build path without duplicating content.

## Requirements

- Use the Quartz 5 application source and configuration in the repository.
- Use Quartz's standard `content/` directory as the website's content root.
- Move the existing vault contents into `content/` without changing their
  paths relative to the vault or duplicating them.
- Preserve Obsidian Markdown features, including wikilinks, callouts, and
  Mermaid diagrams.
- Configure the site for `andrewcampbell.me.uk` and British English.
- Build static output into `public/`.
- Deploy the built site to GitHub Pages from the default branch using GitHub
  Actions.
- Keep generated files, dependencies, and Quartz's installed plugin cache out
  of version control.

## Acceptance Criteria

1. A local Quartz build reads Markdown from `content/` and succeeds.
2. The generated `public/` site includes Quartz output and the custom-domain
   `CNAME`.
3. The GitHub Actions workflow builds and deploys `public/` on pushes to `main`
   and can also be started manually.
4. Existing vault files remain present with their paths relative to the vault
   preserved.
