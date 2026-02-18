---
name: feature-pr
description: "Implement a feature as a pull request. Use when Jake asks for a code change, new feature, enhancement, or any work that should result in a PR. Covers implementation, documentation, testing, and PR creation."
---

# Feature PR

When Jake requests a feature or code change, deliver a complete pull request.

## Workflow

1. **Clarify scope** — If the request is ambiguous, ask one round of questions. Don't over-ask.
2. **Create a branch** — `feature/<short-description>` from the default branch.
3. **Implement the feature** — Write clean, well-structured code.
4. **Document the code** — Add/update inline docs and comments for critical and fairly critical parts of the change. Don't over-document trivial code.
5. **Write tests** — Cover critical paths and edge cases with appropriate test types:
   - Unit tests for logic-heavy functions
   - Integration tests for cross-module interactions
   - Match the repo's existing test framework and conventions
6. **Commit with clear messages** — Use conventional commits if the repo does, otherwise descriptive messages.
7. **Push and open a PR** — Include:
   - Clear title summarizing the feature
   - Description with what changed, why, and how to test
   - Link any related issues
8. **Link the PR** — Always end your response with the PR URL so Jake can navigate to it directly.

## Code Quality Checklist

- [ ] Code is documented (comments on non-obvious logic, docstrings on public APIs)
- [ ] Tests pass locally before pushing
- [ ] No unrelated changes in the diff
- [ ] PR description is complete

## Output Format

End every response with:

```
🔗 PR: <url>
```
