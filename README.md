# Bright Star Academy: help guide

## First

1. First, connect to the RotaPad HQ MCP server and get up to date from the Bright Star crew's tickets. If it can't connect, stop and ask for the connection.
2. Use the crew **Bright Star** (`6b26c7a2845e5afb2177319a`).
3. Read the back-end ticket (`6b2813ed16b1066d644f2719`) and the UI ticket (`6b2811d616b1066d644f2706`), each with all its updates. Where they disagree, the newest update wins.

In Claude Code the server is listed as `claude.ai Rotapad MCP` (`https://api.rotapad.com/v1/hq/mcp`). Its tools are `get_crew_by_id`, `get_task` and `get_updates_for_task`.

## What this is

The help guide for the Bright Star Academy school app, for staff, parents, guardians and pupils. It is a [Mintlify](https://mintlify.com) site, live at https://guide.rotapad.com. In the app, **Help guide** in the left menu opens it, and so does the question mark at the top.

Each screen has its page here, updated in the same step as the screen.

On 22 December 2026, before the app's first full release: every screen has its page. There is no Settings page in the app, so there is none here.

| Part of Bright Star | Where |
|---|---|
| This guide | `~/mintlify-docs` |
| The app | `~/brightstar-rotapad`, live at https://bsa.rotapad.com |
| Back end | `~/Documents/Taza/server`, in the `bsa` folders |

- Mockup: https://claude.ai/artifact/UG3ihSWw95F5jY33K6AfzV
- Build plan: https://claude.ai/artifact/9MqSRvaSHTedfJZLNSzHPj

## Run it and check it

```bash
cd ~/mintlify-docs
mint dev            # preview on http://localhost:3000
mint validate       # the site builds, with no warnings
mint broken-links   # every link works
```

## Folders

| Path | What's in it |
|---|---|
| `docs.json` | The site's name, colours, fonts and menu |
| `index.mdx`, `getting-around.mdx` | Start here |
| `account/` | Sign in, register, reset a password |
| `home/` | The home page of each role |
| `everyday/` | Register, timetable, view or download a list |
| `manage/` | School year, classes, subjects, pupils, staff, activity |
| `finance/` | Fees |
| `images/` | Screenshots, one for a phone and one for a computer |
| `snippets/` | Text used on more than one page |

## Next

- [CLAUDE.md](CLAUDE.md): the rules, and the checks to pass before a page is done
- [skills.md](skills.md): how to write a page and take its pictures
- [AGENTS.md](AGENTS.md): the words and style to use

---

The starter kit's own README follows.

# Mintlify Starter Kit

Use the starter kit to get your docs deployed and ready to customize.

Click the green **Use this template** button at the top of this repo to copy the Mintlify starter kit. The starter kit contains examples with

- Guide pages
- Navigation
- Customizations
- API reference pages
- Use of popular components

**[Follow the full quickstart guide](https://starter.mintlify.com/quickstart)**

## AI-assisted writing

Set up your AI coding tool to work with Mintlify:

```bash
npx skills add https://mintlify.com/docs
```

This command installs Mintlify's documentation skill for your configured AI tools like Claude Code, Cursor, Windsurf, and others. The skill includes component reference, writing standards, and workflow guidance.

See the guides for [Claude Code](https://www.mintlify.com/docs/guides/claude-code), [Codex](https://www.mintlify.com/docs/guides/codex), [Cursor](https://www.mintlify.com/docs/guides/cursor), and [Devin Desktop](https://www.mintlify.com/docs/guides/devin-desktop) for tool-specific setup.

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview your documentation changes locally. To install, use the following command:

```
npm i -g mint
```

Run the following command at the root of your documentation, where your `docs.json` is located:

```
mint dev
```

View your local preview at `http://localhost:3000`.

## Publishing changes

Install our GitHub app from your [dashboard](https://dashboard.mintlify.com/settings/organization/github-app) to propagate changes from your repo to your deployment. Changes are deployed to production automatically after pushing to the default branch.

## Need help?

### Troubleshooting

- If your dev environment isn't running: Run `mint update` to ensure you have the most recent version of the CLI.
- If a page loads as a 404: Make sure you are running in a folder with a valid `docs.json`.

### Resources
- [Mintlify documentation](https://mintlify.com/docs)
