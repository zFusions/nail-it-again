# Sources and tests (checked on 25 and 26 December 2026)

A document of the repository, outside the skill: the AI never loads it. Tests to replay: `evals.json`. Most studies are preprints: trends, not guarantees.

**All the tests below were run with the French version of the instructions.** The English version is its translation, rule by rule. It was tried twice, on the same request in French: the first skill came out in French but without its accents, a line was added, and the second one had them.

## Official
- Open format: https://agentskills.io/specification (name 64 characters, description 1024, one level of references)
- Writing and testing: https://agentskills.io/skill-creation/best-practices, `/optimizing-descriptions`, `/evaluating-skills`, `/using-scripts`
- Claude Code: https://code.claude.com/docs/en/skills (company, then personal, then project; description + `when_to_use` cut at 1536 characters; list limited to about 1% of the context; first 5,000 tokens kept after compaction)
- Anthropic best practices: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices (500 lines is advice, at least 3 evaluations)
- Plugin tests with and without the skill: https://code.claude.com/docs/en/plugin-evals (`claude plugin eval`, needs a `plugin.json`)
- Anthropic's full guide (PDF): https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf (succeed at a hard task first, extract the method afterwards)
- Experience of the Claude Code team: https://claude.dev/blog/lessons-from-building-claude-code-how-we-use-skills/ (real pitfalls are the most useful part; give goals and limits rather than each move; checking skills pay off most)
- OpenAI: https://developers.openai.com/blog/eval-skills.md and https://learn.chatgpt.com/docs/build-skills.md (Codex now shows only the name and location by default)
- Google: https://geminicli.com/docs/cli/creating-skills.md (`.agents/skills` accepted)

Six fields are recognised everywhere: `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`. The others belong to one tool.
House rules, not official: description of 150 to 600 characters, 60 to 150 lines, a single neighbour in "Not for".

## Measured by others
| Finding | Source |
|---|---|
| Handing over through successive small notes loses 19 to 48% of the gain. Authors can only name a fifth to a third of what is missing. Writing from the whole history closes 44 to 83% of the gap (two best models). Changing only the instruction does not help | https://arxiv.org/abs/2611.18642 |
| A skill written without the traces: close to "no skill" (26.2 against 27.7) | https://arxiv.org/abs/2603.25158 |
| Summarising a process removes branches, fallbacks, agreements and ways back | https://arxiv.org/abs/2606.06893 |
| Gains peak at the 2nd round of correction, then drop | https://arxiv.org/abs/2607.25560 |
| Careful skills: 33.9 to 50.5% success. Compact or standard: +19 to +21.5 points; exhaustive: +0.7 (5 tasks only) | https://arxiv.org/html/2602.12670 |
| Skills generated without testing, three studies that disagree: -8 to -11.5 points on 3 configurations; 10.2 to 30.4%; gain in 75% of cases and loss in 25% | 2602.12670, https://arxiv.org/html/2604.20087, https://arxiv.org/html/2605.23899 |
| An AI judge that reads two skills picks the better one in 46% of cases: chance | 2605.23899 |
| Static score and real gain: no correlation over 62 skills | https://arxiv.org/html/2608.20614 |
| Correcting itself in a loop makes it drift, outside feedback makes it improve | 2604.20087 |
| A correction kept only if the score rises on held-out cases | https://arxiv.org/html/2605.23904 |
| 3D skill drawn from rebuilding existing models: +8.4 and +3.1 points over 30 cases | https://arxiv.org/html/2612.11310 |
| 3D: measures per part, error 1.50 to 0.99; 10 objects, 1 model | https://arxiv.org/html/2609.06535v2 |
| AI judge against human on Blender work: 77 to 83% agreement, 56 to 69% if the results are close | https://arxiv.org/html/2610.23986 |
| Rewriting the borders between skills: +12.8 points of routing, with 150 skills | https://arxiv.org/html/2605.16508 |
| Public skills with a critical flaw: 13.4% | https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/ |
| Pitfalls to avoid are the only part of a skill with a steady effect | https://arxiv.org/pdf/2608.23067 |
| A skill can cause failures; too much checking is the first cause of slowness | https://arxiv.org/pdf/2608.11888 |
| 26 good practices and common flaws | https://arxiv.org/pdf/2607.01456 |
| Vague words about length fail, numbers work | https://arxiv.org/pdf/2602.00092 |
| Style as reusable code, separate from the content | https://arxiv.org/pdf/2611.38908 |
| Ideas fall back into the same category: list several at once | https://arxiv.org/pdf/2612.27661 |
| Short titles and ordinary people give more variety | https://arxiv.org/pdf/2602.20408v1 |
| Asking for the probability of each idea increases diversity | https://arxiv.org/html/2510.01171v2 |
| The more instructions, the less they are followed | https://arxiv.org/abs/2507.11538 |
| Choose the form of a rule from the mistake to avoid | https://github.com/obra/superpowers (writing-skills, MIT) |

These studies use test worlds or short tasks: none tests real work lasting several hours.

## Other skill makers
Anthropic's skill-creator (tests with and without the skill, description loop), superpowers writing-skills (failure observed first, form adapted to the failure), agent-skill-creator (the files provided serve as specifications). Also read: the skill-creators of OpenAI and Google, writing-for-agents (mattpocock), agent-skills (addyosmani), taste-skill, impeccable. None of those we read really covers 3D or extracting constants from finished examples.

## Tests of this skill

### First versions
A skill is created, then a small fresh model does two new tasks with that skill alone, graded by script (15 or 16 criteria). In brackets, the number of tasks.

| Case | No skill | First version | Anthropic's skill-creator | create-skill |
|---|---|---|---|---|
| 3D models, from a folder of notes | 13% | 87% (4) | 87% (6) | 98% (4), then 94% (2) after slimming down |
| 3D models, from the history of a simulated session of which the AI only kept an incomplete summary | not measured | not measured | not measured | 97% (4) |
| Family recipes | not measured | 100% (2) | 100% (2) | 94% (2), before slimming down |
| Photo digitisation | not measured | 93% (2) | 93% (2) | 97% (2), before slimming down |

One skill created per row and per version, very few attempts: the lead is not proven. The 3D case was used to tune the skill, and the last changes that came out of these tests were not measured again. Also a real test: a new voxel airship, built by a fresh AI from a single finished model. Built and accepted by the check, not tested in the game.

### Version 1.0: adaptation
Subjects drawn at random, graders written before the skills. Two requests per skill to a fresh AI: one very different from the example, then "make several, find the ideas". No control (no attempt without a skill).

| Subject | Request | Result |
|---|---|---|
| CSV exports | for a US script, 2 million rows; then 3 ideas | 26 criteria out of 26 |
| Running plans, 1st skill | half marathon in 12 weeks without Sundays after a sprain; then 3 ideas | 32 out of 32, but on reading, one plan in 4 missed its goal (6 then 30 minutes in a row). Hence the rule "the goal first" |
| Running plans, 2nd skill (rule added) | a complete beginner, duration to be found; then 5 ideas | 37 out of 38, correct build-up to the goal; two of the five ideas had the same goal |
| Voxel airships | ice, bigger, another balloon shape | 1st attempt: only the balloon became ice, because of a rule of taste invented in the skill ("wood stays brown"). Rule fixed, same phrase, new AI: all ice, new shape |
| Voxel airships | wreck on the ground with an inside to explore (not planned by the skill) | everything rethought, same style; not tested in the game |

Automatic triggering was simulated on an older description (60 out of 60), not on this one. The running grader was fixed once afterwards: it did not read minutes and wrongly refused 3 criteria.

### Version 1.1: comparison and repeats
Subject drawn at random (party quizzes), grader written before the skills. Three skill makers get the same phrase and the same material (same model), then a small fresh AI works with each skill: a shorter quiz for children and 4 quizzes on free themes, then, in another conversation, 4 more. Blind reading by a single judge.

| Way of working | Rules followed | Certain factual errors (judge) | Judge's rank |
|---|---|---|---|
| create-skill 1.1 (before the two changes below) | 97 out of 99 | 2 | 1st |
| writing-skills (superpowers) | 98 out of 99 | 4 | 2nd, small gap |
| skill-creator (Anthropic) | 92 out of 99 | 5 | 3rd, moderate gap |
| no skill | 76 out of 99 | 9 | 4th, clear gap |

Read it as a tie with writing-skills. One subject, one skill per maker, one judge. The makers had no helper agents: skill-creator and writing-skills plan for them, so the result is less favourable to them. The arm without a skill did not have the person's notes. No arm repeated a theme, so the register of ideas showed no measured advantage over 8 themes.

Grader fixed afterwards: it ignored a quiz whose name began with "idees", and three faults and three duplicates were false alarms. The first attempt of the arm without a skill was discarded: the instruction let it believe that it could not read the examples.

Two flaws found in create-skill, hence two rules: repeated details (the same person in two questions of the same quiz), and an Internet check that was requested but almost always skipped (4 facts over 8 quizzes). After the rules, 4 more quizzes in a fresh conversation: 23 checks noted, 4 new themes, one detail still repeated. A theme that was too much like school led to the last change (the reason for a refusal applies to the whole family), not measured again. Both rules were copied by hand into the test skill, not produced by a new creation.

### Version 1.2: against writing-skills
Same material, same request, same model, grader written before the skills, one blind judge per subject. Measured on an almost final version: the "Write it this way" table, measuring the examples only once and the "Also fixed" report came afterwards.

| Subject | create-skill | writing-skills | Judge |
|---|---|---|---|
| Voxel pumps for Roblox: 30 finished ones and their code, then 4 new ones by an AI that only has the skill folder | 44 out of 45 | 43 out of 45 | create-skill, moderate gap: Epic clearly, Rare and Legendary narrowly; Common lost narrowly |
| Treasure hunts | 89 out of 91 | 90 out of 91 | create-skill, moderate gap; dangerous hiding places on both sides, hence the limit written as a question |

Time for the pumps: creation 26 min against 7, then 10 min against 8 to build them. Of those 26 min, about 13 went on scripts that measured the 30 examples again, and 9 on the test. Rule added, time not measured again. Nothing was tried in Roblox Studio.

**A step back, found and fixed.** A first draft of 1.2 got 99 out of 99 on the quizzes, and the judge put it last: 7 factual errors, 7 quizzes out of 8 too narrow. It asked for one source per fact, so the AI searched first and copied one page. Hence "invent first, check afterwards". A rule score does not tell the quality.

**An idea tested, not kept as it was.** A "think ahead" section (predicting what the person would find out too late), on a Roblox advent calendar, with a grid of 10 oversights. Medium model: 10 with, 10 without. Small model: 7 with, 9 without. One attempt per cell. Only the report split into "Also fixed" and "To decide" was useful: it stayed.

## Open points
- No study found on skills for Roblox or for art direction.
- Whether to explain the reason for each rule: sources disagree. Our choice: a short reason, if it helps to decide.
