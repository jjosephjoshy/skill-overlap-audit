# Skill Overlap Audit

A Claude skill that audits every skill and plugin you have installed and tells you what to keep, merge, rewrite or remove, so the right skill triggers automatically.

Get a **skill health score (0-100)**, see how many tokens your skills cost in every conversation, and a cut plan that shows the score after cleanup. Example output:

```
Skill health: 42/100 (Overloaded) -> 86 after cleanup
231 skills · 17 overlap clusters · 98 with no description
Context cost: ~9,800 tokens per conversation (saves ~6,700)
Biggest problem: 2 "always-fire" skills crowding out the rest
```

## What it checks

- **Always-fire skills**: descriptions like "MUST use before any…" that crowd out other skills
- **Overlap clusters**: several skills doing the same job, with one recommended to keep
- **Name collisions** across plugins
- **Trigger quality**: missing, vague or too-generic descriptions
- **Competition with built-ins**: skills that redo memory, docs, slides, PDF reading, etc.
- **Relevance**: whole plugins built for a different role than yours
- **Context cost**: tokens your skill list uses before you type anything
- **Shadowing** (Claude Code): same skill name in personal and project folders
- **Trigger simulation**: realistic requests and which skill would actually fire

Modes: quick audit, full audit, and re-audit (before -> after).

It only recommends. It never disables or edits anything.

## Install

**Claude app (claude.ai / desktop):** download `skill-overlap-audit.zip` from Releases, then Plugins › Add › Upload plugin.

**Claude Code / any agent using skills.sh:**
```
npx skills add jjosephjoshy/skill-overlap-audit
```

**As a plugin marketplace (Claude Code):**
```
/plugin marketplace add jjosephjoshy/skill-overlap-audit
/plugin install skill-overlap-audit@skill-overlap-audit
```
In the Claude app: Plugins › Add › Add marketplace, and paste this repo's URL.

## How to use

### 1. Start an audit
After installing, open a new chat (or a new Claude Code session) so the skill is loaded. Then just ask in plain words, or run the slash command:

| You want | Say |
|---|---|
| The full audit (default) | "audit my skills" or `/skill-overlap-audit` |
| Only the top problems | "quick skill audit" |
| A specific problem | "why didn't my code-review skill trigger?" / "which skills overlap?" |
| To check progress after cleanup | "audit my skills again" (in the same chat, or paste your last health card) |

### 2. Answer one question (maybe)
The audit checks which plugins fit your work. If Claude doesn't know your role yet, it asks one short question, like "What kind of work do you mostly use Claude for?" Answer it, or say "skip".

### 3. Read the results
You get, in order:
1. **Skill health card**: score, grade, counts and the biggest problem
2. **Always-fire skills** that crowd out the rest
3. **Overlap table**: which skills do the same job, and which one to keep
4. **Trigger simulation**: realistic requests and which skill would actually fire
5. **Weak descriptions**: skills that will rarely trigger on their own
6. **Cut plan**: what to remove, skills and tokens saved, and the score after
7. **Fix pack**: exact steps to apply it

### 4. Apply the fixes yourself
The skill never changes anything on its own.
- **Claude app:** Plugins page › the plugin's ⋯ menu › Disable (keeps it) or Remove.
- **Claude Code:** `/plugin` to disable plugins; edit `description:` in your own `SKILL.md` files.
- **Better descriptions:** say "rewrite the descriptions for the skills I'm keeping" and paste the results into your skills.

### 5. Re-audit
Start a new chat (so the changes load) and say "audit my skills again". Paste your previous health card to see before → after.

### Tips
- Run it in a **fresh chat**. A long chat can hide which skills are loaded.
- Share your health card: it's six lines, made for a screenshot.
- In Claude Code, run it from a project folder to include that project's skills too.

## FAQ

**Does it send my skill list anywhere?** No. It only reads what Claude can already see in your session (and, in Claude Code, your local skill folders).

**Will it delete or disable anything?** No. It only recommends. You apply the changes.

**Why is my score low even though everything works?** Clutter doesn't break skills; it makes Claude pick the wrong one or none, and it costs tokens in every conversation. The score measures that risk.

**Can it edit plugin skills?** No. Plugin skills belong to the plugin. It suggests using the slash command, or customizing the plugin.

## License

MIT
