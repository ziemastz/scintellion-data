# Agent Instructions

## Technologies and tools

- The project is written in C++20.
- Use CMake with the Ninja generator for configuration and builds.
- Before adding dependencies or tools, check whether the project already uses them.

## Workflow

- Follow full TDD: first write a test that reproduces the required behavior and
  initially fails; then make the smallest change needed to pass it, and finally
  refactor the code without changing its behavior.
- After making changes, run the relevant tests and available formatting and
  quality checks.
- Make only the changes needed to complete the task.

## Design and code quality

- Follow SOLID principles and write clean, readable, maintainable code.
- Prefer simple solutions with clearly defined responsibilities.
- Avoid unnecessary duplication and do not add abstractions without a good
  reason.
- Do not add comments to the code. Use clear names and straightforward design
  instead; add documentation only when necessary.
- Format code consistently and clearly, following the repository's formatting
  configuration. If none exists, follow the project's existing style.
