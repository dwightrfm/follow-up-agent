# Follow-Up Agent

A Claude Code skill for WFG agents. Surfaces who needs a touchpoint today, cross-references your iMessage history, and generates NEPQ-style opening angles — so you never stare at a spreadsheet wondering who to call.

---

## How It Works

1. Reads your **Google Sheets prospect tracker**
2. Filters to prospects whose follow-up date is **today or overdue**
3. Checks your **iMessage history** to find the actual last contact date
4. Analyzes **STAR ratings + notes** to rank by priority and recommended approach
5. Outputs a list with a **ready-to-use NEPQ opening** per prospect

---

## Quick Start

### Requirements
- [Claude Code](https://claude.ai/code) installed
- Google Sheets MCP (`mcp-gsheets`) connected
- iMessage MCP (`imessage-mcp`) connected — Mac only

### Install

```bash
git clone https://github.com/dwightrfm/follow-up-agent.git
cd follow-up-agent
cp config.example.json config.json
```

Edit `config.json` — paste in your Google Sheet ID.

```bash
cp follow-up.md ~/.claude/skills/follow-up.md
```

### Run

```
/follow-up
```

Or ask Claude Code: *"Who do I need to follow up with?"*

---

## Your Prospect Sheet

Set up a Google Sheet with a tab called **FOLLOW UP TRACKER**. Columns:

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| Name | Phone | Email | Notes | Last Touchpoint | Cadence (Days) | Next Follow-Up Due | STAR |

Use `N/A` in column G for rows to skip (dead, client-managed, etc.).

See `CLAUDE.md` for full setup details, STAR rating guide, and cadence recommendations.

---

## STAR Rating System

| Code | Type | Agent Behavior |
|------|------|----------------|
| S | Solution / Client | Leads with financial pain, moves toward booking |
| T | Taproot | Mines for introductions, never pitches |
| A | Appointment | Pushes to book the next specific step |
| R | Recruit | NEPQ pain questions — all 3 gates required |

---

## Built By

[Team Elevation](https://wfgconnects.com) — WFG  
Powered by [Claude Code](https://claude.ai/code)
