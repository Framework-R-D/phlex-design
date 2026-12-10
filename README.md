# Phlex design

Design ideas for Phlex, which is intended to satisfy DUNE's data-processing framework requirements.

## Documentation policy

- **Design document (`doc/`)**:
  The design document under `doc/` records only the agreed design of Phlex.
  It does not track current implementation status, experimental flags, open pull requests, or differences between the design and the current codebase.
- **Architectural decision records (`adr/`)**:
  Design proposals that are not yet agreed upon belong exclusively in `adr/` with `Status: Proposed` until accepted.
  Once a proposal is accepted, its agreed design is incorporated into `doc/` as appropriate, and the ADR is marked as `Accepted`.
  An ADR that is made obsolete is not removed, but is marked with status `Obsolete`.
- **Terminology**:
  Keep [doc/appendices/glossary.rst](doc/appendices/glossary.rst) and [GLOSSARY.md](GLOSSARY.md) aligned.

## Architectural decision records

Phlex architectural decision records (ADRs) are stored in [adr/](adr/).
For new records, follow the storage and numbering rules in
[AGENTS.md](AGENTS.md#read-by-task).

- [ADR 0001: Naming and Product Specification Invariants](adr/0001-naming-and-product-specification-invariants.md)
- [ADR 0002: Concept Translation Registration and Product Identity](adr/0002-concept-translation-registration-and-identity.md)
  (Proposed)
- [ADR 0003: Borrowed Translation Lifetimes](adr/0003-borrowed-translation-lifetimes.md)
  (Proposed)
- [ADR 0004: Creator Matching and Independent Product Resolution](adr/0004-creator-matching-and-independent-product-resolution.md)
  (Proposed)
- [ADR 0005: Exact Concrete Product Type Identity](adr/0005-exact-concrete-product-type-identity.md)
  (Proposed)

## Building the design document

The design document is assembled using [Sphinx](https://www.sphinx-doc.org/en/master/index.html).
To build the document:

1. Clone this repository.

1. Make sure you have installations of the following:

    - [Sphinx](https://www.sphinx-doc.org/en/master/usage/installation.html)
    - `pdflatex` along with the required LaTeX packages
      - Most TeX installations will include the required packages.
      If additional packages are required, a LaTeX error will be generated when typing `make latexpdf`, and the required packages can be installed using `tlmgr`.
    - [Graphviz](https://graphviz.org/download/)
    - If you do not already have all the necessary software installed, you might install [Conda](https://conda-forge.org/download/), and use Conda to install the required products. Full documentation for Conda is available at <https://docs.conda.io/en/latest/>.  Assuming you already have a LaTeX installation, the following Conda command will install everything else you need into an environment named `for-dune-framework-docs`.

      ```console
      conda env create --name for-dune-framework-docs --file environment.yml
      ```

1. Navigate to the `doc` subdirectory and type `make latexpdf`, or run `make -C doc latexpdf` from the root directory of this repository.

## Developing the design document in VSCode

If you wish to develop documentation in VSCode, we make the following suggestions:

1. Add the **reStructuredText** extension to your VSCode installation.

1. Ensure the availability of the following Python packages (e.g. via conda):

   ```console
   conda install --name for-dune-framework-docs doc8 esbonio rstcheck
   ```

1. Make the following additions to `.vscode/settings.json`, adjusting paths as necessary:

   ```json
   {
     // ...existing settings...
     "restructuredtext.linter.doc8.extraArgs": ["--ignore", "D001"],
     "restructuredtext.sphinxBuild.pythonPath": "~/miniforge3/envs/for-dune-framework-docs/bin/python",
     "restructuredtext.languageServer.enabled": true
   }
   ```

1. Make the following additions to `.vscode/tasks.json`, adjusting paths as necessary:

   ```json
   {
     "version": "2.0.0",
     "tasks": [
       {
         "type": "shell",
         "label": "Build Sphinx PDF (latexpdf)",
         "command": "~/miniforge3/bin/conda run -n for-dune-framework-docs make latexpdf",
         "args": [],
         "group": "build",
         "problemMatcher": [],
         "isBackground": false
       }
    ]
   }
   ```
