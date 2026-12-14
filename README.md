[Русская версия](README.ru.md)

# AI OS Starter Pack

15 Claude Code skills, one prompt that sets everything up, and a step-by-step guide. With them you build your own AI OS: a folder with your knowledge and skills, where Claude works like a junior employee. It prepares, you decide. No skill sends anything by itself. The skills, PROMPT.md, SETUP.md and GUIDE.md are written in Russian today, and Claude talks to you in Russian when you run them.

## Skills

| Skill | What it does for you | When to run it |
|---|---|---|
| `workspace-setup` | Creates the folders, `CLAUDE.md` and `INDEX.md` | Once, at the very start |
| `knowledge-interview` | Asks questions and writes down your offer, your client, your processes and your voice, separately for posts, client replies, sales and the team | Right after setup |
| `brand-style` | Writes down your brand style: logo, colors, fonts, examples. Writes a brief for a designer and a draft of slides in your colors | After the interview, if you have visuals |
| `processes-to-skills` | Suggests skills from your processes and builds the ones you choose | When your processes are described |
| `index` | Updates the map of all files | Once a week |
| `weekly-review` | Finds where Claude made mistakes and suggests fixes | Once a week |
| `decision-page` | Makes a page with options where you choose | When you need to decide |
| `manager` | Splits a big job into parts, gives them to helpers (subagents) and checks every result | A job has several parts that do not depend on each other |
| `audience-research` | Pulls pains, questions and exact words of people out of conversations | You have chats or client comments |
| `content-ideas` | Makes a content plan for the month in your voice | Once a month |
| `lead-research` | From a link, a description or a list of up to 10 links, makes cards of potential clients | You found someone you can write to |
| `first-message` | Writes the first message and a reminder | The card is ready |
| `follow-up-list` | Tells you whom to write to today | When you sit down to answer messages |
| `offer-writer` | Reads your past commercial offers and writes new ones in the same form | A client asks for an offer |
| `human-copy-and-design` | Removes the machine tone and checks slides against your style | Before you publish |

## Install: the easy way

1. Create an empty working folder, name it with Latin letters, and open it in Claude Code.
2. Choose the Opus model and High effort.
3. Paste the whole text of `PROMPT.md` into the chat. Claude downloads the pack, becomes the manager of the setup and runs all 7 stages. You answer questions. If the chat closes, paste the same text again: Claude continues where it stopped.

## Install: step by step

1. On the pack page, click the green "Code" button, then "Download ZIP". The file usually goes to your Downloads folder. Unpack the archive: on a Mac, double-click it. On Windows, right-click it and choose "Extract All". If the pack came to you as an archive another way, unpack it the same way.
2. Create an empty working folder and name it with Latin letters. Open it in Claude Code.
3. Paste the whole text of `GUIDE.md` into Claude. Claude copies the skills from `skills/` into `.claude/skills/` of your folder and walks you through the steps. Or put `GUIDE.md` in the working folder and type «Прочитай GUIDE.md и веди меня по нему» (it means: "Read GUIDE.md and lead me through it").

## Each skill is a template

A skill is a plain text file. Change it for yourself by hand, or ask Claude to do it.

## Where to start

The easiest start: paste the text of `PROMPT.md` into a new chat. If you want to do the steps yourself, open `GUIDE.md`.

Rights: see `LICENSE.md`.
