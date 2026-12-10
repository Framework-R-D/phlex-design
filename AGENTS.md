# Phlex Design

This repository holds shared design documentation and planning artifacts for Phlex.
Framework implementation and user examples belong in their respective code
repositories.

## Read By Task

- **Policy**: follow the
  [documentation policy](README.md#documentation-policy) in `README.md`.
- **Terminology**: read [GLOSSARY.md](GLOSSARY.md) for shared domain language,
  keeping it aligned with [doc/appendices/glossary.rst](doc/appendices/glossary.rst).
- **Design**: start at [doc/index.rst](doc/index.rst) and follow its conceptual
  or technical design chapter to the relevant section before changing a design
  claim.
- **Decisions**: use [design_agreements.md](design_agreements.md) to locate
  decision-bearing issues and discussions. Check the linked primary source and
  retain its agreement strength and caveats; the ledger is a dated snapshot.
- **ADRs**: read and write all Phlex architectural decision records in
  [adr/](adr/), relative to this repository. Create the directory as needed.
  Use sequential `NNNN-slug.md` filenames; scan `adr/` for the highest existing
  number and increment it for each new ADR. These storage, discovery, creation,
  and numbering rules override generic skill defaults, including those in
  `domain-modeling` and its `ADR-FORMAT.md`; do not recreate `docs/adr/`.
- **Wiki**: before adding or promoting design notes, read
  [design_wiki/design-ideas-wiki.md](design_wiki/design-ideas-wiki.md) for the
  seeds-to-saplings-to-design lifecycle.
- **Persistence**: for persistent references, associations, or IDL/DDL choices,
  read [persistent-references-and-associations.md](persistent-references-and-associations.md)
  as design research, with proposals and recommendations distinguished from
  agreements.
- **Cross-repository work**: identify every affected repository and follow each
  target's local instructions, build, formatting, and test requirements.
- **Sphinx**: before editing or building the design document, read
  [doc/AGENTS.md](doc/AGENTS.md) for local guidance and
  [README.md](README.md) for build setup. Use the build configuration for
  current commands and dependencies.

## Evidence

Follow the [documentation policy](README.md#documentation-policy) when deciding
whether content belongs in `doc/` or `adr/`.
When recording implementation context or evidence in ADRs or other planning
notes, verify current implementation claims against the target repository's
code and tests rather than treating plans or task checkboxes as proof.
When sources conflict, report the conflicting paths and scopes before
presenting either claim as settled.
