# Agent Guidelines

`openqa_client` is a Python client for the openQA API. Source lives in
`src/openqa_client`, tests in `tests`.

## Build & Test

- `tox`: full suite, Python 3.10 to 3.15.
- `tox -e ci`: the checks CI runs beyond the suite: coverage diff, `pylint`,
  `black --check`, `mypy`.

## Commit and PR text

- Keep it short: a subject naming the change, and a body only when the diff
  cannot show the why. Most changes need no body at all.
- No risk or decision metaphors (`blast radius`, `one-way door`, `Merge Danger`),
  no generated benefit lists, no claim the diff does not prove. Those come from
  skill templates and do not belong in this project's history (#96).
- PR bodies: one short paragraph, or the commit body repeated. No three-section
  boilerplate and no skill template sections.
