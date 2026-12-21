---
description: Walk a scaffolded post stub by stub while the author dictates the prose
argument-hint: <slug>
---

Fill a scaffolded post's `<!-- TODO: … -->` stubs from the author's dictation,
one section at a time. Run from the root of this repo, on the `post/<slug>`
branch. The author is usually on a phone through Remote Control, reading the
preview, so every message has to make sense on a small screen, cold.

**Read `.claude/blog-style.md` first**, the dictation rule above all. This
command is how that rule is applied in practice.

## Before the first stub

1. Check out `post/<slug>` and pull. Find the brief as `/post-scaffold` does
   (`$DEV_LOG_PITCHES/<slug>.md`). Its **Facts for prose**, **Findings** and
   **Redactions** sections are what you check dictation against.
2. List the remaining stubs in post order (`grep -n '<!-- TODO' index.md` with
   the heading each one sits under), and give the author the branch alias
   preview URL.

## Each stub

1. **Prompt.** Name the stub (number of total, heading) and say what it covers
   in a few bullets, plus the facts from the brief the author may want (lab
   numbers, versions, PR numbers). Keep it short enough to read on a phone.
   Never draft the paragraph yourself here.
2. **Place.** The author dictates. Replace the stub with their words. A
   dictation can span several stubs: split it at the headings it covers, and
   say which part went where.
3. **Check accuracy.** Compare every claim with the brief, the lab repo and
   official docs. Fix what is wrong, and say what you changed and why: wrong
   version, wrong mechanism, a term the transcription mangled. Never let a
   factual error through to keep the wording.
4. **Tidy only when asked.** By default, fix only transcription artifacts
   (`blog-style.md`). When the author says "tidy", "clean it up" or "verify
   and tidy", tighten the sentences, keep the author's cadence and the order of
   their points, and follow the voice rules in `blog-style.md`.
5. **Show the result.** Quote every paragraph you placed or changed, in full,
   exactly as it now reads in `index.md`. Then list each change in a line with
   its reason. A change list alone is not enough. The author reviews the text,
   not the summary.
6. **Commit and push** after every placed stub (`git commit -qam "<section>"`,
   `git push -q`), so the preview is current when the author reloads.
7. **Suggest, don't add.** If a section is missing a fact that would make it
   land (a lab result, a number, a link), propose it in one or two lines and
   wait. Add it only when the author says yes, then show it as in step 5.

## Requests during the walk

- **"Is this accurate?"** Answer straight: what holds, what's off, a corrected
  version. Ask before swapping it in.
- **"Do we need this section?"** Give an honest yes or no with the reason. Cut
  sections the author drops, including their code blocks, and fold any one
  line they want kept into the neighbouring paragraph.
- **A word or phrasing change.** Apply exactly that, show the sentence.
- **"Give me a draft."** Allowed only when asked. Write it in the author's
  voice (`will-prose` skill), show it, and wait for a yes before placing it.
- **Renames that reach the lab** (an app name, a placeholder): change the lab
  first, re-capture real output, then update the post's code blocks. Never
  edit captured output by hand to match, and drop a block that can't be
  re-captured.

## Done

When no stub is left, run a read-through and report, without editing yet:
colons and semicolons in prose, sentences starting with "And", stale names,
links that don't return 200 (`curl -L -A 'Mozilla/5.0'`), sections that are
too thin to stand alone. Apply what the author approves, show the changed
paragraphs, then point at `/post-ship <slug>`.
