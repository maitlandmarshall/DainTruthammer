---
name: campaign-markdown
description: Maintain Truthammer Codex and Character records, link campaign Markdown, and stage or promote brainstorms with the correct knowledge tags and table roles.
---

# Campaign Markdown

## Codex and Character pages

- Put enduring facts on the relevant Codex shelf, such as Characters, Places, Items, Factions, Powers, Lore, Events or Rules. Create or expand an entry when a subject recurs, a discovery materially changes it, or a fact or visual would otherwise be hard to find.
- For a substantive Codex entry, put a canonical reference image near the top by default. To create or update it, use built-in `imagegen` with the [Campaign Visual Style Guide](../../../Codex/Images/Campaign%20Visual%20Style%20Guide.md) and established visual references. Save the selected image beside its entry when practical and verify the embed. Honour text-only requests and record any agreed deferral or render blocker on the entry.
- Use a one-line summary and short sections for status, what Dain or the party knows, uncertainties, dated events and related entries. Include only sections useful for the subject.
- Give recurring character pages a `## Table Role`. Use **Player Character** with player and known aliases, **DM-controlled / NPC**, or **Unknown / To verify**. Keep the [Table Roster](../../../Codex/Lore/Table%20Roster.md) and character pages in sync when control changes.
- For changes to stats, resources, inventory, spells, relationships, chronology or ongoing hooks, use the [state and threads guide](references/state-and-threads.md).

## Knowledge tags

- Use `[Party]`, `[Character-only]`, `[NPC-only]` and `[DM-private]` to say who knows a fact. DM prep stays out of player-facing prose unless established in play.
- Use `[Inferred]` for a deduction, `[Rumor]` for an unverified in-world claim, `[To verify]` for an unresolved detail, and `[Retcon]` for a later correction. Keep uncertainty markers until evidence resolves them.

## Brainstorm staging and promotion

Follow the [Brainstorm guide](../../../Codex/Brainstorm/README.md) for idea-stage pages, their proposed canon shelf, and promotion. Use `Codex/Brainstorm/` for speculative mechanics, lore and backstory. Link an approval question from [Open Threads](../../../Codex/Lore/Open%20Threads.md) when it needs follow-up. Promote only the explicitly approved material, then update affected records, check links and images, and save the scoped archive snapshot. Keep any unapproved material in Brainstorm. Concept art can be made on request, with its status clearly marked.

## Links and verification

- Use relative Markdown links with spaces encoded as `%20`. Link the first meaningful mention in a stable section and cross-link related files. From `Adventures/YYYY-MM-DD.md`, for example, link Dain with `[Dain Truthammer](../Codex/Characters/Dain%20Truthammer.md)`.
- Link dated Codex discoveries back to their sessions and link the session's stable sections back to Codex. Plain names are fine during fast live capture. During cleanup, add useful links.
- Verify the local targets of changed links. From the repository root, check image embeds with `python3 -B .agents/skills/campaign-markdown/scripts/verify_markdown_images.py`, passing the changed Markdown paths. If a target is missing, resolve the path, create a sourced stub where appropriate, or mark the reference `[To verify]`.
