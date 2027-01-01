---
name: commit-style
description: >-
  Commit message rules based on Conventional Commits. Use when writing, rewording, or
  squashing git commits.
disable-model-invocation: true
---

# Commit style

If the repository has its own documented commit conventions, such as a commitlint config
or a contributing guide, those win.

## Steps

1. Read the staged diff and the recent log (`git log --oneline -10`) to learn the scopes
   this repository uses. If the diff holds unrelated changes, suggest separate commits.
2. Read `respectful-code.md`, `google/inclusive-documentation.md`, and
   `google/highlights.md` in `../code-style/references/` if you haven't in this session.
   Check the added lines and your message against them. To look up a word, search
   `google/word-list.md` in the same folder, because it's very large. If the folder is
   missing, tell the user that the `code-style` skill isn't installed, and continue with
   the rules here.
3. Settle how much detail the user wants, as described in the next section.
4. Write the message, then commit only if the user asked you to commit.

## Ask about detail

The default is a short message. Before the first commit of a session, ask the user once:
"Short commit message, or a detailed description of the changes?" Use the answer for the
rest of the session.

Don't ask if the user has already stated a preference, in this conversation or in their
instructions. If you can't ask, use short.

- **Short**: the subject line alone. Add a body of one or two sentences only when the
  reason for the change isn't clear from the subject. Don't list files or walk through
  each change, because the diff already shows that.
- **Detailed**: a body that explains what changed and why, grouped by purpose.

## Format

Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footers]
```

- Types: `feat` for a new feature, `fix` for a bug fix, otherwise `docs`, `style`,
  `refactor`, `perf`, `test`, `build`, `ci`, `chore`, or `revert`.
- Write the description in the imperative mood, in lowercase, with no final period. Aim
  for 50 characters and keep the whole subject line within 72.
- Wrap body and footer text at 70 to 100 columns per line. Don't break URLs to fit. Short
  last lines are fine.
- Mark a breaking change with `!` and a `BREAKING CHANGE: <what callers must do>` footer.
  Include it even in short mode, because people and release tools depend on it.
- Keep required footers, such as issue references and sign-offs, in both modes.

**Example, short:**

```text
fix(auth): reject expired refresh tokens
```

**Too much for short mode:**

```text
fix(auth): reject expired refresh tokens

- Add isExpired() to token.ts
- Call isExpired() in refresh.ts
- Update the import in index.ts
- Add two tests to token.test.ts
```
