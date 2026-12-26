# Recover the process and measure the result

## Where to look
1. **The full history**, even if you think you remember it. With Claude Code:
   - `python -X utf8 <create-skill folder>/scripts/read_session.py --list <project>`: the sessions, most recent first (usually the current one).
   - `python -X utf8 <create-skill folder>/scripts/read_session.py <session.jsonl> <draft.md>`: read part 1 (the person's words) **in full**, part 2 (failures, then what worked), and search the rest as needed.
   - A session other than the current one: only if the person designated it. Another tool: ask for an export of the conversation.
2. **The files**: sources, scripts, notes, logs, numbered backups, screenshots. Compare the first refused version with the accepted one: the gap is the know-how.

Every fact you keep carries its origin: **observed** (in the trace or a file), **inferred**, or **unknown**. Inferred is marked "to confirm", unknown becomes a question. Fill nothing in from memory.

Sources that disagree: the most recent dated decision, then the approved result, then the rest. "Done" does not mean "approved": if nothing is approved, say so and mark "to confirm".

## The process
Fill in this table with what **really** happened.

| Moment | What was done | With what (tool, script, setting, source) | What had failed before, and the cause | Sign that it is right |
|---|---|---|---|---|
| Idea | where it comes from, how it was chosen | sites, boards, questions asked | | |
| Design | references, plan, proportions, order | | | |
| Building | steps in order | commands, files, values | | |
| Checking | what was looked at or measured | views, scripts, tests | | |
| Fixes | each request from the person | | their exact words | the accepted version |

Then, for each fix: **which rule, given at the start, would have avoided it?** "Too busy", said about a 40-part model when the accepted ones have 12 to 18, becomes "12 to 18 parts". A request made twice is a sure rule. For a failure, name the **cause**, not only the repair: a cause can be recognised in a new case, a repair cannot. Unknown cause: say so.

Keep the rejected choices that a fresh AI would naturally make again, with the reason. A detour without a lesson disappears. A shortcut found late ("start with the silhouette", "start from the script of no. 1") goes first.

## The result
Measure each example in its source, with a small script: one row per example, one column per measure. By eye, constants are missed. Go through the **whole** list, adapting it to the field, and note the smallest and largest value of each line:

| Look at | Questions |
|---|---|
| Numbers, sizes | how many elements, thickness, duration, length **of each part** (title, sentence, piece, not only the whole) |
| Ratios | is A always twice B? |
| Links | does one property depend on another (colour by position, length by type)? |
| Steps and rounding | are all values multiples of 0.25, of 5? |
| Position and order | origin, symmetry, contact, orientation, sequence of the parts |
| Beginning and end | first and last element always the same? |
| Names | language, case, prefix, number |
| Allowed values | colours, materials, words, units: closed list? how many per example? |
| Crossings | two columns together: a given colour always in a given place? if X, then Y? |
| Absences | what never appears although it would be expected? |
| Variety | how many different subjects within one example (10 questions, 10 animals)? does one part repeat, contradict or give away another? |
| Style | tone, shapes, finish, comments |

| Finding | In the skill |
|---|---|
| Identical everywhere | identity ("6 out of 6"), or limit if the tool imposes it. Visible and never said by the person: ask first |
| Varies | setting: usual value, and what it follows. The range of the examples is not a ban, but leaving it shows in the check and is explained in one line |
| All but one, with no written reason | the rule alone. Tell the person about the odd one, the skill does not mention it |
| A single example | setting, "observed once". Identity only if the person said so |

For each setting, look in the sources for **what depends on it**: neighbouring parts, framing, shared scripts, weight limits. That is what breaks when you enlarge or change the shape.

Check at the end: every identity rule is true for every approved example, except where the person has since decided otherwise.

## Without finished work
1. First do **one attempt without a skill** on a real small request. What is already good has no place in the skill.
2. Three questions at most: "how do you recognise a good result?", "what annoys you when it is badly done?", "do you have an example you like?".
3. Look up what changes or is debated: today's official documentation, recognised works, local customs. Note the address and the date.
4. Put a bad and a good example side by side on the same request. Each difference becomes a rule. For a writing style, these before / after pairs are worth more than a list of banned words.
5. Show a pilot. Its accepted version becomes the example in `assets/`, and its process becomes the skill's process.
