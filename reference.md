# Reference

This section is a lookup-oriented companion to the narrative pages under
[Overview](overview), [Features](features), and
[API](api). Each page here collects the concrete values, shapes,
and dependencies a contributor needs when changing the code rather than
learning the system.

## Pages

- [Configuration](reference--configuration) — runtime values, environment variables,
  seed data, and the constants that govern transfer and auth behavior.
- [Data models](reference--data-models) — SQLite tables, Python dataclasses, and
  Pydantic request/response models, with the fields each one carries.
- [Dependencies](reference--dependencies) — runtime and development dependencies
  declared in `pyproject.toml`, with how each is used.

## Conventions

- Paths are shown relative to the repository root
  (`/home/factory-user/repos/acme-bank-api-mock`), e.g. `app/transfers/service.py`.
- Money is integer JPY throughout. There is no decimal currency type.
- Times are stored as ISO-8601 UTC strings in SQLite and as timezone-aware
  `datetime` objects in Python.

## Related pages

- [Architecture](overview--architecture) — how the pieces fit together.
- [Glossary](overview--glossary) — term definitions.
- [Design decisions](background--design-decisions) — why these values
  and shapes were chosen.
- [Pitfalls](background--pitfalls) — known limitations and traps.
