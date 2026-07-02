# 🧪 Lab Ontology — Ontology Library

Open library of laboratory **ontology configurations** for [Lab Data Manager](https://labontology.org):
shared data shapes that let science labs store, view, report, and exchange experiment data
in one common language.

A configuration is a single `.jsx` file that describes a laboratory: its data schema,
import and export processes, and the screens of the application. Lab Data Manager loads
a configuration and becomes that lab's data system — nothing is hard-coded.

## Repository layout

| Path | Content |
|---|---|
| `configs/` | Laboratory configurations, one folder per lab type (e.g. `configs/tribology/`) |
| `instruments/` | Shared instrument definitions and import mappings |
| `docs/format/` | Configuration format documentation |

## Quick start

1. Download **Lab Data Manager** — [labontology.org](https://labontology.org) → Download
2. Pick a configuration from `configs/` (or browse the online Ontology Library)
3. Open it in Lab Data Manager — your lab's database and screens are ready
4. Optional: adjust the configuration in an AI editor (Cursor, VS Code, Claude Code…)
   through the tool's built-in MCP server

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Easiest first contributions: send your lab's
configuration (even a draft), report a term or unit mismatch, propose an instrument
you use. Questions and ideas → the **Discussions** tab.

## License

- Ontology configurations, reference data, documentation, diagrams — **CC BY 4.0** ([LICENSE-DATA](LICENSE-DATA))
- Source code, scripts, tooling — **Apache License 2.0** ([LICENSE](LICENSE))
- Third-party notices — [NOTICE](NOTICE)

*Initiated by Mary Goncharenko (Mechanical Engineering Ph.D. student, University of Florida).
Technical development by SoftCreator. Independent project — not affiliated with
Sandia National Laboratories or the University of Florida.*