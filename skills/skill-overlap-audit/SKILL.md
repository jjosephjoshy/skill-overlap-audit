---
name: skill-overlap-audit
description: Audit installed Claude skills and plugins, score their health 0-100, and get a prune plan. Finds overlaps, always-fire skills, weak descriptions, context cost and irrelevant plugins. Use for "audit my skills", "too many skills", "why didn't my skill trigger".
---

# Skill overlap audit

Audit every skill available to Claude and tell the user what to keep, merge, rewrite or remove, so the right skill triggers automatically and fewer tokens are wasted.

Use when the user says things like: "audit my skills", "which skills overlap", "I have too many skills", "why didn't my skill trigger", "wrong skill keeps firing", "clean up my plugins", "dedupe skills", "which plugins can I remove", "skill health check", "are my skills slowing Claude down".

Modes:
- **Quick** ("quick audit", "just the top problems"): headline, score, top 3 fixes. Skip the simulation.
- **Full** (default): everything below.
- **Re-audit** ("audit again", "did it get better"): if a previous audit is in the conversation or the user pastes one, show the score and counts before -> after.

## Step 1: Inventory

Pick the source that matches where you are running. Use every one that is available.

**Claude app (claude.ai, desktop):**
1. Collect every skill from the session's skill listing (name, plugin prefix, description), including skills served by MCP servers.
2. If a plugin-listing tool exists (e.g. ListPlugins), call it to map skills to plugins. If a skill-listing tool exists (e.g. ListSkills), use it for the user's own uploaded skills.

**Claude Code or any agent with a shell:** also read the files, which shows things the listing hides.
```bash
for d in ~/.claude/skills .claude/skills ~/.claude/plugins; do
  [ -d "$d" ] && find "$d" -name SKILL.md -not -path '*/node_modules/*'
done
```
For each SKILL.md, read only the frontmatter (`name`, `description`, `disable-model-invocation`, `paths`). Record its location: personal, project, or plugin.

Then count: total skills, skills per plugin, skills with no description, and the characters in all names plus descriptions.

Do not read every SKILL.md body. The audit is about what Claude sees at selection time: names and descriptions. Open a body only to confirm a suspected duplicate.

## Step 2: Run the checks

### A. Always-fire skills (highest priority)
Flag descriptions that claim every request, e.g. "MUST use", "use before ANY", "when starting any conversation", "always", "every task". These crowd out specific skills. Name the plugin they come from.

### B. Overlap clusters
Group skills that do the same job, even with different names. Check at least: code review, debugging, planning/specs/architecture, brainstorming, competitive analysis, research synthesis, charts/dashboards/reports, contracts/legal, documents and PDFs, making skills/plugins, building MCP servers, memory/preferences, weekly briefs/status, finance, marketing content, account setup.
Also flag:
- **Exact name collisions** across plugins (two `code-review` skills).
- **Shadowing** (Claude Code): the same skill name in personal and project folders; say which one wins.
- **Wrapper chains**: a command skill that runs other skills (`close-month` -> `month-end-prep`). Fine; note them, do not count as duplicates.
- **Competition with built-ins**: skills that redo what the product does natively (memory, Docs/Slides/Sheets/Dashboard artifacts, PDF reading, browser use).

For each cluster, recommend ONE to keep and say why.

### C. Trigger quality
Rate each description:
- **Missing**: name only. Works mostly via slash command.
- **Vague**: no "use when" and no phrases the user would type.
- **Generic name**: `brief`, `start`, `update`, `analyze`, `customize`, `disable`, which collide with ordinary words.
- **Manual-only**: `disable-model-invocation: true`. Fine if intended; flag if the user expects it to fire on its own.
- **Good**: what it does + when, with trigger phrases.

### D. Context cost
Estimate tokens Claude carries in every conversation just to list skills: total characters of names and descriptions / 4. Report it, plus how many tokens the cut plan saves. Phrase it plainly: "Your skills take about X tokens of every conversation before you type anything."

### E. Relevance to the user
Use what is known about the user (role, work, projects) from memory, CLAUDE.md or the conversation. Flag whole plugins built for a different role. If nothing is known, ask one short question about their role, or skip this check and say so.

### F. Trigger simulation
Write 6-10 realistic requests this user would make. For each, name the skill most likely to fire and whether it is the right one. Mark **collisions** (two or more plausible winners) and **misses** (the right skill would not fire). This makes the audit evidence, not opinion.

## Step 3: Score

Start at 100 and subtract, minimum 0:
- 10 per always-fire skill
- 4 per overlap cluster (2 more if it is an exact name collision)
- 1 per skill with a missing description, up to 20
- 0.5 per vague or generic-name skill, up to 10
- 3 per collision or miss in the simulation
- 1 per 1,000 tokens of context cost above 3,000, up to 10

Grade: 90+ Excellent, 75-89 Good, 50-74 Cluttered, below 50 Overloaded. Show the score next to the score after the cut plan ("42 -> 86").

## Step 4: Deliver

Short and scannable, in this order:

1. **Skill health card**: score and grade, total skills, overlap clusters, missing descriptions, context cost, biggest problem. Keep it to 6 lines so it can be screenshotted and shared.
2. **Always-fire skills** (if any).
3. **Overlap table**: Job | Competing skills | Keep.
4. **Trigger simulation**: Request | Likely skill | Right?
5. **Weak descriptions**: grouped by Missing / Vague / Generic name / Manual-only.
6. **Cut plan**: plugins to remove, plugins to choose between, before -> after skill count, tokens saved, score after.
7. **Fix pack**: exactly how to apply it.
   - Claude app: the Plugins page, an item's three-dot menu > Disable or Remove.
   - Claude Code: `/plugin` to disable plugins (or `enabledPlugins` in settings.json); edit the frontmatter of personal or project skills.
   - Offer ready-to-paste descriptions for the user's own kept skills.

For rewritten descriptions: lead with what it does, then "Use when..." plus 3-5 phrases the user actually types, under ~250 characters. Only the user's own skills can be edited; for plugin skills, suggest the slash command or customizing the plugin.

If the list is over ~150 skills, offer the full report as a shareable page or doc and keep the reply to the health card, cut plan and top clusters.

## Rules
- Never disable, remove or edit anything yourself unless the user explicitly asks. Recommend; the user acts.
- Do not call a skill useless because you cannot see its body; judge by description and fit.
- Keep the user's own skills unless they are clear duplicates; they were added on purpose.
- Everything stays local to this conversation; do not send the skill list anywhere.
