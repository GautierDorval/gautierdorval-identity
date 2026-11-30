# Changelog

## 2026-11-30

Added bilingual authorship references and edition-specific BibTeX for the Governed Context Runtime software, Dual Web report and Dual Web Reference dataset. The corpus supplements the report. Identity version v5.1, `CITATION.cff` and `sameas.jsonld` are unchanged.

## 2026-11-20

Provenance and attribution addition. The identity and role statements are unchanged; the canonical identity version (v5.1) and `CITATION.cff` are unchanged.

- Added a bounded public provenance record for the interpretive fidelity definition and the French expression "fidélité de reconstruction", in English (`provenance/interpretive-fidelity-provenance.md`) and French (`provenance/provenance-fidelite-interpretative.md`). It cites revisions of the private site source repository as identifiers, keeps editorial dates, Git dates and the hosting provider's deployment check distinct, states that a deployment check does not attest served bytes, and does not backdate the terminological declaration of 2026-11-20.
- Added to `author.md` an attribution of the interpretive fidelity definition, with links to the definition and to the provenance record. The attribution identifies the author; it is not an independent validation and makes no claim that the expressions were invented by Gautier Dorval.
- Linked the provenance record (English and French) to the reconstruction fidelity entry pages on gautierdorval.com, without recording their publication date, and to the terminology note of the Interpretive Governance manifest repository.

## 2026-11-09

Revision prepared as canonical identity v5.1.

- Removed, at Gautier Dorval's request, the statements on his origin and residence and the statement that he does not reside in France from `identity-canonical.md` and `author.md`. The location of Pagup in Drummondville is unchanged.

## 2026-11-08

Revision prepared as canonical identity v5.0. Earlier entries remain as written; they describe the identity posture at their own dates.

- Revised the role statements in `identity-canonical.md` and `author.md`. Gautier Dorval is described as an on-page SEO consultant, a semantic architect, and a designer and developer of software tools and digital environments, and as the founder and operator of Pagup. His fields of work include interpretive governance and its inferential focus, and qualitative audits of AI-generated representations and conclusions.
- Described InferensLab.org as a distinct public doctrinal-research laboratory, with Gautier Dorval as its initiator. The founder attribution declared by the laboratory stays on its own surfaces. The InferensLab-first structure recorded on 2026-02-25 no longer applies.
- Declared the founder relation from the Pagup node and removed the `member` relation that had been its only representation.
- Added attributions for current work (Governed Context Runtime, PAGUP Agent Control) without deployment, availability or evidence claims.
- Adopted `https://gautierdorval.com/en/entity/#person` as the canonical person identifier in `sameas.jsonld`. `https://gautierdorval.com/#person` and the historical `https://gautierdorval.com/#gautier-dorval` remain as linked aliases. Organization nodes now use the identifiers emitted by pagup.com and inferenslab.org; the identifiers previously used here remain as linked aliases.
- Limited `sameAs` to pages that identify the same entity: replaced the shortened Google link with the Google Maps URL published by pagup.com, removed the portfolio page from the Pagup node, and moved the WordPress.org publisher profile from the person's references to Pagup's.
- Revised `jobTitle` and `knowsAbout`. Removed `LLM interpretability`, which no published source establishes as a field of expertise, and the French duplicate of `Interpretive SEO`.
- Replaced the portfolio link `https://pagup.com/properties/`, which returns 404, with `https://pagup.com/en/properties/` (French: `https://pagup.com/proprietes/`).
- Revised the conflict-resolution rule so that documented divergences between legitimate sources or versions are recorded and resolved by claim type and scope.
- `CITATION.cff` now records v5.0 with `date-released` 2026-11-08, the planned publication date of this revision on `main`.

## 2026-03-29

- Removed the claim that `inferenslab.com` is the active main public surface and aligned public identity references to `inferenslab.org`.
- Added explicit multisite boundary language so this repository remains identity-level only.
- Added references to `distributed-authority-map.json` for cross-surface authority allocation.
- Extended `sameas.jsonld` to reflect the current public identity posture and multisite context.

## 2026-02-25

- Introduced InferensLab as the primary professional entity for interpretive governance execution.
- Added InferensLab + Mélanie Maquet to the `sameas.jsonld` graph and set InferensLab as the primary affiliation.
- Updated `identity-canonical.md` and `author.md` to reflect the InferensLab-first delivery structure while keeping Pagup as a distinct coexisting entity.

## 2026-02-17

- Fixed canonical URL for `/.well-known/ai-governance.json` in `identity-canonical.md`.
- Corrected Schema.org linking semantics in `sameas.jsonld` (authorship is expressed via `CreativeWork.author`).
- Added `CITATION.cff` for citable identity provenance.
- Reduced duplication by turning `README.md` into an index of canonical artifacts.
- Replaced `LICENSE` content with the full CC BY-NC-SA 4.0 legal code text.

# 2026-01-03
Extended the SSA-E + A2 + Dual Web doctrine with a formal structured data grounding layer.

# Added:
- Structured data grounding as an explicit precondition layer.
- Canonical schema templates (JSON-LD) for entities, pages, content, and navigation.
- Normative schema rules defining omission, refusal, and non-invention constraints.
- Schema mapping guidelines linking schema types to page roles.
- Machine-readable doctrine definition (JSON-LD) establishing authorship and conceptual identity.

# Clarified:
- The relationship between disambiguation, semantic grounding, and semantic SEO.
- The non-prescriptive, non-performative nature of schema usage within the doctrine.

# 2025-12-26
Canonized SSA-E + A2 + Dual Web as the reference doctrinal framework.
Added initial doctrinal document: ssa-e-dual-web-doctrine.md
