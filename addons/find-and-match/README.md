Русский: [README.ru.md](README.ru.md)

# Add-on: find and match candidates

Three skills for Claude Code. The skills themselves are written in Russian, like the starter pack skills. This is an add-on to the AI OS Starter Pack. The skills use its working folder, knowledge files and contact table. First install the starter pack and do its steps 1 to 3.

## Skills

| Skill | What it does for you |
|---|---|
| `collect-candidates` | Collects places, channels, authors or companies into one table from your file, your links or a service that you connect with your key. It scores every row from 1 to 5 by your rules |
| `find-people` | Finds people who write about what you help with. It reads exports of your chats and forums, comments and reviews. It shows who, where, a quote, a link and a score |
| `match-pairs` | Matches two lists into pairs by your rules, for example suppliers and buyers. It gives one idea for each strong pair |

No skill sends anything by itself. It prepares a list. You decide and you write.

## How to add

1. Open your working folder from the starter pack.
2. Copy the three folders from `skills/` of this add-on into `.claude/skills/` of the working folder. The result must look like this: `.claude/skills/collect-candidates/SKILL.md`, and the same for each of the three skills.
3. If Claude does not see the skills, close Claude Code. Then open it again in the same folder.

Or write to Claude in Russian or English: "Copy the three skills from the add-on folder into .claude/skills/". Claude shows the folder it found and asks if it is the right one.

## The order to run

1. `collect-candidates` or `find-people`: collect candidates. The first one is for places, companies and authors. The second one is for people from chats, forums, comments and reviews.
2. `match-pairs`: use it if you need to match two ready lists into pairs.
3. Then use the starter pack skills. `lead-research` makes cards for the rows you choose. `first-message` writes the first message. `follow-up-list` tells you whom to write to today.

Candidate tables are in `outreach/candidates/`. Your files to read are in `research/sources/`. The skills create these folders by themselves.

Rights: see [LICENSE.md](../../LICENSE.md).
