# learn-skill

A Claude Code skill that turns something you saved (a reel, video, article or your own notes) into a skill, or improves a skill you already have.

## Example

An illustration, not a recorded session.

```text
You: /learn How to say no politely:
     say no first, give one short reason, offer something else.

Claude: What it teaches: 3 steps.
What you have now: nothing yet.
What I suggest: a new skill, say-no-politely.
(the text of the new skill, and where it goes)
Should I save this?
```

## What it does

- Takes typed steps, a transcript, a file or a link to one source.
- Writes down the steps the source teaches, in plain words.
- Checks the skills you already have.
- Suggests a new skill, a change to one of yours, or nothing.
- Saves only after you say yes, and does not overwrite a skill without your agreement.

## Install

### Option 1: ask Claude Code

Paste this into Claude Code:

```text
Install the learn skill for me.

1. Fetch https://raw.githubusercontent.com/ikeawesom/learn-skill/main/skills/learn/SKILL.md exactly as it is, and show me what it says.
2. If I already have a skill called learn, stop and tell me. Don't overwrite it.
3. Wait for my OK, then save it as ~/.claude/skills/learn/SKILL.md
```

### Option 2: by hand

macOS or Linux:

```bash
git clone https://github.com/ikeawesom/learn-skill.git
mkdir -p ~/.claude/skills
if [ -e ~/.claude/skills/learn ]; then echo "learn already exists - nothing copied"; else cp -R learn-skill/skills/learn ~/.claude/skills/learn; fi
```

Windows PowerShell:

```powershell
git clone https://github.com/ikeawesom/learn-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
if (Test-Path "$HOME\.claude\skills\learn") { "learn already exists - nothing copied" } else { Copy-Item -Recurse learn-skill\skills\learn "$HOME\.claude\skills\learn" }
```

Then start a new Claude Code session.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both.

## Use

Type `/learn`, then paste the steps, a transcript, a file or a link.

## Update

Paste this into Claude Code:

```text
Fetch https://raw.githubusercontent.com/ikeawesom/learn-skill/main/skills/learn/SKILL.md and show me how it differs from my ~/.claude/skills/learn/SKILL.md. Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `learn-skill` folder, move your old `~/.claude/skills/learn` folder somewhere outside `~/.claude/skills` as a backup, then run the copy command again.

## Uninstall

Delete the folder `~/.claude/skills/learn`.

## Works with

Claude Code. Watching videos needs a separate video skill, not included. One option is watch, from [claude-video](https://github.com/bradautomates/claude-video) by bradautomates (open source, MIT licence). Without one, type the steps or paste a transcript.

## Limits

- One source at a time.
- A reel can be wrong. Check anything about health, money or the law somewhere else.
- Try the new skill on one real situation before you rely on it.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Credit

The optional video skill, watch, is by bradautomates, not by me. Keep the name of whoever taught you the steps, and credit them if you share their idea.

Made by Ike Lim - ikelim.dev
