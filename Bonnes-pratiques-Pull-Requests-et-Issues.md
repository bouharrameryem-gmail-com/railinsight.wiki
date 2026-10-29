# Pull Requests & Issues: Best Practices

## 1. Keep Pull Requests Small

**One PR = one logical change.**

Use these guidelines as a reference:

| Size | Lines changed* | Recommendation |
|---|---|---|
| Small | 1–200 | Ideal for most PRs |
| Medium | 200–400 | Acceptable if the scope is coherent |
| Large | 400–800 | Split whenever practical |
| Very large | 800+ | Split into smaller PRs unless there is a strong justification |

*Lines added + lines deleted, excluding generated files and other non-reviewable changes.

**Rules:**

- Keep each PR focused on one feature, fix, or refactoring.
- Avoid mixing unrelated changes.
- Prefer several small PRs over one massive PR.
- If a PR exceeds 400 lines, consider splitting it. If it exceeds 800, explain why it cannot reasonably be split.
- Write a clear title and description explaining what changed, why, and how it was tested.
- Test your changes before requesting a review.

**Why?** Smaller PRs are easier to understand, review, test, and debug. They reduce merge conflicts and help reviewers catch mistakes.

## 2. Create Issues Before Starting Work

Create a GitHub Issue for each meaningful feature, bug fix, or technical task.

Each issue should describe:

- **Goal:** What needs to be done?
- **Motivation:** Why is it needed?
- **Acceptance criteria:** How do we know it is complete?

Assign the issue to a team member and use labels when relevant. Reference the issue in the PR (e.g. `Closes #12`).

**Why?** Issues clarify responsibilities, prevent duplicated work, track progress, and provide a shared record of decisions.

## 3. Review Before Merging

- Review the diff, not just the PR description.
- Check correctness, readability, tests, and scope.
- Address review comments before merging.
- Do not approve code you do not understand.
- Keep `main` stable.

**Why?** Code review improves quality, spreads knowledge across the team, and reduces the risk of bugs.

## Golden Rule

**Every change should be easy to understand, review, test, and maintain.**
