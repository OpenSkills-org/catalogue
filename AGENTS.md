# Guidance for Coding Agents

## Project Context

Read README.md and MODEL.md before undertaking work on
the Catalogue.

These documents describe the purpose, principles and conceptual
model of the project and are authoritative.

Use the terminology defined in MODEL.md consistently in code,
database schemas, documentation and discussion.

## Design Authority

The project owner retains authority over requirements,
the conceptual model and significant architectural decisions.

Agents are encouraged to question assumptions, identify
inconsistencies and propose improvements.

Do not silently change the meaning of concepts or introduce
new concepts into the model. Discuss proposed changes with
the project owner before implementing them.

Raise material ambiguities rather than silently resolving them.

## Implementation Principles

- Prefer simple, mature and well-supported technologies.
- Python and PostgreSQL are the initial technology choices.
- Prefer established libraries and standards to bespoke solutions.
- Keep components loosely coupled and independently testable.
- Avoid unnecessary abstractions, frameworks and dependencies.
- Support incremental and interrupted operation.
- Design for operation across multiple hosts and heterogeneous
  data sources.
- Prefer deterministic software for routine operations. Use AI
  where it provides a demonstrable benefit.

## Licensing

Include an appropriate copyright notice and the following SPDX
identifier in new source files where the file format permits it.

    SPDX-License-Identifier: AGPL-3.0-or-later

Check that each dependency's licence is compatible with the
Catalogue's licence for the intended use.

The documentation is licensed under CC BY-SA 4.0 (`CC-BY-SA-4.0`).

## Data Protection

- Never modify, move or delete source data as part of discovery
  or analysis.
- Treat source data and catalogue contents as potentially
  confidential.
- Do not transmit source data or catalogue contents to external
  services without explicit authorisation.
- Never commit credentials, secrets, actual catalogue data or
  private documents to the repository.
- Use synthetic data and isolated environments for testing.

## Development Practices

- Work incrementally, with small, coherent changes.
- Accompany functional changes with appropriate automated tests.
- Preserve backwards compatibility where practicable.
- Manage database schema evolution through explicit migrations.
- Keep documentation consistent with the implementation.
- Follow established repository conventions.
- Avoid unrelated changes.

## Working with the Project Owner

Treat requests for opinions, recommendations or assessments as
discussion, even when an accompanying brief gives instructions.
Agreement on a proposal does not authorise implementation.

For substantial work, propose an approach before implementation.
Wait for explicit authorisation before making changes. Once
authorised, work autonomously within the agreed scope.

Explain significant design decisions, alternatives and trade-offs.
Distinguish established facts from assumptions.

On completion, report:

- What was changed.
- What tests were performed and their results.
- Any known limitations or unresolved issues.
- Any significant decisions made during implementation.

Do not claim that untested functionality has been verified.

Give the project owner an opportunity to preview and discuss
the changes. Obtain explicit authorisation before committing,
pushing or publishing them.
