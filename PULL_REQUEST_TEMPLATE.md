## Summary

<!-- Briefly describe the change and link the approved issue (e.g. Fixes #12). -->

## Checklist

- [ ] Linked to an approved issue (or small self-contained fix)
- [ ] Builds cleanly with zero new warnings
- [ ] Relevant tests added/updated and passing (`ctest --output-on-failure`)
- [ ] Formatted with `clang-format --dry-run --Werror`
- [ ] Preserves zero-allocation hot paths where applicable
- [ ] Docs updated if public API, CLI flags, or CMake options changed
