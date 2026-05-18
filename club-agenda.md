# Ham Club Monthly Meeting Agenda Generator

Generate a formatted agenda for any amateur radio club monthly meeting.
Output formats supported: **PDF** (print-ready) and **DOCX** (for Google Docs upload).
If the user doesn't specify a format, ask which they want — or generate both.

---

## Step 0 — Load or Create Club Config

Check if `~/.claude/ham_club_config.yaml` exists.

### If it does NOT exist → First-Time Setup Wizard

Tell the user warmly:
> "Welcome! It looks like this is your first time using `/club-agenda`. I'll ask you a few questions to set up your club's profile — you only have to do this once."

Ask the following questions **one at a time**, waiting for the answer before moving on:

1. **Club full name** — e.g., "Muncie Area Amateur Radio Club"
2. **Club callsign** — e.g., "WB9HXG"
3. **Club website** — e.g., "wb9hxg.net"
4. **Logo** — Paste a direct URL to your club logo image, or press Enter to skip
5. **Primary color** — Main background color for section headers (e.g., navy `#1B2A4A`). Press Enter for navy default.
6. **Accent color** — Accent color for rules and highlights (e.g., gold `#C8A130`). Press Enter for gold default.
7. **Officer list source** — Type `url` to scrape from a webpage, or `manual` to enter names now
   - If `url`: ask for the URL
   - If `manual`: collect officers one at a time (position → name → callsign), repeat until user types "done"
8. **Officer report order** — Which positions give verbal reports each meeting? (e.g., Treasurer, Trustee, President) — enter one at a time, blank to finish
9. **Committees** — Enter each committee name and its members, one committee at a time. Blank to finish.
10. **Standing announcements** — Enter each announcement one at a time. You can use `{callsign}` and `{website}` as placeholders. Blank to finish.
11. **Default Old Business items** — Items to carry over to every agenda. Blank to finish.
12. **Default New Business items** — Items to include every month. Blank to finish.

Save the config to `~/.claude/ham_club_config.yaml` in this format:

```yaml
club:
  name: "Muncie Area Amateur Radio Club"
  callsign: "WB9HXG"
  website: "wb9hxg.net"
  logo_url: "https://example.com/logo.png"
  colors:
    primary: "#1B2A4A"
    secondary: "#C8A130"

officers:
  source: "url"         # "url" or "manual"
  url: "https://..."    # only if source is url
  list:                 # only if source is manual
    - position: "President"
      name: "Jane Smith"
      callsign: "W9XYZ"

officer_reports:
  - "Treasurer"
  - "Trustee"
  - "President"

committees:
  - name: "Technical Committee"
    members: ["Gary W9ABC", "Jim K9DEF"]
  - name: "Activity Committee"
    members: ["Hunter KD9XYZ", "Robert W9GHI"]

announcements:
  - "Sunday night net on {callsign} repeater — 9:00 PM"
  - "contestcalendar.com — upcoming contests"
  - "{website} — club calendar & local net list"

defaults:
  old_business:
    - "Field Day Site"
    - "Repeater Internet Linking"
  new_business:
    - "Open Call for New Business"
```

After saving, tell the user: "Config saved! You won't need to do that again."

### If config EXISTS → Load silently

Read `~/.claude/ham_club_config.yaml`. Tell the user: "Loaded config for [Club Name] ([Callsign])."

If the user says **"reconfigure"** or **"reset"**, delete `~/.claude/ham_club_config.yaml` and restart the wizard.

---

## Step 1 — Ask Meeting-Specific Questions

Ask one at a time:

1. **Meeting date** — e.g., "May 18, 2026"
2. **Next meeting date** — e.g., "June 22, 2026"
3. **Old Business** — Show the default items from config. Ask if there are any to add, remove, or modify. Confirm the final list.
4. **New Business** — Same: show defaults, ask for additions or changes.
5. **Presentation topic** — What's on for Show and Tell or a presentation? (Default: "Show and Tell")
6. **Output format** — PDF, DOCX, or both?

---

## Step 2 — Fetch Officers (if source is "url")

Use WebFetch on the configured URL. Extract officer positions, names, and callsigns.
If scraping fails, fall back to the `list` in config (if any), or omit the officer table gracefully.

---

## Step 3 — Download Logo

If `logo_url` is set in config, download it to `/tmp/club_logo.png`.
If the download fails or no URL is configured, proceed without a logo — don't error out.

---

## Step 4 — Ensure Dependencies

```bash
python3 -m venv /tmp/docx_venv
/tmp/docx_venv/bin/pip install reportlab pillow python-docx pyyaml -q
```

---

## Step 5 — Generate PDF (if requested)

Use ReportLab. Load color values from config (`primary` and `secondary`). Use these exact color assignments:
- **NAVY** = primary color from config
- **GOLD** = secondary color from config
- **LTGRAY** = `#F4F6F9`
- **MIDGRAY** = `#9AA5B4`

### PDF Design Spec

- **Page:** Letter, 0.5" margins all sides
- **Header block:** Logo image on the left (if available, max height 60pt) in a two-column table with the right column containing:
  - Club name: bold 16pt NAVY
  - Spacer (12pt)
  - "Monthly Meeting Agenda": 12pt MIDGRAY
  - Callsign + website: 9pt MIDGRAY
  - Meeting date: bold 11pt GOLD
  - Gold rule below header (LineFlowable, color GOLD, thickness 1.5pt)
- **Officer table:**
  - Gray header bar: "20XX CLUB OFFICERS" (bold 9pt white on MIDGRAY)
  - Data rows: Position (bold NAVY 9pt) | Name (NAVY 9pt) | Callsign (MIDGRAY italic 9pt), alternating LTGRAY/white rows
  - Gold rule below
- **Agenda sections** as numbered navy banner blocks (white bold 10pt on NAVY background):
  1. Presentation of Meeting Minutes
  2. Officer Reports — list each position from `officer_reports` config with name and callsign if available
  3. Committee Reports — list each committee from `committees` config with member names
  4. Old Business — bullet list
  5. New Business — bullet list
  6. Club Announcements — bullet list (substitute `{callsign}` and `{website}` in announcement strings)
  7. Call for Next Meeting Agenda Items
  8. [Presentation topic / Show and Tell]
  9. Meeting Closes
- **Footer:** Gold rule, "Next Meeting: [date]" bold 11pt GOLD centered, club website 9pt MIDGRAY italic centered

Save to: `~/Downloads/[CALLSIGN]_[Month]_[Year].pdf` (e.g., `WB9HXG_May_2026.pdf`)

---

## Step 6 — Generate DOCX (if requested)

Use `python-docx`. Run with `/tmp/docx_venv/bin/python3`. Design must fit on **ONE page** — do not increase any spacing values.

### DOCX Design Spec

- **Colors:**
  - NAVY = `RGBColor` from primary hex in config
  - GOLD = `RGBColor` from secondary hex in config
  - GRAY = `RGBColor(0x9A,0xA5,0xB4)`
  - LTGRAY = `RGBColor(0xF4,0xF6,0xF9)`
  - WHITE = `RGBColor(0xFF,0xFF,0xFF)`
- **Margins:** 0.4" top/bottom, 0.75" left/right
- **Title block** (center-aligned, `space_before=0`):
  - Club name: bold 17pt NAVY, `space_after=1`
  - Subtitle: 9pt GRAY — "Monthly Meeting Agenda  ·  [CALLSIGN]  ·  [website]", `space_after=1`
  - Date: bold 11pt GOLD, `space_after=4`
- **Officer table:**
  - 1-cell GRAY (`9AA5B4`) header row: "20XX CLUB OFFICERS", white bold 8pt, 2pt padding top/bottom
  - Data rows: 3 cols — Position bold NAVY 8.5pt | Name NAVY 8.5pt | Callsign GRAY italic right-aligned 8.5pt
  - Alternating LTGRAY/WHITE row fills, 1pt padding top/bottom, no borders
- **Gold rule:** paragraph bottom border, color from secondary hex, `sz=10`, `space_after=3`
- **Agenda section headers:** 1-cell NAVY table per section, white bold 9.5pt, 2pt padding, no borders
  - Followed by `gap(doc, 3)` — a paragraph with font size 3pt and `space_before=0`, `space_after=0`
- **Items:** `indent=0.2"`, font 9pt, `space_before=0`, `space_after=0`; bold lead text where applicable
- **Bullet items:** `indent=0.35"`, font 9pt
- **Footer:** paragraph with GOLD top border (`sz=10`), `space_before=6`
  - "Next Meeting: [date]" bold 11pt GOLD centered
  - "[website]" 8pt GRAY italic centered, `space_before=0`, `space_after=0`

Save to: `~/Downloads/[CALLSIGN]_[Month]_[Year].docx` (e.g., `WB9HXG_May_2026.docx`)
Then tell the user: "Upload this file to Google Drive and right-click → Open with Google Docs."

---

## Step 7 — Confirm

Tell the user the file path(s). Ask if any tweaks are needed.

---

## Notes

- Always substitute `{callsign}` and `{website}` in announcement strings with actual config values.
- Parse hex colors from config strings (strip the `#`) to get R/G/B components for `RGBColor`.
- For PDF color: use `HexColor('#1B2A4A')` from `reportlab.lib.colors`.
- Officer table header year should match the meeting year.
- If no logo is available, render header as a single text block (no table layout needed).
- The config wizard only runs once. Every subsequent `/club-agenda` call goes straight to meeting questions.
