---
name: github-prose
description: >-
  Write GitHub text that does not read as AI: commit messages, pull request
  titles and descriptions, README and docs, issues, and release notes. Strips the
  slop tells (em dashes, "not X but Y", triads, marketing cadence, bold-label
  lists) and keeps a plain developer voice. Use before committing, opening or
  editing a PR, or writing any repo prose that lands on a public or professional
  GitHub account.
---

# GitHub prose that reads human

Repo text is where AI writing shows most: every commit and PR carries a title, and
a profile people read. This user ships to a professional account and wants none of
it to look machine-written. Apply this to commit messages, PR titles and bodies,
READMEs, issues, comments, and release notes. Keep code, logs, and command output
untouched.

## Commit messages

- Imperative mood, present tense, lowercase after the type prefix:
  `fix: handle integer event IDs in the markdown report`.
- One logical change per commit. The title says what changed; the body, if any,
  says why.
- Conventional prefixes are fine: `feat`, `fix`, `docs`, `test`, `refactor`,
  `chore`, `ci`, `perf`. Skip them if the project does not use them.
- Never name an internal process in the message. No "stop-slop pass", no
  "de-slop", no "humanize", no "AI review". Describe the code change, nothing else.
- No em dashes. No "not X but Y". No trailing editorial ("much cleaner now").

Bad: `docs: de-slop README (stop-slop pass) — plainer voice, no em dashes`
Good: `docs: rewrite README backend section`

## PR titles and descriptions

Title reads like a commit: one line, what the PR does. The body answers three
things a reviewer needs, in plain sentences or short bullets:

1. What changed and why.
2. How it was tested (commands, counts: "pytest, 107 passing").
3. Anything the reviewer should watch or that is still open.

Skip the AI shapes: no "This PR introduces a comprehensive solution that...", no
three-bullet summary of three features each described in parallel, no closing line
that restates the title. Do not open with "This pull request". Just say what it does.

## README and docs

- Sentence-case headings. No emoji, no check-mark or warning icons, no decorative
  horizontal rules between every section.
- Lead with what the thing does and how to run it. Install and usage come early,
  not after three paragraphs of context.
- Prose over bullet lists unless the content is genuinely a list. Avoid a column of
  bold labels each followed by a colon and one sentence; that cadence is a tell.
- Vary sentence length. Two items read more human than a forced three. End sections
  on a fact, not a summary line.
- Cut the vocabulary that flags AI: robust, leverage (as a verb), crucial, pivotal,
  seamless, comprehensive, delve, foster, enhance, showcase, elevate, testament,
  underscore, realm, tapestry. Use plain words.

## Issues and comments

State the problem, the repro, and what you expected, in that order. For a bug:
what you did, what happened, what you expected, environment. No throat-clearing
("Great question", "I hope this helps"). No sign-off filler.

## Quick pass before you push

Read the text once and check: any em dash or en-dash range? Any "not just X but
Y"? Three parallel items in a row? A heading in Title Case or with an emoji? A
closing sentence that restates the opening? A bold-label-colon list that could be a
sentence? One of the flagged words? Fix each, then push. Pairs with `stop-slop` and
`humanize-writing` for the deeper rewrite when a piece needs it.
