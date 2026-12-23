# Forgotten Future: The Story

**Start with the [chapter index](chapters/INDEX.md).** The current story lives in each chapter’s synopsis and beats, with Current Plan Summaries for Chapters 61–62.

A Clevertree Production.

This repository contains the narrative foundation and manuscript for **Forgotten Future**, an AI-driven science fiction epic.

## Vision: AI-Driven & Open Source

This is an **AI-Driven Story**. This means the bar for narrative depth, consistency, and descriptive fidelity is set extremely high. We leverage AI to maintain complex world-building "facts," simulate character motivations, and ensure causality is never sacrificed for convenience. All AI involvement follows the AI Ethics Guidelines (not published through MCP).

**Current Stage: Manuscript Drafting & Refinement (Phase VI/VII)**
The manuscript has been consolidated and refined for pacing. Two older drafts remain in the chapter files, and neither is the current writing track:
- **Young Adult (YA) Version:** Archived. The clinical draft stays in the chapter files (edition plan not published through MCP). No further work is planned on it at this time.
- **13+ Version:** A frozen archive of the earlier heroic draft (edition plan not published through MCP).
- **Primary book:** Limited third person, one named viewpoint per chapter. This is the planned prose track. Published chapter plans and archived editions are available now.

**Workflow:**
1. **Phase V (Complete):** Create comprehensive chapter planning documents.
2. **Lore Hardening (Complete):** Resolved plot holes and ambiguities through iterative AI dialogue.
3. **Phase VI (In-Progress):** Generate and refine full prose narrative. Chapters and plans have been consolidated into single files.
4. **Phase VII (In-Progress):** QA/refinement, final polish, and editorial review.
5. **Release:** First edition hardcopy publication and digital site launch.

## Project Roadmap (Waterfall Phases)

1.  **Phase I: Foundation (The Lore):** ✅ Define the universe "Facts", history, and the state of physics/technology.
2.  **Phase II: Dramatis Personae (The Cast):** ✅ Define characters, motivations, and arcs.
3.  **Phase III: Cartography & Chronology (The Stage):** ✅ Map out settings and the timeline.
4.  **Phase IV: Structural Outline (The Skeleton):** ✅ Divide the story into major Acts/Arcs.
5.  **Phase V: Detail Refinement (The Pulse):** ✅ Complete chapter-by-chapter planning documents.
6.  **Phase VI: Narrative Composition (The Meat):** 🚧 **IN PROGRESS** — Consolidated plans and archived drafts.
7.  **Phase VII: Polish & Review (The Skin):** 🚧 **IN PROGRESS** — Editorial refinement.

## Manuscript Progress

**Current Stage:** Phase VII — Editorial Review (62 Chapters)
**Completed:** Consolidation and pacing optimization.

The manuscript has been restructured to **62 chapters** to ensure narrative depth and align with the expanded series finale.

## Story Connections

This story is directly linked to the teaser found in ff-teaser (separate project). The events of the destruction of the moon and the arrival of the Tripods are the catalyst for our narrative.

## Repository Structure

- `chapters/`: Consolidated files containing both planning outlines and archived prose or status logs across 62 chapter files.
- `manuscript/`: The aggregate synopsis and the archived [YA](manuscript/MANUSCRIPT_YOUNG_ADULT.md) and [13+](manuscript/MANUSCRIPT_13_PLUS.md) editions.
- `world-building/`: Dossiers on characters, locations, and technology.
- `scripts/`: Utility scripts for managing the narrative.
  - `generate_manuscripts.py`: Aggregates individual chapters into full `manuscript/*.md` files.
  - `watch_chapters.py`: Background watcher that automatically regenerates manuscripts on any chapter change.
  - `pre_commit.py`: Updates history and metadata.
  - `update_meta.py`: Aggregates commit history and chapter data for the site.
