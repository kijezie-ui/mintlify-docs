# Rules for the Bright Star help guide

## First

1. First, connect to the RotaPad HQ MCP server and get up to date from the Bright Star crew's tickets. If it can't connect, stop and ask for the connection.
2. Use the crew **Bright Star** (`6b26c7a2845e5afb2177319a`).
3. Read the back-end ticket (`6b2813ed16b1066d644f2719`) and the UI ticket (`6b2811d616b1066d644f2706`), each with all its updates. Where they disagree, the newest update wins.

In Claude Code the server is listed as `claude.ai Rotapad MCP` (`https://api.rotapad.com/v1/hq/mcp`). Its tools are `get_crew_by_id`, `get_task` and `get_updates_for_task`.

Also follow the words, style and limits in AGENTS.md:

@AGENTS.md

## How to work

- Work goes in stages. One go from KC covers one stage: finish it, report it, then stop. The tickets' newest updates say which stage is next.
- Never commit, push or deploy. Pushing to the main branch puts the guide live.
- One page per screen, updated in the same step as the screen. A screen isn't done until its page is.
- Write only what the app does today. Check it in the app or in `~/brightstar-rotapad/src`.
- Leave `account/register.mdx` as it is until the school decides how guardians join.
- Use Mintlify's own parts and settings, as it recommends for a help site. No custom ones.

## Pictures

- Screenshots of the real app, with sample data only. Never a real pupil, parent or member of staff.
- Light mode. A phone at 390 x 844 and a computer at 1280 x 800, saved at double size.
- Named `screen-phone.png` and `screen-computer.png`, in `images/`.
- The left menu is in every signed-in computer picture and in `menu-phone.png`. When the menu changes, retake them all.
- When a screen changes, retake every picture it shows in, then check the alt text still matches.

## Done means all of this passes

| Check | Command | Today |
|---|---|---|
| The site builds | `mint validate` | Works |
| Links | `mint broken-links` | Works |
| Lint, typecheck, FSD lint, tests | In the app: `~/brightstar-rotapad/CLAUDE.md` | This folder has none of its own |

1. Open each changed page with `mint dev`, and look at it on a phone and a computer.
2. Follow the steps on the page in the app. Every button name must match.
3. Do two narrow review rounds, and fix every finding.
4. List the pages and pictures you changed in the report. Then stop.
