# nail-it-again

**You nailed it once with an AI. Get a skill that nails it again.**

You spend hours with an AI until the result is exactly right. Then you open a new chat, and it knows nothing. `/create-skill` turns that work into a small file. Give it to any fresh AI, and it can do the job again, or make something new in the same style.

![Left: the original airship. Right: "make the first one a wreck, crashed on the ground, with an inside to explore".](docs/wreck.png)

*Left: the original. Right: what a fresh AI made from the skill alone when asked for a crashed wreck you can walk inside. Nobody had planned for that request.*

## How to use it

1. Finish something you like, with your AI.
2. Say: **"/create-skill make a skill to do more like this one"**
3. In any new chat, ask for what you want: *"make an ice one, but bigger and with another shape"*, *"make me 10 more, find the ideas"*.

It is mostly made for computer work: 3D models made by code, scripts, game interfaces, websites. It also works for documents, recipes or training plans. It also works with no example: it asks a few questions and looks things up first.

## Install

**Claude Code**
```
/plugin marketplace add zFusions/nail-it-again
/plugin install nail-it-again@nail-it-again
```
Installed this way, the command is `/nail-it-again:create-skill`.

**Most other AI tools**
```
npx skills add zFusions/nail-it-again
```

**By hand**: copy the folder `skills/create-skill` into `.claude/skills/` (Claude Code) or `.agents/skills/` (Codex, Gemini CLI).

The helper scripts need Python 3, nothing else.

## Why it works

- **It rereads what really happened.** After a few hours, an AI only remembers a summary. A script goes back to the full history on your computer: what you said, what failed, what fixed it. Nothing is sent anywhere. (Claude Code only. With other tools, export the chat.)
- **It measures your finished work** and finds rules you never said out loud. Then it shows you the visible ones and asks which you really want.
- **It separates style from settings.** What makes the series recognisable stays. Size, shape and theme can change. Hard limits are written down.
- **It looks things up** when it does not know, and tells the new skill when to do the same.
- **It keeps a list of ideas already used**, so a new chat does not make the same thing twice.
- **It packs what you already made.** To hand the work to someone else, the skill carries the code, the finished examples and the pictures. They only need the folder.
- **It says what to know before deciding**, instead of deciding for the next AI.
- **It tests the skill** with a request that is clearly different from the example.

## Does it really work?

We made skills from one or two finished examples, then gave each skill to a fresh AI with requests that were clearly different from the examples. The two text subjects came from a random draw, with automatic checks written before the skills.

| Subject | What we asked the fresh AI | Result |
|---|---|---|
| CSV exports (random draw) | One for a US script with 2 million rows, then 3 more of its own ideas | 26 checks out of 26 |
| Running plans (random draw) | One for a complete beginner, then 5 more of its own ideas | 37 out of 38 (two ideas shared the same goal) |
| Voxel airships (3D) | "Ice, bigger, wider, another balloon shape" | Followed, after one fix (below) |
| Voxel airships (3D) | "The first one, but a wreck with an inside to explore" | Followed, first try |

![Left: the original. Right: the ice version.](docs/ice.png)

**What failed on the way.** The first ice airship kept its brown wood, because the skill had turned a guess into a rule. The first running plans followed every rule, but one beginner plan jumped from 6 to 30 minutes of running. Both causes are now fixed in the method, and we ran both again.

**What failed in real use.** The best approved fences of a game had raised floors (craters, slabs), so the skill made it a rule. Nobody had ever asked for raised floors. Since 1.3.1, what is only *seen* in your examples is no longer taken for what you *want*. We replayed the case once: its first question was "raised patterns, or a flat floor?".

### Compared with writing-skills

[writing-skills](https://github.com/obra/superpowers) is the best other skill maker we tried. Same examples, same request, same AI for both. Checks written before the skills. A judge compared the results without knowing who made what.

| Subject | create-skill | writing-skills | Judge |
|---|---|---|---|
| 4 new air pumps for a Roblox game, from 30 finished ones (3D, by code) | 44 / 45 | 43 / 45 | ours, moderate gap |
| Treasure hunts | 89 / 91 | 90 / 91 | ours, moderate gap |
| Party quizzes (version 1.1) | 97 / 99 | 98 / 99 | ours, very close |

For the pumps, the fresh AI got the skill folder and nothing else, as on another computer.

**What went against us.** Rule scores are a tie. On the pumps, making our skill took 26 minutes, against 7. About half of that went on scripts that measured all 30 examples again and again. The method now says to measure them once, but we did not time it again. An early draft of 1.2 scored 99 / 99 on the quizzes and the judge put it last: it copied its facts from one page. We fixed that before release.

These are small tests: one skill per subject, one judge, a few tasks each. They were run with the French version of the instructions, before the last small edits. This English version is its translation, rule by rule. They do not prove it works for everything, or that it is the best. Details, other skill makers and sources: [docs/sources.md](docs/sources.md).

## Good to know

- **Good in, good out.** A skill made from ugly work gives ugly results. It warns you about flaws it can see.
- For anything visual, you are the final judge.
- The instructions are in English. It answers you, and writes your skill, in your language.
- Only install skills you trust, including this one. Read the files first.

## Something went wrong?

[Open an issue](../../issues/new/choose) with what you asked and what you got. Real failures are what makes it better. Pull requests are welcome: show one result before and after your change.

Thanks to [superpowers](https://github.com/obra/superpowers) (MIT): the idea of choosing how to write a rule from the mistake it prevents comes from there, in our own words.

---

MIT license. Made by [zFusions](https://github.com/zFusions).
