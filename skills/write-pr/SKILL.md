---
name: write-pr
description: Write and publish a GitHub pull request for a branch, or update its open PR, with Jira links, repository labels, and an assignee.
---

# Write a pull request

Read the branch diff and commits against the intended base. Look for relevant Jira issues in the branch name, commits, task discussion, and existing PR. Use the discussion and issues to understand why the change matters. If the rationale is still unclear, ask the user.

Choose a title that names the outcome and a description that gives a reviewer the context to understand it. For a small fix, a sentence or two explaining the previous behavior and what happens now may suffice. For a larger change, explain consequential design choices, point out anything that deserves a close look, and include relevant verification results you can substantiate. Follow the repository’s PR template when present. Embed each relevant Jira issue in the description using its key and actual URL, for example `[PAY-123](https://example.atlassian.net/browse/PAY-123)`.

## Labels and assignee

Select existing repository labels that describe the change. If none fit, skip adding labels.

Use the linked Jira assignee’s confirmed GitHub account. If there are no relevant Jira issues or all are unassigned, assign the signed-in GitHub user (`@me`). Ask whom to assign if the issues name different assignees, you cannot determine the Jira assignment, or the GitHub identity is unclear.

## Publishing

Check the worktree for staged, unstaged, and untracked changes. If any are present, summarize them and ask how to handle them. Wait for the user’s decision before committing or publishing.

Push the agreed branch changes as needed. Update the open PR for the same head repository, branch, and intended base if one exists. Read its current description, retain useful context people added, and preserve its draft or ready status. Otherwise, open a ready-for-review PR. Apply the labels and assignee, verify the published result, and return the PR link. If publication only partly succeeds, check the current PR before retrying the unfinished operation.
