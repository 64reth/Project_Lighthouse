# Missing Figures Audit

Date: 2026-07-09

## Purpose

This audit lists figure assets that are referenced or implied by the current White Paper but are not yet present in `whitepaper/figures/`.

The audit exists to pause expansion and make the paper governable.

It distinguishes between:

- Existing figure assets
- Referenced figures that need production
- Proposed figures that are useful but not yet formally referenced
- Assets currently stored outside the White Paper figure directory

## Existing Figure Assets Found

| File | Possible Figure Use | Notes |
| --- | --- | --- |
| `whitepaper/figures/appendix_d_vid_reference_architecture.png` | Figure D.1 - VID Reference Architecture and Technological Convergence | Present in the correct White Paper figure directory. |
| `specification/vid_execution_pipeline-v0.1.svg` | Figure 1 - VID Execution Pipeline | Present outside `whitepaper/figures/`; should be copied or referenced consistently. |
| `specification/canon_imprint_fidelity_plane_v0.1.svg` | Figure 2 - Fidelity Convergence Model | Present outside `whitepaper/figures/`; should be copied or referenced consistently. |
| `specification/canon_constraint_model_v0.1.svg` | Figure 3 - Canon Constraint Model | Present outside `whitepaper/figures/`; should be copied or referenced consistently. |
| `specification/VID_ reference _architecture_and _technological_convergence.png` | Appendix D reference architecture variant | Present outside `whitepaper/figures/`; filename should be normalised if retained. |
| `specification/Motion Chapter_ bridging the page and production.png` | Motion Chapter overview / Appendix S proposed figure | Present outside `whitepaper/figures/`; filename should be normalised if retained. |

## Missing / Proposed Figures

| Figure ID | Proposed Title | Referenced In | Priority | Suggested Output File | Notes |
| --- | --- | --- | --- | --- | --- |
| Figure 1 | VID Execution Pipeline | Chapters 6 and 7 | High | `whitepaper/figures/vid_execution_pipeline_v0_1.svg` | Source SVG exists in `specification/`; copy or regenerate in figure directory. |
| Figure 2 | Fidelity Convergence Model | Chapter 6 | High | `whitepaper/figures/fidelity_convergence_model_v0_1.svg` | Source SVG exists in `specification/`; likely same as Canon/Imprint fidelity plane. |
| Figure 3 | Canon Constraint Model | Chapters 6 and 7 | High | `whitepaper/figures/canon_constraint_model_v0_1.svg` | Source SVG exists in `specification/`; copy or regenerate in figure directory. |
| Figure 4.1 | VID Layer Architecture | Chapter 4 | High | `whitepaper/figures/figure_4_1_vid_layer_architecture.svg` | Should match the Story to Experience layer model. |
| Figure 4.2 | Renderer Pipeline | Chapter 4 | High | `whitepaper/figures/figure_4_2_renderer_pipeline.svg` | Should show Narrative Engine, Scene Planner, Character Intelligence, Cinematic Director, Visual Renderer and Audio Renderer. |
| Figure 4.3 | Canon Validation Loop | Chapter 4 | High | `whitepaper/figures/figure_4_3_canon_validation_loop.svg` | Should show source-linked validation and rejection/regeneration. |
| Figure 4.4 | Story to Experience Data Flow | Chapter 4 | High | `whitepaper/figures/figure_4_4_story_to_experience_data_flow.svg` | Should show Story, Canon, World Model, Imprint, Renderer and Experience. |
| Figure 4.5 | Constrained Optimisation Model | Chapter 4 | Medium | `whitepaper/figures/figure_4_5_constrained_optimisation_model.svg` | Should show Canon as mandatory constraints and Imprint as weighted preferences. |
| Figure 4.6 | Interface Contracts Between VID Layers | Chapter 4 | Medium | `whitepaper/figures/figure_4_6_interface_contracts.svg` | Should align with Appendix C when created. |
| Figure 8.1 | Licensed VID Value Chain | Chapter 8 | Medium | `whitepaper/figures/figure_8_1_licensed_vid_value_chain.svg` | Business model figure. |
| Figure 8.2 | Rights Layers in a VID Ecosystem | Chapter 8 | Medium | `whitepaper/figures/figure_8_2_rights_layers.svg` | Should separate literary, adaptation, output, asset and community rights. |
| Figure 8.3 | Paid Tier and Revenue Flow Model | Chapter 8 | Medium | `whitepaper/figures/figure_8_3_paid_tier_revenue_flow.svg` | Should remain illustrative, not prescriptive. |
| Figure 8.4 | Private Imprint to Public Output | Chapter 8 | Medium | `whitepaper/figures/figure_8_4_private_imprint_public_output.svg` | May overlap with Figure 9.1; consolidate if possible. |
| Figure 8.5 | Canon Governance and Version Control | Chapter 8 | Medium | `whitepaper/figures/figure_8_5_canon_governance_version_control.svg` | Should connect Canon packages, licences and official status. |
| Figure 8.6 | Community Creation to Canon Adoption Pathway | Chapter 8 | Medium | `whitepaper/figures/figure_8_6_community_to_canon_pathway.svg` | May overlap with Figure 9.2; consolidate if possible. |
| Figure 8.7 | Persistent Licensed Universe Model | Chapter 8 | Low | `whitepaper/figures/figure_8_7_persistent_licensed_universe.svg` | Likely useful after rights appendices stabilise. |
| Figure 9.1 | Private Imprint to Public Output | Chapter 9 | Medium | `whitepaper/figures/figure_9_1_private_imprint_public_output.svg` | Potential duplicate of Figure 8.4. |
| Figure 9.2 | Fan Render to Canon Adoption Pathway | Chapter 9 | Medium | `whitepaper/figures/figure_9_2_fan_render_canon_adoption.svg` | Potential duplicate of Figure 8.6. |
| Figure 9.3 | Official, Sandbox, and Non-Canon Cultural Spaces | Chapter 9 | Medium | `whitepaper/figures/figure_9_3_official_sandbox_non_canon.svg` | Should support labelling and provenance claims. |
| Figure 9.4 | Rights Split Across Literary, Film, Game, and Community Representations | Chapter 9 | Low | `whitepaper/figures/figure_9_4_rights_split_representations.svg` | Should wait until rights appendix titles are consolidated. |
| Figure 9.5 | VID Cultural Stewardship Model | Chapter 9 | Low | `whitepaper/figures/figure_9_5_cultural_stewardship.svg` | Conceptual governance figure. |
| Figure 10.1 | Contract-First VID Engineering | Chapter 10 | High | `whitepaper/figures/figure_10_1_contract_first_engineering.svg` | Core engineering figure. |
| Figure 10.2 | Validation Before Rendering | Chapter 10 | High | `whitepaper/figures/figure_10_2_validation_before_rendering.svg` | Important for distinguishing VID from prompt generation. |
| Figure 10.3 | Canon Constraint Test Flow | Chapter 10 | High | `whitepaper/figures/figure_10_3_canon_constraint_test_flow.svg` | Should align with prototype validation code. |
| Figure 10.4 | Provenance Manifest Lifecycle | Chapter 10 | Medium | `whitepaper/figures/figure_10_4_provenance_manifest_lifecycle.svg` | Should align with `.vidmanifest` and Appendix S. |
| Figure 11.1 | The Two Rails of Continuity | Chapter 11 | High | `whitepaper/figures/figure_11_1_two_rails_of_continuity.svg` | Story continuity and rendered continuity. |
| Figure 11.2 | Orchestration Stack | Chapter 11 | High | `whitepaper/figures/figure_11_2_orchestration_stack.svg` | Should show orchestration over generation. |
| Figure 11.3 | Fragment Generation to Coherent Experience | Chapter 11 | Medium | `whitepaper/figures/figure_11_3_fragments_to_experience.svg` | Useful for explaining why short clips are insufficient. |
| Figure 12.1 | Accessibility Imprint Model | Chapter 12 | Medium | `whitepaper/figures/figure_12_1_accessibility_imprint_model.svg` | Should separate support settings from Canon changes. |
| Figure 12.2 | Canon-Faithful Educational Scaffolding | Chapter 12 | Medium | `whitepaper/figures/figure_12_2_educational_scaffolding.svg` | Should show scaffold around, not replacement of, Story. |
| Figure 12.3 | Reader Access Layers Around the Story | Chapter 12 | Medium | `whitepaper/figures/figure_12_3_reader_access_layers.svg` | Accessibility architecture figure. |
| Figure 12.4 | VID Accessibility Research Pathway | Chapter 12 | Low | `whitepaper/figures/figure_12_4_accessibility_research_pathway.svg` | Can wait until pilot methodology stabilises. |
| Figure 12.5 | Story-Preserving Support vs Story-Replacing Substitution | Chapter 12 | High | `whitepaper/figures/figure_12_5_support_vs_substitution.svg` | Important guardrail figure. |
| Figure 13.1 | The VID Learning Ladder | Chapter 13 | High | `whitepaper/figures/figure_13_1_vid_learning_ladder.svg` | Should align with test levels and prototype maturity. |
| Figure 13.2 | From Motion Chapter to Full VID | Chapter 13 | High | `whitepaper/figures/figure_13_2_motion_chapter_to_full_vid.svg` | Central bridge from bounded product to mature VID. |
| Figure 13.3 | Prototype Questions and Failure Boundaries | Chapter 13 | Medium | `whitepaper/figures/figure_13_3_prototype_questions_failure_boundaries.svg` | Should support testing doctrine. |
| Figure 13.4 | SCWIRE-Lite to SCWIRE Certification Path | Chapter 13 | High | `whitepaper/figures/figure_13_4_scwire_lite_to_scwire.svg` | Should connect Motion Chapter to SCWIRE certification. |
| Figure 13.5 | Testing Loops Across Story, Canon, Imprint and Renderer | Chapter 13 | High | `whitepaper/figures/figure_13_5_testing_loops.svg` | Should show validation and learning loop. |
| Figure S.1 | VID Scanner as Role, Not Device | Appendix S | Medium | `whitepaper/figures/figure_s_1_vid_scanner_role_not_device.svg` | Proposed; not yet listed as a formal figure in Appendix S. |
| Figure S.2 | Story Ingestion Layer | Appendix S | Medium | `whitepaper/figures/figure_s_2_story_ingestion_layer.svg` | Proposed; should show hardware, software and service variants. |
| Figure S.3 | Physical Book to VID-Compatible Package | Appendix S | High | `whitepaper/figures/figure_s_3_physical_book_to_vid_package.svg` | Proposed; strong candidate for Appendix S. |
| Figure S.4 | VID Scanner / Ingestor / Canon Workstation Product Family | Appendix S | Medium | `whitepaper/figures/figure_s_4_ingestor_product_family.svg` | Proposed; useful product-family figure. |
| Figure S.5 | Rights-Aware Ingestion Flow | Appendix S | High | `whitepaper/figures/figure_s_5_rights_aware_ingestion_flow.svg` | Proposed; should show provenance, licence and review gates. |
| Figure S.6 | Motion Chapter as First Product Bridge | Appendix S / Chapter 13 | High | `whitepaper/figures/figure_s_6_motion_chapter_product_bridge.svg` | Proposed; source PNG exists in `specification/` under a non-normalised filename. |
| Figure S.7 | Manga / Manhwa / Webtoon Ingestion Pipeline | Appendix S | Medium | `whitepaper/figures/figure_s_7_visual_sequential_ingestion_pipeline.svg` | Proposed; useful if visual sequential-art section remains. |
| Figure S.8 | Motion Chapter Lab Loop for SCWIRE-Lite | Appendix S / Chapter 13 | High | `whitepaper/figures/figure_s_8_motion_chapter_lab_loop.svg` | Proposed; supports latest SCWIRE-Lite testing-ground material. |
| Figure S.9 | Canon Workstation Human Review Loop | Appendix S | Medium | `whitepaper/figures/figure_s_9_canon_workstation_review_loop.svg` | Proposed; should show human correction before rendering. |

## High Priority Figures

The following should be treated as the v0.1 figure set because they support the core argument of the White Paper:

- Figure 1 - VID Execution Pipeline
- Figure 3 - Canon Constraint Model
- Figure 4.1 - VID Layer Architecture
- Figure 4.2 - Renderer Pipeline
- Figure 4.3 - Canon Validation Loop
- Figure 4.4 - Story to Experience Data Flow
- Figure 10.1 - Contract-First VID Engineering
- Figure 10.2 - Validation Before Rendering
- Figure 10.3 - Canon Constraint Test Flow
- Figure 11.1 - The Two Rails of Continuity
- Figure 11.2 - Orchestration Stack
- Figure 12.5 - Story-Preserving Support vs Story-Replacing Substitution
- Figure 13.1 - The VID Learning Ladder
- Figure 13.2 - From Motion Chapter to Full VID
- Figure 13.4 - SCWIRE-Lite to SCWIRE Certification Path
- Figure 13.5 - Testing Loops Across Story, Canon, Imprint and Renderer
- Figure S.3 - Physical Book to VID-Compatible Package
- Figure S.5 - Rights-Aware Ingestion Flow
- Figure S.6 - Motion Chapter as First Product Bridge
- Figure S.8 - Motion Chapter Lab Loop for SCWIRE-Lite

## Medium Priority Figures

The following are useful, but should follow once the high-priority architecture figures are stable:

- Figure 2 - Fidelity Convergence Model
- Figure 4.5 - Constrained Optimisation Model
- Figure 4.6 - Interface Contracts Between VID Layers
- Figures 8.1 to 8.6
- Figures 9.1 to 9.3
- Figure 10.4 - Provenance Manifest Lifecycle
- Figure 11.3 - Fragment Generation to Coherent Experience
- Figures 12.1 to 12.3
- Figures 13.3
- Figures S.1, S.2, S.4, S.7 and S.9

## Low Priority Figures

The following should wait until the appendix and governance structure is consolidated:

- Figure 8.7 - Persistent Licensed Universe Model
- Figure 9.4 - Rights Split Across Literary, Film, Game, and Community Representations
- Figure 9.5 - VID Cultural Stewardship Model
- Figure 12.4 - VID Accessibility Research Pathway

## Motion Chapter Generated Graphics Check

The repository currently contains one Motion Chapter-related PNG:

- `specification/Motion Chapter_ bridging the page and production.png`

The two expected generated Motion Chapter infographic targets are not present in `whitepaper/figures/`:

- `whitepaper/figures/motion_chapter_infographic_poster_v01.png`
- `whitepaper/figures/motion_chapter_infographic_pitch_v01.png`

Gareth needs to manually copy the generated Motion Chapter graphics into those target filenames before they can be referenced from the White Paper.

## Counts

- Existing figure assets found: 6
- Existing figure assets already in `whitepaper/figures/`: 1
- Directly referenced missing figures: 38
- Proposed Appendix S / Motion Chapter figures: 9
- Total missing or proposed figure rows in this audit: 47

## Notes

The current figure system needs consolidation before new conceptual expansion.

Recommended next action:

1. Copy or regenerate the three existing specification SVGs into `whitepaper/figures/`.
2. Normalise filenames for the two existing PNGs currently stored in `specification/`.
3. Produce the high-priority architecture figures first.
4. Consolidate duplicate figure concepts before drawing business-model and governance figures.
5. Add explicit figure links in each chapter only after the assets exist.
