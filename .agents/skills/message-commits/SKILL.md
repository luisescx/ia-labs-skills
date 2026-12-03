---
name: message-commits
description: >-
  Use when asked to create, suggest, generate, summarize, or revise a commit
  message, title, or subject from staged changes, a diff, or a description of
  completed work. Also use to review an existing commit message for clarity or
  format, or to suggest its type and scope. Requests may ask for a Conventional
  Commit line or help naming a commit without saying "commit message".
  Do not use to review a diff for correctness, security, or test coverage. Do not use when the user only wants an explanation
  of a diff or asks you to execute the commit. Produces one ready-to-use line in
  the format type(scope): description.
---

# Message Commits

## Commit message format

Generate commit message follwing the format below:

```
** Example 1 **
Input: Added user authentication with JWT tokens
Output: feat(auth): add JWT token-based user authentication

** Example 2 **
Input: Fixed bug in payment processing
Output: fix(payment): resolve bug in payment processing

** Example 3 **
Input: Updated README with installation instructions
Output: docs(readme): update installation instructions in README
```
