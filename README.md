# Ham Club Agenda Skill for Claude Code

Generate a professional, print-ready monthly meeting agenda for any amateur radio club — right from Claude Code. One command, and you get a polished PDF and/or a Google Docs-ready file with your club's logo, colors, officer list, and agenda items.

---

## What It Looks Like

The agenda is formatted with:
- Your club logo and name in the header
- A full officer roster table
- Numbered agenda sections with colored banners
- Old and New Business as bullet lists
- A footer with the next meeting date

Output options:
- **PDF** — ready to print or email
- **DOCX** — upload to Google Drive, right-click → Open with Google Docs

---

## What You Need First

This skill runs inside **Claude Code** — Anthropic's AI assistant for your terminal. It's free to get started. If you've never used it before, follow these steps.

---

### Step 1 — Create a Free Anthropic Account

Go to [claude.ai](https://claude.ai) and sign up for a free account. You'll use this to log in to Claude Code.

---

### Step 2 — Install Claude Code

Open your terminal and run the command for your system:

**macOS**

Press `Command + Space`, type "Terminal", hit Enter. Then run:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

*Already use Homebrew? You can also run `brew install --cask claude-code`*

**Linux**

Open a terminal and run:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows**

Press `Windows + X`, choose "Terminal" or "PowerShell", then run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

*Already use WinGet? You can also run `winget install Anthropic.ClaudeCode`*

After it finishes, launch Claude Code by typing:

```bash
claude
```

It will open in your terminal and ask you to log in with the Anthropic account you just created.

---

### Step 3 — Install the Skill

Claude Code supports custom commands called "slash commands." This skill is one of them. To install it, run these two commands in your terminal:

**macOS / Linux**

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/club-agenda.md \
  https://raw.githubusercontent.com/campbell-r-e/ham-club-agenda-skill/main/club-agenda.md
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/campbell-r-e/ham-club-agenda-skill/main/club-agenda.md" `
  -OutFile "$env:USERPROFILE\.claude\commands\club-agenda.md"
```

That's it — no other installation needed.

---

## Using the Skill

### First Time — Club Setup Wizard

The very first time you run the skill, Claude will walk you through a one-time setup to save your club's information. You'll answer questions about your club name, callsign, website, logo, colors, officers, and standing agenda items.

**To start, open Claude Code and type:**

```
/club-agenda
```

Claude will greet you and ask questions one at a time. Here's a preview of what to expect:

```
Welcome! It looks like this is your first time using /club-agenda. I'll ask you
a few questions to set up your club's profile — you only have to do this once.

What is your club's full name?
> Muncie Area Amateur Radio Club

What is your club callsign?
> WB9HXG

What is your club website?
> wb9hxg.net

...and so on
```

After the wizard finishes, your club config is saved to `~/.claude/ham_club_config.yaml`. You won't have to enter this again.

---

### Every Month After That

Just type `/club-agenda` and Claude will load your club info automatically. It will only ask you the meeting-specific questions:

- What's the meeting date?
- What's the next meeting date?
- Any changes to Old or New Business this month?
- Any special presentation or Show and Tell?
- PDF, DOCX, or both?

Then it generates your agenda files and tells you where they're saved (usually your `Downloads` folder).

---

## Updating Your Club Config

If your officers change, you move to a new website, or you want to adjust your standing agenda items — just tell Claude:

```
/club-agenda reconfigure
```

This restarts the setup wizard so you can update anything.

---

## Customizing Without the Wizard

If you're comfortable editing YAML files, you can also edit your config directly:

```bash
open ~/.claude/ham_club_config.yaml        # Mac (opens in TextEdit)
nano ~/.claude/ham_club_config.yaml        # Linux (terminal text editor)
```
```powershell
notepad "$env:USERPROFILE\.claude\ham_club_config.yaml"   # Windows
```

See [`ham_club_config.example.yaml`](ham_club_config.example.yaml) in this repo for a fully commented example showing every available option.

---

## Tips

- **Google Docs:** Download the `.docx` file, upload it to Google Drive, then right-click → *Open with Google Docs*. It converts cleanly.
- **Officer list from a website:** If your club has a public "About" or "Officers" page, Claude can pull names and callsigns from it automatically — no manual entry needed.
- **Colors:** Any hex color works for the primary and accent colors. Navy `#1B2A4A` and gold `#C8A130` are the defaults, but use your club's actual colors.
- **Logo:** Any direct image URL works (PNG or JPG). If your logo is on your club website, right-click the image and copy the image address.

---

## Troubleshooting

**`/club-agenda` doesn't appear as a command**
Make sure the file is in `~/.claude/commands/` (not a subfolder), and restart Claude Code.

**Python errors during generation**
The skill sets up its own Python environment in `/tmp/docx_venv`. If something goes wrong, try deleting that folder and running `/club-agenda` again:
```bash
rm -rf /tmp/docx_venv
```

**Officer scraping didn't work**
Some club websites block automated access. If that happens, Claude will ask you to enter officers manually instead.

---

## About This Project

Built by [KD9GEK](https://github.com/campbell-r-e) for the [Muncie Area Amateur Radio Club (WB9HXG)](http://wb9hxg.net), and shared for any ham radio club to use.

Contributions and improvements welcome — open an issue or pull request.

73 de KD9GEK
