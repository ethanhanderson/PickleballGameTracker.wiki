# Templates: How to Use

This directory contains canonical templates for wiki pages. Copy the appropriate template to create a new page, then link it from the relevant index page(s):

- Architecture index: `Architecture.md`
- Features index: `Features.md`
- Systems index: `Systems.md`

When opening a PR, include links to the updated wiki page(s) per Documentation Governance.

## Page Types

- Architecture page: high-level system and platform architecture
- Feature or System page: user-facing feature OR cross-cutting system
- Swift Package page: module/package documentation for SPM targets
- Technical Detail page: deep dive on a specific algorithm/spec/decision
- Model Definition page: canonical data model documentation

## Naming and Placement

- Architecture pages live under `architecture/`
- Feature pages live under `features/`
- System pages live under `systems/` (subfolders optional: `data/`, `runtime/`, `ux/`, etc.)
- Model pages live under `systems/data/`
- Package pages can live near their package-specific area, e.g., `architecture/` or a dedicated `packages/` folder if needed

Use short-kebab-case filenames (e.g., `state-management.md`).

## Required Metadata

Each page should include a metadata block near the top:

- Document name
- Category (architecture | feature | system | package | model)
- Area (e.g., cross-cutting, data, runtime, ux)
- Audience & Owners
- Last updated (YYYY-MM-DD)
- Status (draft | active | deprecated)
- Version (e.g., v0.3, v0.6, v1.0)

## Version Differences

Every template includes a dedicated section for differences across versions (v0.3, v0.6, v1.0, and beyond). Use both:

- A summary table showing what changed per version
- Per-version subsections with details, migration steps, and acceptance criteria

Keep version notes practical (what changed, why, migration guidance), not a changelog of commits.

## Acceptance Checklist (for PRs)

- Linked from the correct index page(s)
- Purpose, responsibilities, and boundaries are defined
- Version differences filled in (v0.3, v0.6, v1.0 at minimum)
- References link to relevant code (types/files) and related docs
- Validation checklist included and tailored to the topic
- Scope: documents what the code should be and how it is organized (not a step-by-step tutorial)

## Tips

- Prefer concise diagrams and tables over long prose
- Keep docs in sync with code; update this wiki as part of feature work
- If gaps exist, add TODOs in code and update the wiki in the same PR
