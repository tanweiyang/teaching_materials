---
name: edit-teaching-materials
description: Create or revise local lessons, worksheets and answer keys using only approved project files. Use for teaching material edits and classroom handout preparation.
---

# Edit teaching materials

1. Read the workspace rules in [AGENTS.md](AGENTS.md). Identify the requested
   source files, intended audience and destination before opening content.
2. Check the source and destination paths, including the destination's parent
   directories. For a missing or external reference, flag the gap and leave
   the reference unresolved. Do not fetch it.
3. Make the requested edits. Preserve the learning objective, numbering and
   unrelated user edits. For a new version, use a fresh project filename
   and keep the original intact.
4. Review the edited sections. Check that each question still matches its
   answer key and that student copies contain no instructor-only notes or
   solutions unless requested. Skip checks that require unsafe access.
5. Report changed paths relative to the project root, checks performed and
   any unresolved references or skipped checks.
