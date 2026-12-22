> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- Say "the school app" or "the app". The school is "Brightstar Academy", or "Brightstar" for short
- Say "admin", "teacher", "pupil", and "parent or guardian"
- Say "select", not "click" or "tap", because people use phones and computers

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Select **Settings**
- Write for school staff and parents: short steps and plain words
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Only document screens that are built. If part of a screen is empty for now, say so
- Screenshots use sample data only (for example "Sample Person"), in light mode: phone 390 x 844 and computer 1280 x 800, saved at double size
- Name images `screen-phone.png` and `screen-computer.png` in `images`
