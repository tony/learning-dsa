# AGENTS.md

`learning-dsa` is a personal collection of numbered, doctested Python lessons
teaching data structures and algorithms, each narrated through one of two
running stories.

Follow the conventions already in the tree, and keep a change scoped to what
was asked for.

## What is here

| Path | What it is |
| ---- | ---------- |
| `src/algorithms/` | Numbered algorithm lessons (`001`–`019`), plus `bst/` for binary search tree variants |
| `src/data_structures/` | Numbered data structure lessons (`001`–`010`) |
| `notes/progression-ds.md`, `notes/progression-algo.md` | Planned curricula (roadmaps); not every numbered chapter is implemented yet |
| `notes/progression-algo-binary-search-trees.md` | Roadmap for `src/algorithms/bst/` |
| `notes/lesson_template.py` | Starting skeleton for a new lesson |
| `pyproject.toml` | Dependencies, Ruff/ty config, pytest's `[tool.pytest]` doctest config |

## Which policy applies

- Documentation, user-facing text, commit messages, docstrings, and source
  comments: [.github/WRITING.md](.github/WRITING.md)
- Environment, the gates, tests, and pull requests:
  [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md)

Each of those is the single home for its subject. Where a rule seems to be
stated twice, the file listed above is the one that governs.

## Change discipline

- Make the smallest coherent change that solves the verified problem; keep
  unrelated cleanup out of it.
- Reuse an existing file, helper, API, or test before adding a new one.
- Add a file only for a durable boundary — a distinct responsibility,
  independent reuse, or splitting an oversized module — not for a
  single-use helper or a one-line re-export.
- A passing gate is evidence only once it has been shown capable of
  failing. Pair a new test with a deliberate break that proves it bites.
- Keep this file lean: delete a line whose removal would not cause a
  mistake, and push path-specific rules into a nested `AGENTS.md` instead.

A lesson file's leading digits (`002_arrays.py`) make its module stem an
invalid identifier on purpose: lessons are run as scripts and collected by
pytest, never imported, so the number can encode reading order. A lesson's
`Narrative:` section ties into one of two running stories: the Data
Analytics Pipeline for `data_structures/`, SRAS (Smart Routing and
Analytics System) for `algorithms/`.

## Python typing

Give callers the most precise signature that covers supported behavior. Use
`object` for a parameter only when every value is valid or when the function
accepts unknown input for validation. Narrow unknown values before using them.
Reserve `Any` for an inherently dynamic interface where Python cannot express
the input contract. Explain the reason there and keep unchecked values out of
the rest of the API.

Before weakening a type, inspect real callers and try a precise alternative.
A union can describe known alternatives, a protocol can name the operations a
caller must provide, and a type parameter can preserve the relationship between
an input and its result. Try both a supported call and a plausible misuse with
ty. Check what downstream callers infer, whether the error is understandable,
and whether existing valid calls still work. Never widen a type, cast a value,
or suppress a diagnostic solely to make the checker pass.

## References

- [notes/progression-ds.md](notes/progression-ds.md) — data structures
  curriculum
- [notes/progression-algo.md](notes/progression-algo.md) — algorithms
  curriculum
- [notes/recommendations.md](notes/recommendations.md),
  [notes/cpython-algorithm-study.md](notes/cpython-algorithm-study.md) —
  supporting study notes
