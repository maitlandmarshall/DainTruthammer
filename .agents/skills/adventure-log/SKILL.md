---
name: adventure-log
description: Record live Truthammer session beats and clean up finished adventure logs, including character changes, open threads, scene images, and Discord captions.
---

# Adventure Log

Use the active `Adventures/YYYY-MM-DD.md` or its suffix for a distinct session on the same date. Use [start-adventure](../start-adventure/SKILL.md) for a new session and preserve its recap and roleplay sections when play begins.

## Capture a live beat

1. Append concise bullets under `## Live Notes (chronological)`. Resolve player names through the Table Roster in the account of events. Capture the user's exact words near the beat when they materially advance the fiction. Leave administrative discussion out of prompt blocks.

   ````md
   - **[Prompt]**

     ```text
     user text here
     ```
   ````

2. Record only the reported result of a natural 1. If Maitland corrects a roll or outcome, update the current summary and state and mark the superseded result in the chronology.
3. Record changes under `## Character State Changes`, `## New Canon / Important Discoveries` and `## Open Threads` as applicable. Use the [state and threads guide](../campaign-markdown/references/state-and-threads.md) to update the affected standing records as changes are established. Keep knowledge tags with the facts they qualify.
4. Use the [session image steps](#session-images) for significant visual beats.
5. When a coherent in-world beat is finished, queue its party-facing caption and images with the archive commit. Follow the [Discord adventure feed runbook](../../discord/README.md) for the authorised destination, delivery verification, receipts and fallback. Leave character-only and DM-private details, raw prompts and technical discussion out of the caption. Report any pending delivery plainly.

## Session images

- Use built-in `imagegen` for important arrivals, new recurring characters, creatures or factions, noteworthy items or landmarks, changes in travel, weather or camp, combats, rituals, reveals and strange magic. Use separate panels for distinct beats when they help. Honour text-only requests.
- Follow the [Campaign Visual Style Guide](../../../Codex/Images/Campaign%20Visual%20Style%20Guide.md) and supply relevant Codex portraits and earlier scene images as references. Start long renders alongside note-taking when possible.
- Copy the selected image into the session's folder under `Adventures/` with a descriptive filename. Add and verify its relative Markdown embed before finishing the beat. For an agreed deferral or a blocked render, record the subject, intended filename, destination and reason in the session's image backlog.

## Close out a session

- Fill `## Summary` with three to eight confirmed beats and leave the original live notes in order. Link the previous and next sessions where known.
- Reconcile the [standing state and open threads](../campaign-markdown/references/state-and-threads.md). Preserve dated changes and mark resolved threads in place.
- Use [campaign-markdown](../campaign-markdown/SKILL.md) to propagate important discoveries to affected Codex pages. Link the session and Codex entries both ways.
- Complete and embed any missing key images in the same pass. Historical cleanup alone adds no Discord posts to the feed.

## Save archive snapshots

Commit early and often after coherent, checked chunks of play or cleanup. Run `git diff --check` and verify local links and image paths in the changed pages. Stage only the files and referenced assets for the current chunk. Inspect the index first and keep unrelated staged work out of the commit. Use a scoped message such as `session: record the goblin camp reveal`. If the chunk cannot be committed cleanly, leave the worktree intact and report what remains uncommitted.
