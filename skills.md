# How to write the Bright Star help guide

## First

1. First, connect to the RotaPad HQ MCP server and get up to date from the Bright Star crew's tickets. If it can't connect, stop and ask for the connection.
2. Use the crew **Bright Star** (`6b26c7a2845e5afb2177319a`).
3. Read the back-end ticket (`6b2813ed16b1066d644f2719`) and the UI ticket (`6b2811d616b1066d644f2706`), each with all its updates. Where they disagree, the newest update wins.

In Claude Code the server is listed as `claude.ai Rotapad MCP` (`https://api.rotapad.com/v1/hq/mcp`). Its tools are `get_crew_by_id`, `get_task` and `get_updates_for_task`.

The rules and the checks are in [CLAUDE.md](CLAUDE.md). The words and style are in [AGENTS.md](AGENTS.md).

## Write a page

1. Open the screen in the app and do the task yourself, on the test database.
2. Copy the shape of a finished page. `manage/classes.mdx` is a good one.
3. Start with `title`, `sidebarTitle`, `description` and `keywords`.
4. Give each task its own heading, then numbered `<Steps>`.
5. Show the screen in `<Tabs>`: Phone, then Computer.
6. End with **If something goes wrong**: an `<Accordion>` for each message the app can show, in the app's exact words.
7. Add a new page to its group in `docs.json`, or it won't be in the menu.
8. Link to it from the pages that lead there.

If part of a screen is empty for now, say so. `snippets/coming-soon.mdx` is there for that.

## Show a picture

```mdx
<Tabs>
  <Tab title="Phone">
    <Frame>
      <img src="/images/fees-phone.png" alt="What the picture shows, on a phone" className="mx-auto w-[280px] h-auto" />
    </Frame>
  </Tab>
  <Tab title="Computer">
    <Frame>
      <img src="/images/fees-computer.png" alt="What the picture shows, on a computer" className="w-full h-auto" />
    </Frame>
  </Tab>
</Tabs>
```

## Take the pictures

1. Start the back end on the local test database. The command is in `~/Documents/Taza/server/controllers/bsa/README.md`.
2. Start the app: `npm run dev` in `~/brightstar-rotapad`.
3. Check that every name on the screen is a sample.
4. Take it at 390 x 844 and at 1280 x 800, in light mode, at double size.
5. Save both in `images/`, and look at them before you finish.

## Get help with Mintlify

- `mint --help` lists the commands.
- AGENTS.md says to run `mint instructions` first. If the installed version doesn't know that command, it gives another way.
- Mintlify's documentation: https://mintlify.com/docs
