# Follow-Up Agent

## Trigger
Invoked when the user asks: "who do I need to follow up with", "run follow-up", "pull my pipeline", or `/follow-up`.

---

## Step 1 — Load Config

Read `config.json` from the project working directory. Extract:
- `spreadsheetId`
- `trackerTab` (default: `"FOLLOW UP TRACKER"`)

If `config.json` is missing, tell the user to copy `config.example.json` to `config.json` and fill in their spreadsheet ID. Stop.

---

## Step 2 — Pull the Pipeline

Use the Google Sheets MCP (`mcp__mcp-gsheets__sheets_get_values`) to fetch:
- Spreadsheet: value of `spreadsheetId` from config
- Range: `{trackerTab}!A1:H200`

Expected columns (row 1 = header):
| Col | Field |
|-----|-------|
| A | Name |
| B | Phone |
| C | Email |
| D | Notes |
| E | Last Touchpoint |
| F | Cadence (Days) |
| G | Next Follow-Up Due |
| H | STAR |

---

## Step 3 — Filter Due Prospects

Get today's date.

For each data row (skip header, skip blank rows):
- **Skip** if Next Follow-Up Due is `N/A`, `REMOVED`, or blank
- **Include** if Next Follow-Up Due <= today

Calculate days late: today - Next Follow-Up Due date.

---

## Step 4 — Check iMessages

For each included prospect that has a phone number in column B:
- Use the iMessage MCP (`mcp__imessage-mcp__get_conversation`) with their phone number
- Find the date of the most recent message in either direction
- If the iMessage date is more recent than the sheet's Last Touchpoint, use the iMessage date and note it
- If the prospect sent the most recent message (they initiated), flag them as `[REPLIED]` — they are warmer than the sheet shows
- If iMessage shows contact within the cadence window, remove them from the due list and note "iMessage contact more recent than sheet — not overdue"

---

## Step 5 — STAR Profile Analysis

For each due prospect, read their STAR rating (column H) and notes (column D).

**STAR Framework:**

| Code | Type | What it means | Follow-up angle |
|------|------|---------------|-----------------|
| S | Solution / Client | Has a financial need and can be moved toward an appointment | Lead with their pain. Move toward booking. |
| T | Taproot | High referral value — knows the right people | Never pitch. Mine for introductions. Ask about their network. |
| A | Appointment | Has shown interest, goal is to book the next step | Stay structured. Ask for the specific time. |
| R | Recruit | Potential business partner | NEPQ pain questions. All three required before moving forward: dissatisfied + desire to change + urgency. |

Composite ratings (e.g., `R/S`, `S/T`): lead with the first letter.

From the notes, identify:
- Last topic of conversation
- Stated objection or reason for delay
- Number of unanswered attempts (count "no response", "no reply", "ghosted" in notes)
- Best angle for re-engagement

**Flag for close-the-loop** if notes show 6 or more unanswered attempts with no reply.

---

## Step 6 — Output

Present two groups:

### OVERDUE
Sorted by days late, descending (most overdue first).

### DUE TODAY
Sorted by STAR priority: S → A → R → T.

**Format per prospect:**

```
Name | Due: [date] | [X days late / Due today] | STAR: [rating]
Angle: [one NEPQ-style sentence — the specific pain or topic to open with]
```

**Rules for the Angle line:**
- Never write "just checking in"
- Never write "touching base" or "following up"
- Reference something specific from their notes — a deadline they named, a pain they expressed, a question they left open
- Question-based, pain-focused (NEPQ methodology)
- One sentence only

---

## Step 7 — Close

After outputting the list, ask: "Who do you want to hit first?"

When the user names a prospect, pull their full notes from the sheet and draft a ready-to-send message using the NEPQ angle identified above.

---

## Hard Rules

- **Never say "just checking in"** — in output or in drafted messages
- If iMessage shows the prospect replied recently, always surface that before drafting outreach
- **7-attempt rule:** after 7 unanswered attempts, recommend close-the-loop only — do not draft a standard follow-up
- Do not surface prospects marked DEAD, N/A, REMOVED, or where notes explicitly say "no further follow-up"
- Cadence is a floor, not a ceiling — if the notes say "do not contact before [date]", honor it
