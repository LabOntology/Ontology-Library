# Contributing to the Ontology Library

Thank you for helping lab data speak one language. Contributions follow the standard
GitHub flow, with one specificity described in step 5.

## What you can contribute

- **Lab configurations** (`configs/`) — your laboratory's ontology configuration (`.jsx`), even a draft
- **Instrument definitions** (`instruments/`) — devices and their import mappings
- **Docs & terms** (`docs/`) — clarifications, fixed terms, diagrams
- **Reports & ideas** — open an Issue or start a Discussion (no code needed)

## How a contribution travels

1. **Fork** this repository and create a branch
2. **Add or change** files — one lab / one instrument / one topic per pull request
3. **Open a pull request** — describe the lab, instruments, and units involved
4. **Review** — maintainers check naming, units, and consistency with the shared model
5. **Merge & sync** — after merge, changes are imported into the project's internal
   source-of-truth repository and published back here and on
   [labontology.org](https://labontology.org)

> Because of step 5, a short delay between merge and appearance in the online
> Ontology Library is normal.

## Configuration guidelines

- One folder per lab type: `configs/<lab-name>/` with the `.jsx` file and a short `README.md`
- Use SI units where possible; name the unit explicitly for every measurement
- Reuse existing instrument definitions from `instruments/` before adding new ones
- Do not include real experiment data or personal information — configurations only

## Licensing of contributions

By submitting a pull request you agree that your contribution is published under
**CC BY 4.0** (configurations, data, documentation) or **Apache-2.0** (code and tooling),
matching the file type you change. See [NOTICE](NOTICE).

## Questions

Open a **Discussion** (Q&A) — or propose an idea in **Ideas**.