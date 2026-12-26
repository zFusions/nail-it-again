# Repair or improve a skill

First copy the old version outside `.claude/skills`: it serves as a reference and a way back.

## It does not trigger
Look in this order, stop at the first cause found, then replay the person's exact phrase, before and after:
1. **Place**: `.claude/skills/<name>/SKILL.md` in the open project, or `~/.claude/skills/<name>/SKILL.md`. No extra folder after unzipping (`<name>/<name>/SKILL.md`). File named exactly `SKILL.md`.
2. **Header**: run `scripts/check_skill.py`. A badly protected colon or apostrophe loses the whole description, without a message.
3. **Setting**: `disable-model-invocation: true` forbids triggering on its own; `paths` limits it to certain files; `skillOverrides` in the settings can turn it off.
4. **Duplicate**: a personal skill with the same name comes before the project's one.
5. **Cut list**: with many skills, descriptions are shortened or removed. Look at how this one appears in the session. Put the deliverable at the beginning, turn off useless skills.
6. **Words**: the person's phrase looks like nothing in the description. Add their words, not learned synonyms.
7. **Neighbour**: another skill catches the phrase. Make both descriptions more precise, or merge.

If it opens too often: narrow the deliverable, add a "Not for".

Some tools show only the name: it must be enough to guess the use.

## It triggers but gives a bad result
1. Start from the failed result and the exact remark. No failed example: ask for one, or provoke it with a test.
2. Find the cause: rule missing, rule present but not read (too low, in a reference never opened), vague rule, two rules that contradict each other, wrong rule (often: seen in an example, never wanted).
3. Fix the faulty rule instead of adding one next to it. Missing rule: take it from the original trace with `extract.md`, not from the current skill or from memory. A summary of a summary loses something each time.
4. Replay the failed case **and** a case that worked. Compare the two versions without telling the judging agent which one is new. If they are equal, keep the old one.

## Everything looks alike, or it refuses a legitimate request
The skill describes one specimen instead of a way of doing. Go through each rule and give it its status (identity, setting, limit: step 3 of `create-skill`). Write the building principle next to the dimensions, what follows when a setting changes, and "Adapting to the request" from the template. Remove from the check any refusal that is about a setting. Replay with a very different request **and** a close one.

## It is too long or badly followed
An overloaded skill is followed less well. Remove in this order: what the AI does well without the skill, repetitions, surplus examples, history. Never remove a measured value or a refusal from the person. Move the rest to `references/`.
