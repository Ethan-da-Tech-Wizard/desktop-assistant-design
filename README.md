# EA — Assistant Architecture

[![CI](https://github.com/Ethan-da-Tech-Wizard/desktop-assistant-design/actions/workflows/ci.yml/badge.svg)](https://github.com/Ethan-da-Tech-Wizard/desktop-assistant-design/actions/workflows/ci.yml)

A design workspace for a local desktop assistant, covering scope, workflows, diagrams, pseudocode, and open decisions.

**Status:** Analysis and architecture; no assistant runtime  
**Built with:** Markdown, Node.js architecture verification tests, Python planning checks, diagrams

[Project guide](docs/PROJECT_GUIDE.md) · [Every file explained](docs/FILE_GUIDE.md) · [Licenses and dependencies](docs/LICENSE_REVIEW.md) · [Security policy](SECURITY.md)

## Start here

- [PROJECT-WORKFLOW.md](PROJECT-WORKFLOW.md) — Documentation: EA: Guided Project Workflow. Covers Current Position; Responsibilities Across Phases; Question And Document Cycle.
- [brainstorm/README.md](brainstorm/README.md) — Documentation: EA ZI: Shared Analysis Workspace. Covers Open Archi; Editing; Projects And Colors.
- [brainstorm/ZI-SCOPE.md](brainstorm/ZI-SCOPE.md) — Documentation: EA ZI: Read, Understand, Guide. Covers Confirmed First Demonstration — 2026-09-19; Product Intent; Customization And Internal Creation.

[Detailed setup, usage, and development notes](PROJECT_NOTES.md) preserve the previous project documentation.

## Repository layout

| Path | Role |
| --- | --- |
| [brainstorm/](brainstorm/) | Architecture planning, diagrams, and validation notes (64 tracked entries). |
| [docs/](docs/) | Project documentation, decisions, and reference material (5 tracked entries). |

## Verification

Run the architecture contract suite, shell syntax checks, and Python checks locally:

```bash
python3 -m py_compile brainstorm/tests/test_math.py
bash -n brainstorm/*.sh
node --test brainstorm/tests/test_*.mjs
python3 -m unittest brainstorm/tests/test_math.py
```

![Verification output](assets/real-cli-proof.png)

## Scope and current limits

Memory targets and proposed capabilities remain design goals. The separate Archi application is used to edit some diagrams.

## License

Original project code retains **MIT** terms in [LICENSE](LICENSE). Third-party libraries, media, data, models, and tools retain their own terms. See the [license review](docs/LICENSE_REVIEW.md) and [dependency inventory](docs/DEPENDENCIES.csv).
