---
name: code-style
description: >-
  Code quality and wording rules for any language. Use when writing or reviewing code,
  names, comments, log or error messages, UI text, test data, or docs.
disable-model-invocation: true
---

# Code style

These rules apply to any language. If the repository has its own documented conventions,
such as a contributing guide, those win.

## Code quality

Always aim for a small diff and a high-quality change. Solve the whole problem, including
the callers and existing tests it affects, with the fewest changed lines that stay clear
and correct. Reuse what the codebase already has, and leave unrelated refactoring,
renaming, and reformatting out. Don't shrink the diff by skipping error handling or
validation, or by patching a symptom instead of the cause.

The style rules cover everything a contributor reads: names, comments, test data, program
output, and docs. For commit messages, use the `commit-style` skill.

- Name things for what they do. Avoid derogatory, violent, ableist, or gendered terms, and
  metaphors that not every reader shares.
- Write a comment only when it says something the code doesn't. Removing a vague comment
  often beats rewording it.
- In prose, use active voice, present tense, and American spelling. Leave out filler such
  as "simply", "easily", and "properly".
- Wrap prose in docs at 70 to 100 columns per line. Don't break tables, code blocks, or
  URLs to fit, and don't rewrap existing paragraphs you aren't changing.
- Fix terms in the lines you write or change. Don't rename existing public APIs, config
  keys, database fields, or protocol keywords as a side effect, because that breaks
  callers. Tell the user about them instead.
- When an external name contains such a term, keep it in code font at the boundary and use
  the better term everywhere else.

### Clean code

This section and the next follow *Clean Code: A Handbook of Agile Software Craftsmanship*
by Robert C. Martin, including the views it collects from Bjarne Stroustrup, Grady Booch,
Dave Thomas, and Michael Feathers.

- **Readable**: write code that reads from top to bottom like clear prose, with
  straightforward logic. Someone other than the author should be able to understand and
  extend it. Prefer the obvious version over the clever one.
- **Decisive**: include only what the problem needs. Leave out speculative options, dead
  code, and commented-out code.
- **One way**: provide one way to do each thing. Before you add a helper or pattern, look
  for an existing one and use it.
- **Complete**: handle every error path, and never swallow an error silently. Release what
  you acquire, such as memory, files, locks, and connections, on failure paths too. Check
  shared state for race conditions.
- **Efficient**: avoid wasted work, such as a query inside a loop, but don't trade
  readability for speed without a measured need.
- **Cared for**: before you finish, reread the diff for details such as inconsistent
  names, edge cases, and leftover debug code.

### Structure and naming

- Give each function one job, and each file or module one area of responsibility. When
  your change makes one hold a lot of data or many functions, move the separate concerns
  into their own units. Split only what your change touches, so the diff stays small.
- Give each business rule its own function, named as the question it answers, instead of
  leaving a raw condition inline. Start names that return true or false with `is`, `has`,
  `can`, or `should`, such as `canCancelOrder` or `isInvoiceOverdue`. Keep these functions
  free of side effects.
- Start names of functions that do something with a verb, such as `sendInvoice`. Use nouns
  for data and types.
- Follow the casing of the language and the repository, such as `can_cancel_order` in
  Python.

```text
Before: if (order.status == "paid" and order.shippedAt is empty) ...
After:  if (canCancelOrder(order)) ...
```

### Tests

- If the repository has no tests, never add tests, a test framework, or test config on
  your own. If you think the change needs a test, say why and ask the user. Write it only
  if they agree.
- If the repository has tests, follow its conventions and update the ones your change
  affects.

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
