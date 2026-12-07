# 20261130_variable_expansion_hook

**Date:** 2026-11-26 – 2026-11-30 (one session left open)
**Branch:** main (main-direct work-line)
**Surface:** claude-code
**Machine:** air
**Session:** Dan (air, dotfiles, 20261126T1357, opus-5.5) · /Users/dan/.claude/projects/-Users-dan-code-dotfiles/bc9302ad-a9c5-40e3-8753-89beb225e8a8.jsonl · —

## Summary

Dan pasted a run of permission prompts from verification-repo sessions and asked why each fired. The first two were curl allow-rule misses: an HTML download (no `.html` rule) and a PDF download with `-A "Mozilla/5.0"` (the extra flag breaks the `curl -fL -o *.pdf *` prefix). Along the way we established that WebFetch returns a small model's processed answer rather than verbatim text, so curl-to-file is the right tool when the verification work needs exact quotes — and that HTML carries somewhat more prompt-injection surface than PDF (more places to hide text, more user-written content), but the permission prompt is not what defends against injection, so an allow rule barely moves that risk. Dan had `-A *` added for `.pdf`, plus `.csv` with and without `-A` (commit `58b23af`, before this convo was named). `.html` was not added.

A Wayback Machine Save Page Now curl (`-o /dev/null -w …` to `web.archive.org/save/…`) was left prompting on purpose: it publishes to a third party, permanently.

Then three prompts in a row came from shell expansion: `…; echo $?` ("A variable in this command can't be checked before it runs"), a `<(…)` process substitution ("A command used as a file…"), and a grep whose double-quoted pattern held a live `$(…)` ("Parse error" — bash would actually have run `d|b|n|…` as a pipeline). Dan asked for a deny hook on variable expansion. Because the reason text contradicted FINDINGS (variables were supposed to be fine outside loops), we ran a 25-command headless marker-file probe before designing it. It showed the matcher on 2.1.322 prompts on variables and `$(…)` everywhere, exempts bare `$HOME`, and phrases reasons in plain English. Dan had process substitution folded into the same hook. Plan 05 written for a fresh agent.

## Topics Explored
- curl allow-rule shape: literal prefixes; extra flags and non-listed extensions fall through to the default prompt
- WebFetch returns a processed answer, not full text — matters for quote verification
- Prompt-injection surface of HTML vs PDF, and why the permission prompt is not the defence
- Wayback Save Page Now as a third-party write
- Matcher behaviour on `$var`, `${var}`, `$?`, `$(…)`, `<(…)`, single-quoted and escaped `$`

## Provisional Findings
- On Claude Code 2.1.322 the matcher prompts on any variable except bare `$HOME`, on `$(…)`, on a bare `$`, and on `<(…)` — outside loops as well as inside. Single-quoted `$` in ordinary arguments and escaped `\$` run silently. See FINDINGS 2026-11-30.
- This supersedes FINDINGS 2026-06-06 ("variables fine at top level") and probe 03 ("`$(…)` never bails"); a matcher change is the likely cause but wasn't shown.
- Reason text now reads "A variable… / A nested command… / A command used as a file…" instead of node names.

## Decisions Made
- Allow `curl -fL -A * -o *.pdf *`, `curl -fL -o *.csv *`, `curl -fL -A * -o *.csv *` (shipped, `58b23af`). Not `.html` — not asked for.
- Leave Wayback `/save/` curls prompting.
- One Strategy-2 hook for variables, command substitution and process substitution, exempting bare `$HOME` — [plans/05_block_variable_and_substitution.md](../plans/05_block_variable_and_substitution.md).

- After the first close-out: an `mdls -name kMDItemNumberOfPages` prompt was a plain allow-list miss. Rather than allowing `mdls`, which is Mac-only and returns `(null)` for files Spotlight hasn't indexed, `personal_info.md` now tells agents to use `pdfinfo`, which is already allowed (`7f390e8`).

## Results
- [results/20261130_variable_expansion_probe.md](../results/20261130_variable_expansion_probe.md) — full probe table with verbatim reason text

## Open Questions
- Does the matcher also exempt `"$HOME"`, `${HOME}`, `$PWD`, `$TMPDIR`? (Plan 05 step 0 probes these.)
- Does a `$` inside a quoted heredoc body (`<<'EOF'`) prompt? Matters for the `git commit -m "$(cat <<'EOF' … EOF)"` idiom, which the `$(` rule will block either way.
- Should `.html` get the curl allow rules? Discussed, recommended, not decided.
