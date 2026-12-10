# Moving your files from v2 (the older version)

Used by `onboard-me` in Stage 1. Plain rule: **copy, never move, never delete, never overwrite.** The old files stay exactly where they are.

## 0. Say what you are about to read

v2 kept personal files inside the plugin's own folder, or inside a private copy (clone) of the plugin. Reading the plugin folder is normally off limits. This guide is the one exception, and only for reading. Before you look there, tell the person: "Your old files may be inside the plugin's own folder. I will only read them there, to copy them into your Job Search folder. I will not change anything there."

## 1. Where v2 kept your files

Look in these places, read-only, in this order:

1. **A backup in this folder.** `sources/v2-import/` and `_private/v2-import/`. The CHANGELOG tells people to copy their v2 files here before they update.
2. **The job-search folder itself.** If `${CLAUDE_PROJECT_DIR}/references/YOUR_PROFILE.md` exists, the person is working inside their v2 copy. Tell them plainly that a copy of the plugin should not be their job-search folder. Offer to set up a separate `Job Search` folder, and copy from here.
3. **A private copy somewhere else.** If nothing is found, ask once: "Did you use the older version of this tool from a folder on your computer? If yes, which folder?" If they do not know, move on. Do not search their whole computer.
4. **The installed plugin folder.** Check `${CLAUDE_PLUGIN_ROOT}` and its sibling version folders (`${CLAUDE_PLUGIN_ROOT}/..`). An update may have left an older version folder in place. Read only. Never write there.

If the person already updated and nothing is found, say so plainly: "I could not find your old files. The update may have replaced them. If you had a copy anywhere else, such as a clone or a backup, tell me where." Do not guess what the files held.

**What counts as a real file.** Skip any `.example.md` file. Skip a file that is only the shipped template, with every field still a `{{...}}` placeholder. A file that is **partly filled is real**: import it (see step 3 below).

## 2. What goes where

Use the table in `${CLAUDE_PLUGIN_ROOT}/references/workspace-layout.md`, section "Moving from v2". In short:

| v2 file | Copy to |
|---|---|
| `references/YOUR_PROFILE.md` | `me/profile.md`, but its pay section goes to `_private/compensation.md` and its references section goes to `_private/references.md` |
| `skills/resume-customizer/references/star-stories.md` and `story-bank-index.md` | `me/stories.md` (index on top, then the stories) |
| `skills/resume-customizer/references/detailed-context.md` | `me/background.md` |
| `skills/resume-customizer/references/interview-prep.md` | `me/interview-prep.md` |
| `references/STRATEGIC_GAP_ASSESSMENT.md` | `me/gaps.md` |
| `references/generic-resume.docx` and `.pdf` | `me/canonical-resume.docx` and `.pdf` |
| `references/CUSTOMIZATION_MEMORY.md` | `wiki/learnings.md` |
| `references/applications.md` | `wiki/applications.md`, with first name and role only in the Contact column (see step 3) |
| `references/pattern-analysis-*.md` | `wiki/pattern-analysis-*.md` |
| `output/*` | `output/` |

**Keep the originals.** Also copy every file found, unchanged, with its old path in the name:
- `YOUR_PROFILE.md`, and any other file that holds pay or reference contacts, goes to `_private/v2-import/`.
- Every other file goes to `sources/v2-import/`.

These originals prove nothing was lost. Skip this when the file was found in one of those two folders already.

## 3. Steps

1. **Show the list first.** A table: file found, where it was, where it will go, and whether a file already exists at the destination. Ask: "Shall I copy these in? Your old files stay where they are."
2. **Never overwrite a v3 file. Show a merge.** If a destination text file already exists:
   - Compare the two. List what the v2 file has that the v3 file does not, as lines to add, section by section. For the tracker, apply the Contact rule in step 3 to each candidate row before you show it.
   - Show those lines and wait for a yes. Add them. Never replace the v3 file, and never delete a line from it.
   - If the two files disagree on a fact (a date, a title, a number), do not pick one. Ask the person which is right, one conflict at a time.
   - **Word and PDF files are never merged line by line.** If the destination already exists (for example `me/canonical-resume.docx`), keep both. Copy the v2 file next to it with the date in its name, for example `me/canonical-resume-v2-2026-07-01.docx`. Then ask the person which one is their master. Never replace or edit either file.
   - **Tracker merges: fix duplicate numbers.** Both trackers number rows from 1, so a merged row can carry a **Num** already used by a different row. Two rows are the same application only if their key (company + role + date applied) matches. Keep the existing v3 rows and their numbers. Give each added row with a clashing Num the next unused number, in order. Show the old and new numbers in a table and tell the person: "I renumbered these rows so no two share a number. The Contact cells now hold only a first name and role. Nothing else in them changed." Add the Verdict and Knockouts columns with `-` for v2 rows (see `track-application`). Apply the Contact rule in step 3 to every added row before the preview, not after.
3. **Copy.** Copy Word and PDF files byte for byte, with a file copy, not a rewrite.
   - The only file you combine is `me/stories.md`: the index file goes on top, then the stories file, both unchanged.
   - **Profile:** copy `YOUR_PROFILE.md` into `me/profile.md`, but take out the pay section (compensation, current or target pay) and the references section. Put those, word for word, into `_private/compensation.md` and `_private/references.md`. In `me/profile.md`, leave one line in their place: "Moved to _private/ on <date>."
   - **Tracker Contact column:** in each copied row, write only the contact's first name and role, for example "Priya, recruiter". Leave out every email address and phone number. If the old cell holds only an email or a phone, write `-` and ask the person for a first name and role. The originals stay untouched.
   - **Partly filled files:** in the copy (never the original), replace each `{{...}}` placeholder with `[TO CONFIRM]`. List every one back to the person. The later onboarding stages ask about them.
4. **Check the copies.** For each byte-for-byte copy, confirm it matches the original (same size, or a byte comparison).
5. **Check the tracker rows.** This is required whenever `applications.md` was copied or merged. Check each row by who it is, not by counting:
   - The key of a row is **company + role + date applied**.
   - Find the shipped fictional example rows in the old table (for example Northstar or BlueCart). Show them and ask: "These look like the examples that came with the tool. Shall I leave them out?" Leave them out of the copy only after a yes.
   - For every other old row, find the row with the same key in `wiki/applications.md`. Show a table: key, found or missing.
   - If a row is missing, or two rows share a key, stop and fix it with the person before going on. A row may be missing because the old row had a blank date: match those on company + role, and ask.
6. **Show proof.** Show the final list of copied files, the merges made, the `[TO CONFIRM]` marks added, and the row check table.
7. **Tell them in one line** that the old folder is untouched, and that they can delete it themselves later, once they are happy.

## 4. After copying

Copied files may use the v2 shape. Do not rewrite them. In the later onboarding stages, read them first and only ask about what is missing. If `me/profile.md` came from v2, add new sections to it after a yes. Never replace it.

v2 trackers may use the value `cold-direct` in the Source column and older role types such as AI or Fintech in the Type column. Keep those rows as they are.
