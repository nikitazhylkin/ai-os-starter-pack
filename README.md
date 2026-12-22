[Русская версия](README.ru.md)

# AI OS Starter Pack

15 Claude Code skills and one message that sets everything up. With them you build your own AI OS: a folder with your knowledge and skills, where Claude works like a junior employee. It prepares, you decide. No skill sends anything by itself. The skills, PROMPT.md, SETUP.md and GUIDE.md are written in Russian today, and Claude talks to you in Russian when you run them.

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

## Optional add-on: find and match

Three more skills collect candidates into one table, find people who write about your topic in chats, comments and reviews, and match two lists into pairs. They are not part of the 15. See [addons/find-and-match/](addons/find-and-match/).

## Install

1. Download the Claude desktop app at https://claude.com/download, install it and sign in. The Code tab needs a paid plan, Pro or higher.
2. Create an empty folder and name it with Latin letters. Open it in the Code tab: choose this folder when you start a new session.
3. Choose the Opus model and High effort.
4. Paste the whole text of `PROMPT.md` into the chat and send it. Claude downloads the pack, becomes the manager of the setup and runs all 7 stages.
5. Answer the questions. If the chat closes, open a new chat in the same folder and paste the same text again. Claude continues where it stopped.

If you already work in Claude Code and have your own folder with `CLAUDE.md` and skills, you do not need a new folder. Ask Claude in your folder to analyse your setup and compare it with the pack. It follows `SETUP-ANALYSIS.md`: it shows what you already have, gives recommendations and changes nothing without your yes.

`GUIDE.md` is a reference file. The setup reads it by itself, so you do not need to open it.

## Each skill is a template

A skill is a plain text file. Change it for yourself by hand, or ask Claude to do it.

Rights: see `LICENSE.md`.
