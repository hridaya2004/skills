---
name: code-style
description: Code quality and wording rules for any language. Use when writing or reviewing names, comments, log or error messages, UI text, test data, or docs.
disable-model-invocation: true
---

# Code style

These rules apply to any language. If the repository has its own documented conventions, such as a contributing guide, those win.

## Code quality

The style rules cover everything a contributor reads: names, comments, test data, program output, and docs. For commit messages, use the `commit-style` skill.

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
