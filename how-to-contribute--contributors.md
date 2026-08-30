# Contributors

This page identifies the people and automation visible in the repository's
git history. It is a contact-oriented roster, not a ranking.

## Human maintainer

The human commits appear under `ikeike443` and `Takafumi Ikeda`, both using
the same email address. The names are treated as one maintainer record.

| Name | Evidence | Areas touched |
| --- | --- | --- |
| ikeike443 / Takafumi Ikeda | Direct commits and merge commits in `origin/main` | API, transfer rules, authentication, dashboard, tests, and documentation |

## Automation

`Cursor Agent` appears in the history as an automated contributor. It is
listed separately from human maintainers and should not be treated as an
owner. Its recorded change focused on transfer error handling and HTTP
integration tests.

## How to use this page

For a new change, start with the relevant domain page in [Features](features)
or the [development workflow](how-to-contribute--development-workflow). The project does
not contain a `CODEOWNERS` file, an ownership rotation, or a formal support
escalation path.

## Source of this roster

The roster is derived from `git log origin/main` and can become stale as the
repository changes. See [Project history](lore) for dated milestones and
[Testing](how-to-contribute--testing) for the main validation workflow.
