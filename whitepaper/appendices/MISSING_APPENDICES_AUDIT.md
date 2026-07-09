# Missing Appendices Audit

Date: 2026-07-09

## Purpose

This audit lists appendices that are referenced, implied or proposed by the current White Paper but are not yet present in `whitepaper/appendices/`.

The audit exists to pause expansion and make the paper governable.

It distinguishes between:

- Existing appendices
- Referenced appendices that need creation
- Appendix letter conflicts that need consolidation
- Proposed appendices that should be deferred until the core paper stabilises

## Existing Appendices Found

| Appendix | Title | File | Status |
| --- | --- | --- | --- |
| Appendix A | Proof of Computational Feasibility | `whitepaper/appendices/Appendix_A_Proof_of_Computational_Feasibility.md` | Present |
| Appendix D | VID Reference Architecture and Technological Convergence | `whitepaper/appendices/Appendix_D_VID_Reference_Architecture_and_Technological_Convergence.md` | Present |
| Appendix S | The VID Scanner and Story Ingestion Layer | `whitepaper/appendices/Appendix_S_The_VID_Scanner_and_Story_Ingestion_Layer.md` | Present |

## Missing / Proposed Appendices

| Appendix | Title | Referenced / Proposed In | Status | Notes |
| --- | --- | --- | --- | --- |
| Appendix B | Canon Compiler Data Model | Chapter 4 | Missing | Conflicts with Chapter 8 use of Appendix B for revenue models. |
| Appendix B | Illustrative VID Revenue Models | Chapter 8 | Letter conflict | Should be renumbered or folded into a business appendix. |
| Appendix C | VID Interface Contracts | Chapter 4 | Missing | Conflicts with Chapter 8 use of Appendix C for rights metadata. |
| Appendix C | Rights Metadata Schema | Chapter 8 | Letter conflict | Should be renumbered or merged with provenance / rights appendix. |
| Appendix D | Community Marketplace Governance | Chapter 8 | Letter conflict | Appendix D already exists as reference architecture. |
| Appendix E | SCWIRE Evaluation Matrix | Chapter 4 | Missing | Conflicts with Chapter 8 use of Appendix E for persistent universe governance. |
| Appendix E | Persistent Universe Governance | Chapter 8 | Letter conflict | Should be renumbered or merged with canon governance material. |
| Appendix F | Canon Versioning and Rights-Control Model | Chapter 8 | Missing | Could merge with Canon governance and rights metadata. |
| Appendix G | Institutional and Accessibility Use Cases | Chapter 8 | Missing | May overlap with Chapter 12 appendices. |
| Appendix H | Private Imprint and Public Output Taxonomy | Chapter 9 | Missing | Useful for distinguishing private imagination from shareable output. |
| Appendix I | Community Participation and Fan Licence Models | Chapter 9 | Missing | Should align with rights, provenance and official/non-canon labelling. |
| Appendix J | Canon Adoption Governance | Chapter 9 | Missing | Should align with Canon versioning and community governance. |
| Appendix K | Legacy IP Stewardship | Chapter 9 | Missing | Could remain a later governance appendix. |
| Appendix L | Non-Canon Labelling and Provenance Standards | Chapter 9 | Missing | Important for public-output trust. |
| Appendix M | Accessibility Imprint Schema | Chapter 12 | Missing | Should align with `.vidimprint` and accessibility settings. |
| Appendix N | Evidence Notes on Visual Supports and Neurodiversity | Chapter 12 | Missing | Should remain evidence-notes, not overclaiming. |
| Appendix O | Educational VID Pilot Design | Chapter 12 | Missing | Should use testing doctrine from Chapter 13. |
| Appendix P | Therapeutic-Support Safeguarding Model | Chapter 12 | Missing | Must be cautious and bounded. |
| Appendix Q | SEND / SEN Access Use Cases | Chapter 12 | Missing | UK-oriented access use cases; may be folded into Appendix G or M. |
| Appendix R | VID Compatibility Labels and Certification Model | Chapter 8 | Missing | Should align with SCWIRE and SCWIRE-Lite. |
| Appendix T | Motion Chapter Technical Prototype | Chapter 13 | Proposed / Missing | Natural home for Motion Chapter lab pipeline and prototype notes. |
| Appendix U | SCWIRE-Lite Certification Profile | Chapter 13 | Proposed / Missing | Should define the limited certification profile before full SCWIRE certification. |
| Appendix V | VID Testing and Evaluation Methodology | Chapter 13 | Proposed / Missing | Should formalise hypotheses, test levels and research logs. |
| Appendix W | Imprint Privacy and Reader Protection | Proposed | Deferred | Important, but should follow core Appendix C / R / U decisions. |
| Appendix X | Security, Abuse and Trust Boundaries | Proposed | Deferred | Should be created once public-output and service models are clearer. |
| Appendix Y | Canon Uncertainty and Ambiguity Register | Proposed | Deferred | Could become part of Appendix B or Appendix V. |
| Appendix Z | Emotional Continuity and Narrative Cadence | Proposed | Deferred | Valuable later; not needed before structural consolidation. |

## Consolidation Notes

Several appendix letters are currently overloaded:

- Appendix B is used for both Canon Compiler data model and revenue models.
- Appendix C is used for both interface contracts and rights metadata.
- Appendix D already exists as the reference architecture appendix, but Chapter 8 also uses Appendix D for community marketplace governance.
- Appendix E is used for both SCWIRE Evaluation Matrix and persistent universe governance.

These conflicts should be resolved before more appendix files are created.

## Proposed Clean Appendix Scheme

Do not rename existing files until the scheme is accepted.

The cleanest v0.1 scheme is to reserve early appendix letters for core architecture and move business, governance and accessibility material into later thematic groups:

| Appendix | Proposed v0.1 Title | Action |
| --- | --- | --- |
| Appendix A | Proof of Computational Feasibility | Keep existing file. |
| Appendix B | Canon Compiler Data Model | Create as core technical appendix. |
| Appendix C | VID Interface Contracts | Create as core technical appendix. |
| Appendix D | VID Reference Architecture and Technological Convergence | Keep existing file. |
| Appendix E | SCWIRE Evaluation Matrix | Create as core evaluation appendix. |
| Appendix F | Rights Metadata Schema | Move from conflicting Appendix C reference. |
| Appendix G | VID Revenue and Licensing Models | Consolidate illustrative revenue models and rights-control material. |
| Appendix H | Private Imprint and Public Output Taxonomy | Keep for public/private output distinctions. |
| Appendix I | Community Participation and Fan Licence Models | Keep as community governance appendix. |
| Appendix J | Canon Adoption Governance | Keep as Canon governance appendix. |
| Appendix K | Legacy IP Stewardship | Keep as later governance appendix. |
| Appendix L | Non-Canon Labelling and Provenance Standards | Keep as trust and labelling appendix. |
| Appendix M | Accessibility Imprint Schema | Keep as accessibility technical appendix. |
| Appendix N | Accessibility Evidence Notes and Use Cases | Consolidate neurodiversity, SEND / SEN and institutional use cases. |
| Appendix O | Educational VID Pilot Design | Keep as education pilot appendix. |
| Appendix P | Therapeutic-Support Safeguarding Model | Keep as cautious safeguarding appendix. |
| Appendix Q | Reserved | Leave unused until accessibility consolidation is complete. |
| Appendix R | VID Compatibility Labels and Certification Model | Keep as certification appendix. |
| Appendix S | The VID Scanner and Story Ingestion Layer | Keep existing file. |
| Appendix T | Motion Chapter Technical Prototype | Create when prototype text is ready. |
| Appendix U | SCWIRE-Lite Certification Profile | Create when SCWIRE-Lite profile stabilises. |
| Appendix V | VID Testing and Evaluation Methodology | Create if Chapter 13 testing framework needs extraction. |
| Appendix W-Z | Deferred governance, privacy, security and ambiguity appendices | Defer until v0.1 core is stable. |

This scheme resolves the four current letter conflicts without renaming the three existing appendix files.

## Recommended Core Appendix Set

The following order would stabilise the White Paper without creating unnecessary sprawl:

| Priority | Appendix | Recommended Title | Reason |
| --- | --- | --- | --- |
| 1 | Appendix B | Canon Compiler Data Model | Needed for the Story-to-Canon bridge. |
| 2 | Appendix C | VID Interface Contracts | Needed to make the architecture implementable. |
| 3 | Appendix E | SCWIRE Evaluation Matrix | Needed because SCWIRE is repeatedly cited as the evaluation layer. |
| 4 | Appendix R | VID Compatibility Labels and Certification Model | Needed to support public labelling and product claims. |
| 5 | Appendix T | Motion Chapter Technical Prototype | Needed to anchor the first bounded product family. |
| 6 | Appendix U | SCWIRE-Lite Certification Profile | Needed to connect Motion Chapter testing to SCWIRE. |
| 7 | Appendix V | VID Testing and Evaluation Methodology | Needed to formalise experiments, hypotheses and negative results. |

## Business / Governance Appendix Set

The following should be grouped after the core technical appendices:

- Illustrative VID Revenue Models
- Rights Metadata Schema
- Community Participation and Fan Licence Models
- Canon Adoption Governance
- Non-Canon Labelling and Provenance Standards
- Persistent Universe Governance
- Legacy IP Stewardship

These may not need one appendix each. A smaller number of consolidated governance appendices may be clearer.

## Accessibility Appendix Set

The following should be consolidated after Chapter 12 stabilises:

- Accessibility Imprint Schema
- Evidence Notes on Visual Supports and Neurodiversity
- Educational VID Pilot Design
- Therapeutic-Support Safeguarding Model
- SEND / SEN Access Use Cases
- Institutional and Accessibility Use Cases

At least some of these can probably be merged into one accessibility evidence and pilot-design appendix.

## Counts

- Existing appendices found: 3
- Missing or proposed appendix rows in this audit: 27
- Appendix letter conflicts identified: 4
- Deferred proposed appendices: 4

## Recommended Next Action

Pause expansion and consolidate.

Before adding more chapters, the project should:

1. Resolve appendix letter conflicts.
2. Confirm the core appendix set.
3. Decide which business, governance and accessibility appendices should be merged.
4. Add missing appendix files only after the numbering scheme is stable.
5. Cross-check chapter references once appendix titles are final.
