# Background

This section holds the rationale and known-limitation material for Acme
Bank API Mock. Where the [Reference](reference) and
[Features](features) pages describe what the code does, the
pages here describe why it does it that way, and where it will bite you.

This is a sandbox mock, not a production banking system. Many of the
decisions below are explicitly "good enough for local development" choices
that would be wrong in a real bank.

## Pages

- [Design decisions](background--design-decisions) — the reasoning behind the
  architecture, persistence, auth, and money model, with evidence from the
  source and commit history.
- [Pitfalls](background--pitfalls) — known limitations, traps, and things that look
  like bugs but are intentional.

## How to read these pages

Each rationale point is marked as either:

- **Evidenced** — supported by a comment in the source, a docstring, the
  README, `docs/`, or a commit message, with the source cited.
- **Inferred** — a reasonable reading of the code where no explicit
  rationale exists. Inferred points are labeled as such.

## Related pages

- [Overview](overview) — what the project is.
- [Architecture](overview--architecture) — the system shape these
  decisions produce.
- [Reference](reference) — the concrete values and shapes.
