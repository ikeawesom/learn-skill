# learn-skill

An AI skill that turns something you saved (a reel, video, article or your own notes) into a skill, or improves a skill you already have.

## Example

An illustration, not a recorded session.

```text
You: /learn How to say no politely:
     say no first, give one short reason, offer something else.

AI: What it teaches: 3 steps.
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

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the learn skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/learn-skill/main/skills/learn/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called learn, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as learn/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/learn-skill.git
mkdir -p "$skills"
if [ -e "$skills/learn" ]; then echo "learn already exists - nothing copied"; else cp -R learn-skill/skills/learn "$skills/learn"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/learn-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\learn") { "learn already exists - nothing copied" } else { Copy-Item -Recurse learn-skill\skills\learn "$skills\learn" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/learn/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. In a chat window it cannot check the skills you have or save files. It can still write down the steps and the text of a new skill, which you save yourself.

learn is a separate skill. It is not part of the [Core pack](https://github.com/ikeawesom/core-pack).

## Use

Run it, then paste the steps, a transcript, a file or a link.

| Tool | How to run it |
|---|---|
| Claude Code | `/learn` |
| Codex | `$learn`, or pick it from `/skills` |
| Cursor | type `/`, then pick `learn` |
| Antigravity CLI | `/learn` |
| Gemini CLI | ask for the learn skill by name |

It saves to the skills folder of the tool you are using.

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/learn-skill/main/skills/learn/SKILL.md and show me how it differs from my installed learn skill (Claude Code: ~/.claude/skills/learn/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/learn/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `learn-skill` folder, move your old `learn` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `learn` from your skills folder (`~/.claude/skills/learn` or `~/.agents/skills/learn`).

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| Any chatbot (pasted text) | Partly - cannot check your skills or save files. Not tested yet |

Watching videos needs a separate video skill, not included. One option is watch, from [claude-video](https://github.com/bradautomates/claude-video) by bradautomates (open source, MIT licence). Without one, type the steps or paste a transcript.

## Limits

- One source at a time.
- A reel can be wrong. Check anything about health, money or the law somewhere else.
- Try the new skill on one real situation before you rely on it.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Credit

The optional video skill, watch, is by bradautomates, not by me. Keep the name of whoever taught you the steps, and credit them if you share their idea.

Made by Ike Lim - ikelim.dev
