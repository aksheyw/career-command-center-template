---
title: Map of my job-search folder
updated: {{DATE}}
---

One page that links every file in this folder. Claude reads it to find things. You can click the links in most notes apps.

Each line links one file. Add a line only for a file that exists. Skills add their own lines when they create a file (see the plugin's `references/workspace-layout.md`, "The map page and links back").

## About me

- [Briefing sheet](../CLAUDE.md): what Claude reads at the start of every conversation
- [Fact sheet](../me/profile.md): roles, dates, verified numbers, never-claim list
- [Story bank](../me/stories.md): my stories, index on top
- [What I am looking for](../me/targets.md): role types, cities, deal-breakers
{{IF_CANONICAL_RESUME: - [Master resume](../me/canonical-resume.<ext>): the resume every tailored version starts from}}
{{OTHER_ME_FILES: one line per other file in me/, such as background.md or gaps.md, only if it exists}}

## Now

- [What is happening now](_hot.md)
{{IF_LOG: - [Older notes](_log.md)}}

## Applications and learnings

{{TRACKER_AND_LEARNINGS_LINES, only for files that exist, or "None yet. track-application adds the tracker here when you log your first application."}}

## Companies

{{COMPANY_PAGE_LINES, one per file in wiki/companies/, or "None yet."}}

## Interview rounds

{{ROUND_LINES, exactly one per round, linking the first file that exists in this order: brief.md, debrief.md, prep.md, mock-log.md. Or "None yet."}}

## Reports

{{REPORT_LINES, one per wiki/pattern-analysis-*.md file, or "None yet. patterns adds its reports here."}}

## Originals and private files (not linked)

- `sources/`: originals, never edited
- `_private/`: pay and references. Never linked here.
