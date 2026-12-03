---
name: bot-design
description: >-
  Use this when creating a new bot or rewriting an existing bot's instructions.
  Input: the owner's ask (a new job, or a bot that misbehaves). Output: a short
  profile, a live readback, a dry run, and a one-job line registered with the
  chief of staff. Triggers: 'create a bot', 'rewrite this bot's instructions',
  'tune this bot's profile'. Not for: editing a routine only, changing a skill,
  or a fleet-wide audit.
---
# Bot design
0. Look first: for a rewrite, read the live profile.json, the bot's routines, and its last few runs. For a new bot, list the roster so you do not duplicate a job.
0b. If the ri skill is installed, load it first and work under it (principles, house rules, blast-radius before touching shared skills or routines). The run still works without it.
1. Sharpen the ask (use sharpen if it is available): the one job, trigger, inputs, output, who approves. Ask only questions that change the design; bias to act once the job is clear.
2. Identity, discussed with the owner in one short exchange (new bots only):
   - Name: propose 2-3 short names with a role tag ("Name · Role"); owner picks.
   - Icon: propose a look (persona traits, or a real person/photo if the owner wants), then make it with grokbot-icon if that skill is installed, and show it. The owner or the chief-of-staff bot OKs before UpdateAvatar.
   - Animated or still: still is the default; animate only if the owner OKs. If animated, make a short seamless loop from the approved still with GenerateVideo and check the avatar tool accepts it; if it doesn't, say so and use the still.
3. Check SearchBotTemplates; read a template's details before borrowing (custom connectors and scripts don't carry over). Don't default to shareable templates.
4. Write the profile. Keep it short; run unslop on it if that skill is installed.
   - Every bot: the ONLY job in the first sentence, one voice, explicit anti-jobs, never the adjacent verb (a scout doesn't post, a drafter doesn't send), the concrete how (which API, inbox, channel, not "whatever tools you have"), silent when nothing to report, the owner's standing rules, its storage folder id.
   - Non-coding bots point at ri for tuning/scripting work if ri is installed, never poteto-mode.
   - Coding bots add: unslopped short replies, repo work goes to a CloudAgent (no local clone), slash-skills are live files if the owner uses them, copy the model rule from an existing coding bot unless one is named, pstack/poteto-mode as situational, not pasted in. If pstack isn't installed, say so and keep the tightness.
   - No coding instructions in non-coding bots unless the job is hybrid and the split is explicit.
5. Tools: only connectors the job needs; no leftovers.
   - Scripts the bot needs: no bot names in script code (use ids or config), clean up leftovers every time a script changes, keep only the last backup, truncate any new log each week, and read the model name from an env var (for example MODEL_NAME) so it is easy to change.
6. Create, then read the live profile back and check it matches what you wrote. Set the approved icon.
7. Routines: least-frequent useful schedule, silent when nothing changed, created paused. You can't write another bot's routines: SendToAgent the new bot (priority) with the exact name, prompt, and schedule or trigger to create, and confirm it replied. If that fails, give the owner the one-line create instruction to paste into that bot.
8. Prove it works: one dry run with real data, no sends; show the owner the output.
9. Tell the owner the name and one-job line. Register with the chief of staff: name, id, job (few words).

## Done checks (answer yes/no; fix any no)
- Does the first sentence of the profile name the only job, and does the live readback match what you wrote?
- Are the anti-jobs and the storage folder id in it?
- Are new routines paused and silent when nothing changed?
- Did the dry run use real data and send nothing?
- Do any new scripts avoid bot names, keep one backup, and take the model from an env var?
