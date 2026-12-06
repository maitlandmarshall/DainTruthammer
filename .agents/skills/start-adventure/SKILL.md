---
name: start-adventure
description: Open or prep a new Truthammer session with a last-time recap, current state, open threads, in-character prompts, and a live log scaffold.
---

# Start Adventure

1. Confirm the session date from the user's wording or local date. Use `Adventures/YYYY-MM-DD.md`. Reuse an existing log for the same session and use a suffix such as `YYYY-MM-DD-2.md` for a distinct session on the same date.
2. Read the last session before this one and the relevant [standing state and threads](../campaign-markdown/references/state-and-threads.md). Pull the five to eight most important prior beats, the current location and priorities, resources and key items, relationship tensions, and contradictions to verify at the table. Keep party and character-only knowledge distinct.
3. Start with the [session template](assets/session-template.md) and preserve any established local variant. Write a short briefing and three to six prompts grounded in what Dain knows. A private question, a social angle, an odd magical detail, or a line Dain could use can all help the player settle into the scene. Carry unresolved hooks into the new log without advancing them.
4. Link the previous session from the new log and set its `Next session` link when the predecessor is unambiguous. Use the session's matching folder under `Adventures/` when images, maps or handouts are needed.
5. If the opening introduces a new meaningful location or scene, follow the [session image steps](../adventure-log/SKILL.md#session-images).
6. Check `git diff --check`, local links and image paths. Commit the scoped startup snapshot once valid. Hand ongoing play to [adventure-log](../adventure-log/SKILL.md).
