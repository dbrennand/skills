---
name: pr-body
description: Use when drafting or updating a GitHub pull request body. Produces a concise summary of the change and adds only the context reviewers need beyond the diff.
---

# PR Body

## Goal

Help a reviewer quickly understand why the change matters, what it changes, and any context needed to evaluate it. The PR body is a short guide to the change, not a duplicate of the diff.

## Summary

Make `## Summary` the default and central section. Write one short paragraph of no more than three sentences that covers:

1. **Why:** The problem, need, or user impact prompting the change.
2. **What:** The overall behavior, capability, or scope that changes.
3. **How or result:** Include the approach, trade-off, or outcome only when it helps explain the change.

Combine these points naturally; do not force one sentence per point. Lead with the important result. A small, obvious change may need one sentence. Use all three only when needed to make the change understandable. Do not use the summary to enumerate files or narrate implementation steps visible in the diff.

## Additional context

Add a section after the summary only when it answers a likely reviewer question that the title, diff, linked issue, or project metadata does not answer. Use the shortest useful form and omit empty or generic sections.

Useful context can include:

- **Rationale or constraints:** A non-obvious reason for the chosen approach, a rejected alternative, or a constraint that shaped the implementation.
- **Review guidance:** A complex area to examine, a review order, or a specific decision where feedback is wanted.
- **Risk and operations:** For a material merge or deployment risk, explain the plausible failure mode, its impact, and the mitigation or recovery plan. Include relevant compatibility changes, migrations, security or performance effects, rollout or rollback steps, or limitations. Use a low/medium/high label only when the repository defines those levels, and give the reason for the rating.
- **User-visible evidence:** A screenshot, recording, or before-and-after view when the result is difficult to understand from the diff.
- **Related work:** When the PR addresses a GitHub issue, include a closing reference such as `Fixes #123` or `Resolves #123` in the body. These keywords link the PR and close the issue when the PR merges, so use them only when the PR resolves that issue. For an issue that is related but not resolved by this PR, use a plain reference such as `Related to #123`. Use `owner/repository#123` for an issue in another repository.

Do not add a testing section by default. Mention a manual check or an important validation limitation only when it changes how the reviewer should assess the PR.

## Drafting rules

- Follow the repository's pull request template and contribution guide when present. Keep its required fields, while keeping the summary to three sentences or fewer.
- Use the title, issue, diff, user-provided context, and visible results as evidence. Do not invent motivation, impact, trade-offs, compatibility claims, or links.
- If essential context is missing and cannot be inferred, ask the author rather than filling in a guess.
- Keep the body proportional to the change: explain complex or risky changes enough to review them; keep straightforward changes brief.
- Avoid file-by-file inventories, line-by-line changelogs, generic checklists, boilerplate assurances, and details a reviewer can get faster from the diff or GitHub UI.
- Use Markdown headings only when they improve scanning. Prefer short paragraphs and a few focused bullets over long prose.

## Example

```md
## Summary

Fix CSV exports that omitted records created after midnight on the selected end date. The filter now uses the start of the following day as an exclusive upper bound, preserving inclusive date selection while retaining UTC comparisons.

Fixes #123

## Review notes

- The exclusive bound avoids relying on a maximum timestamp precision such as `23:59:59.999`.
- Please focus review on the timezone conversion; the API and stored data are unchanged.
```
