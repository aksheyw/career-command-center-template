# Working alongside the claude-code-starter-kit

Used by `onboard-me` in Stage 1 and Stage 8. The starter kit is a separate, general setup for Claude. It uses the same file names as this plugin (`CLAUDE.md`, `wiki/_hot.md`, `wiki/_log.md`), so the two share one notebook instead of making two.

## Detect

The kit is present if either is true:
- `~/.claude/starter-kit-manifest.md` exists (read only).
- The job-search folder already has a `CLAUDE.md`, even if the kit did not make it.

## If the kit or a CLAUDE.md is present

1. **Do not replace `CLAUDE.md`.** Fill `templates/claude-job-search-block.template.md`. Show it as the exact lines to add at the bottom, like a before and after. Add them only after a yes.
2. **Reuse `wiki/_hot.md`** if it exists. Show a short "Job search" section to add. Do not make a second notebook (no `.claude/wiki/`, no second hot page).
3. If `CLAUDE.md` already says "save and sync", do not add a second definition. Keep theirs.

## If neither is present

1. Create the one-page `CLAUDE.md` from `templates/CLAUDE.template.md` and `wiki/_hot.md` from `templates/_hot.template.md`. Their shape matches the kit, so a later kit install extends them.
2. Tell the person once, in one line: "There is a separate free starter kit that sets up good habits for Claude across all your work. You can add it later if you like."

## Never

- Never install, copy or edit anything in `~/.claude/`: no rules, commands, skills, hooks or settings. Those change how Claude behaves in every folder. That is the kit's job, with its own consent steps.
- Never give "save and sync" a meaning that touches version control. Here it means: update `wiki/_hot.md` (and `wiki/_log.md` if it exists), show the change first, then write.
