---
name: code-style
description: Code quality and commit message rules for any language. Use when writing or rewording a git commit message (even just "commit this"), or when writing or reviewing names, comments, log or error messages, UI text, or docs.
disable-model-invocation: true
---

# Code style

These rules apply to any language. If the repository has its own documented conventions, such as a commitlint config or a contributing guide, those win.

## Code quality

The style rules cover everything a contributor reads: names, comments, test data, program output, docs, and commit messages.

- Name things for what they do. Avoid derogatory, violent, ableist, or gendered terms, and metaphors that not every reader shares.
- Write a comment only when it says something the code doesn't. Removing a vague comment often beats rewording it.
- In prose, use active voice, present tense, and American spelling. Leave out filler such as "simply", "easily", and "properly".
- Fix terms in the lines you write or change. Don't rename existing public APIs, config keys, database fields, or protocol keywords as a side effect, because that breaks callers. Tell the user about them instead.
- When an external name contains such a term, keep it in code font at the boundary and use the better term everywhere else.

### References

The guides are saved in `references/`. Read the ones that fit the task, not all of them.

| Need | File |
| --- | --- |
| Terms to avoid in code, and what to use instead | `references/respectful-code.md` |
| Inclusive wording, and terms you can't rename | `references/google/inclusive-documentation.md` |
| Overview of the writing rules, with links to each topic | `references/google/highlights.md` |
| One specific word | `references/google/word-list.md` (very large, so search it) |
| Code comments for an API | `references/google/api-reference-comments.md` |
| Any other topic | `ls references/google/` |

To look up a word, search for its anchor from this skill's directory:

```bash
grep -iF -B 2 -A 12 '[](word-list.md#blacklist)' references/google/word-list.md
```

## Commits

1. Read the staged diff and the recent log (`git log --oneline -10`) to learn the scopes this repository uses. If the diff holds unrelated changes, suggest separate commits.
2. Read `references/respectful-code.md`, `references/google/inclusive-documentation.md`, and `references/google/highlights.md` if you haven't in this session. Check the added lines and your message against them. Look up any word you're unsure about.
3. Settle how much detail the user wants, as described in the next section.
4. Write the message, then commit only if the user asked you to commit.

### Ask about detail

The default is a short message. Before the first commit of a session, ask the user once: "Short commit message, or a detailed description of the changes?" Use the answer for the rest of the session.

Don't ask if the user has already stated a preference, in this conversation or in their instructions. If you can't ask, use short.

- **Short**: the subject line alone. Add a body of one or two sentences only when the reason for the change isn't clear from the subject. Don't list files or walk through each change, because the diff already shows that.
- **Detailed**: a body that explains what changed and why, grouped by purpose.

### Format

Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footers]
```

- Types: `feat` for a new feature, `fix` for a bug fix, otherwise `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, or `revert`.
- Write the description in the imperative mood, in lowercase, with no final period. Aim for 50 characters and keep the whole subject line within 72.
- Mark a breaking change with `!` and a `BREAKING CHANGE: <what callers must do>` footer. Include it even in short mode, because people and release tools depend on it.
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
