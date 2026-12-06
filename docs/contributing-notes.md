# Notes for a first contribution to llama.cpp

Everything here was learned the hard way on 2026-12-06, on PR
[#33866](https://github.com/ggml-org/llama.cpp/pull/33866). It is written down because the
rules are not obvious and the automated checker will tell you about them only after you
have already opened the PR.

## The rules that actually bite

**One open PR per new contributor.** Your first PR has to merge or close before you can open
a second. Drafts do not count as closed. Opening two at once gets both flagged.

**The PR body follows a template.** Three sections, `Overview`, `Additional information`,
`Requirements`. Deleting the requirements section gets the PR rejected. The last two bullets
are a read-the-guidelines acknowledgement and an AI usage disclosure.

**Writing style is enforced by a bot.** [AGENTS.md](https://github.com/ggml-org/llama.cpp/blob/master/AGENTS.md)
asks for two short sentences up front, one to three short paragraphs, and everything longer
inside a `<details>` block. No headings, no bold, no emoji, no long bullet lists. The checker
names the tell it found, for example "text hard-wrapped at a fixed width, as if copied from a
terminal" or a count of headings.

**If you use an assistant, say so and name it.** The disclosure field is not optional, and
public text is expected to end with a footer like `_Written with <name>_`.

**Volume is treated as spam.** Batch submissions, or many PRs in a short window, are grounds
for a ban. One good PR a week beats five a day.

## What the checker says, and what it means

| Finding | What it actually wants |
| --- | --- |
| PR Template not respected | Fill all three sections, do not delete Requirements |
| Multiple open PRs from a new contributor | Close one, reopen it after the first merges |
| Verbose PR description | Two sentences, then `<details>`, no headings, no hard wrapping |

The checker is a bot. It does not read your code. It runs again when the PR changes, so
fixing the description is usually enough to clear those three.

## Timing, measured

On 2026-12-06 the repository was taking roughly six new PRs per hour. Two PRs merged in that
window took 3.5 and 37 hours from creation. A first-time contributor's PR does not get CI
until a maintainer approves the run, so silence in the first hours means nothing.

Expect a day or two before a human looks. Ping once after a week, never before.

## Scope, and how to keep a PR small

`common/` is linked into every tool, so a change there is a change everywhere. A reviewer
will ask whether the fix belongs in `tools/<name>/` instead. Decide that before you open the
PR, and say in the description why the wider location is necessary. If you cannot justify
it, use the narrower one.

One logical change per PR. If you find a second bug while working, write it down and open it
after the first lands.

## Reviewing your own patch

The two defects found in the patches behind this repository were both invisible to their
author and obvious to a reader with no context:

- A platform guard that omitted `!defined(__ANDROID__)`, because Android also defines
  `__linux__` while its libc lacks the function being called.
- A predicate that compared a value against a default to infer whether the user had passed a
  flag, which silently overrides the user whenever the two coincide.

Ask someone, or something, with no investment in the patch to attack it. Give it the diff and
the constraints, not the reasoning. The reasoning is what hides the bug.

## Checklist before `git push`

```
[ ] the tree builds on the platform you have, and you ran the binaries
[ ] the number you quote in the description was measured, not inferred
[ ] the description follows the template and has the AI disclosure and footer
[ ] no stray files, notes or logs in the diff
[ ] you have no other open PR
[ ] the change is one logical thing
```
