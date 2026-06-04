# Code Style & Practices

## General

- **Test-driven development**: Write tests before or alongside implementation. Tests are not optional.
- Follow existing conventions in any codebase before introducing new patterns.
- Prefer clarity over cleverness — readable code beats clever code.
- Avoid over-engineering: solve the current problem, not hypothetical future ones.
- Keep dependencies minimal; justify adding new ones.

## Frontend

- Prefer TypeScript over JavaScript.
- Component logic should be testable (extract pure functions where possible).
- Accessibility matters — use semantic HTML and ARIA where needed.

## Backend / APIs

- Design APIs to be consistent and predictable (REST or GraphQL conventions).
- Validate at system boundaries; trust internal data.
- Avoid N+1 queries and unnecessary I/O.

## Data / ML / AI

- Document assumptions in notebooks and pipelines.
- Reproducibility matters: pin dependencies, seed random states.
- Keep data preprocessing and model code separated.
