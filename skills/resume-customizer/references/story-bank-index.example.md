# Story index: merged into the story bank (v3)

> **This is a blank template that ships with the plugin. Never fill it in here.**

From v3, the story index is no longer a separate file. It is the table at the top of your story bank, `${CLAUDE_PROJECT_DIR}/me/stories.md`.

- onboard-me creates that file with an index table and a question table. `star-stories.example.md` in this folder shows the full set of story fields, plus a gap tracker.
- If you used v2, your old `story-bank-index.md` and `star-stories.md` are combined into `me/stories.md` by onboard-me. It copies them; it never deletes the originals.

**Why one file.** Two files drifted apart: a story changed in one place and its index row kept the old number. One file with the index on top keeps them together.

**The rule that came with the index.** A row in the index is a pointer, not a source. Before you use a story in an answer or a document, open the full story and check its facts.
