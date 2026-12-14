---
description: >-
  Add BugSplat's hosted MCP server to Grok Build, in the desktop app or the
  terminal, and let its agent read your crash reports, crash groups and symbols.
---

# Connect Grok Build to BugSplat

BugSplat hosts a Model Context Protocol (MCP) server at `https://api.bugsplat.com/mcp`. You sign in with your BugSplat account, and Grok Build can then read every database your login can open, with no Client ID or Client Secret to manage. Grok Build was called Cursor until November 30, 2026, and the desktop app still reads its MCP servers from the `.cursor` folders.

## Connect the desktop app

1.  Add the server to `~/.cursor/mcp.json` to use it in every project, or to `.cursor/mcp.json` in a project folder to use it in that project only:

    ```json
    {
      "mcpServers": {
        "bugsplat": {
          "url": "https://api.bugsplat.com/mcp"
        }
      }
    }
    ```

    If the file already lists other servers, add the `bugsplat` entry inside the existing `mcpServers` object.
2. Open **Customize** from the sidebar in Grok Build and turn on **bugsplat**.
3. When Grok Build asks you to sign in to **bugsplat**, sign in to BugSplat in the browser window that opens.

Grok Build's [MCP documentation](https://docs.grok.com/build/agents-window/mcp) describes the other options in `mcp.json`.

## Connect the terminal

1.  Add the server:

    ```bash
    grok mcp add --transport http bugsplat https://api.bugsplat.com/mcp
    ```

    The command saves the server in `~/.grok/config.toml`, so it is available in every project. To add it to the current project only, add `--scope project`, which saves it in `.grok/config.toml`:

    ```bash
    grok mcp add --scope project --transport http bugsplat https://api.bugsplat.com/mcp
    ```
2. Start Grok Build with `grok` and run `/mcps`.
3. Select **bugsplat** and press `i`, then sign in to BugSplat in the browser window that opens.

`grok mcp list` shows the servers Grok Build loaded. Grok Build's [terminal MCP documentation](https://docs.grok.com/build/features/mcp-servers) describes the other options of `grok mcp add`.

## Try it

Ask a question about your crashes, for example *"List my BugSplat databases, then show the five crash groups with the most crashes in the default one."* [MCP Tools](tools.md) lists every tool and more example questions, and [MCP Server](README.md) explains how sign-in and permissions work.

## Find missing symbols with the BugSplat CLI

BugSplat's MCP server pairs well with the [BugSplat CLI](../bugsplat-cli.md), which finds and uploads missing symbol files. When the stack frames of a crash report have no function names, BugSplat usually doesn't have the symbol files for that version. `bugsplat symbols find` searches your build folders for symbol files by debug id or file name, and `bugsplat symbols upload` uploads them under the application name and version the report shows. Run the commands yourself or let a coding agent run them, then ask your assistant to process the report again with [`reprocess-report`](tools.md#reprocess-report).
