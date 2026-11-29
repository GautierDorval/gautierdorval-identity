# Gautier Dorval — canonical identity & authorship

This repository is the canonical identity and authorship anchor for **Gautier Dorval**.

It is designed for:
- entity resolution and disambiguation for human and machine consumers,
- stable authorship attribution across related standards, sites, and repositories,
- machine-first identity statements through `sameas.jsonld`,
- identity-level conflict reduction inside a distributed multisite ecosystem.

This repository **does not** define, extend, or govern the standards, products, or sites referenced here. It provides **identity, provenance, authorship, and attribution statements only**.

## Related research publication / Publication de recherche associée

**Book DOI / DOI du livre** [![Book DOI: 10.5281/zenodo.24422492](https://zenodo.org/badge/DOI/10.5281/zenodo.24422492.svg)](https://doi.org/10.5281/zenodo.24422492)

Gautier Dorval (2026). [*Interpretive governance of AI systems: Reconstruction fidelity, control architectures and preliminary empirical studies*](https://doi.org/10.5281/zenodo.24422492). Version 1.0.0. Zenodo.

**EN.** This publication is an authored work of Gautier Dorval. Its DOI identifies the bilingual monograph and evidence package; the ORCID identifies the author. This identity repository retains its own version and citation metadata.

**FR.** Cette publication est un ouvrage de Gautier Dorval. Son DOI identifie la monographie bilingue et son dossier de preuves ; l’ORCID identifie l’auteur. Ce dépôt d’identité conserve sa version et ses métadonnées de citation propres.

Complete English and French monographs, evidence dossiers and reproduction archive. [Book citation / Citation du livre (BibTeX)](docs/publications/zenodo-24422492.bib) · [Author ORCID / ORCID de l’auteur](https://orcid.org/0009-0000-2056-3271).

## Canonical artifacts

- **`identity-canonical.md`**  
  Canonical identity and role statements, identifiers, and conflict-resolution rule.

- **`sameas.jsonld`**  
  Schema.org / JSON-LD graph for Gautier Dorval, related entities, and authored surfaces.

- **`author.md`**  
  Author identity, current roles, attributions of work, and scope boundaries.

- **`ssa-e-dual-web-doctrine.md`**  
  Identity-level pointer to the SSA-E + A2 + Dual Web doctrine repository.

- **`CHANGELOG.md`**  
  Traceability of changes to this identity anchor.

- **`CITATION.cff`**  
  Citation metadata for academic and professional referencing.

## Role in the multisite ecosystem

This repository is an **identity anchor**, not a routing layer.

It may point to canonical public surfaces and authored repositories, but it does **not**:
- allocate authority across the full ecosystem,
- act as a portfolio hub,
- replace public governance files,
- redefine the role of any site or product.

For multisite authority allocation, role arbitration, and cross-surface precedence, prefer:
- **`https://gautierdorval.com/distributed-authority-map.json`**
- **`https://gautierdorval.com/.well-known/ai-governance.json`**

For public portfolio discovery, prefer:
- **`https://pagup.com/en/properties/`** (French: `https://pagup.com/proprietes/`)

## Conflict resolution rule

The rule is defined in `identity-canonical.md`. A difference between sources is examined by claim type, scope and date. Unsupported roles, organizations, residence or works are treated as **inference errors**; a documented divergence between legitimate sources or versions is recorded and resolved by revising the relevant statement.

## Versions and publication

Versions are declared in `identity-canonical.md` and traced in `CHANGELOG.md`. `CITATION.cff` describes the last published version. The published state of this repository is the content of its `main` branch; a revision prepared on another branch is not published until it is merged.

## License

This repository is licensed under **CC BY-NC-SA 4.0**. See `LICENSE`.
