# Contributing to Reflet

Thank you for your interest in Reflet. All design decisions, issues, and pull requests are reviewed and merged exclusively by `@WeekAhrin`.

## Workflow

1. **Open an issue first** using one of the structured issue forms (`Bug report` or `Feature request`). Wait for triage and the `accepted` label before starting substantial implementation work.
2. **Create a focused branch** from `main`. Keep pull requests small and scoped to a single issue.
3. **Follow commit conventions** — use Conventional Commits (`feat:`, `fix:`, `perf:`, `docs:`, `refactor:`, `ci:`). Signed commits (SSH or GPG) are recommended and required on protected branches.
4. **Open a pull request** against `main` using the PR checklist. All merges use **Squash and merge** after maintainer approval and passing checks.

## Code quality requirements

- Standard ISO C++20/23/26 compatible with `-Wall -Wextra -Wpedantic` (and `-Werror` where enabled).
- Format C++ changes with `clang-format` (`.clang-format` in the repository root; check with `clang-format --dry-run --Werror`).
- Preserve zero-allocation steady-state hot paths in rendering and input routing (`SCOPED_ZERO_ALLOC_GUARD()`).
- Run the repository test suite before opening a PR (`ctest --output-on-failure`).
- Update relevant documentation when changing public APIs, CLI flags, or CMake options.

## License

By contributing, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).
