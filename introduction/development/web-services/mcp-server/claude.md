---
description: >-
  Add BugSplat to Claude from the Claude directory and ask Claude about your
  crashes. You sign in with your BugSplat account.
---

# Connect Claude to BugSplat

BugSplat is in the Claude directory. Add it to Claude in claude.ai or the Claude desktop app, sign in with your BugSplat account, and Claude can answer questions about every database your login can open. Claude connects to BugSplat's hosted Model Context Protocol (MCP) server at `https://api.bugsplat.com/mcp`, so there's no Client ID or Client Secret to manage.

## Add BugSplat from the Claude directory

On a Pro, Max, or Ultra plan:

1. Open [BugSplat in the Claude directory](https://claude.ai/plugins/id/plugin_01Q9YQWUzCfq1AUbjDHDnDux) and click **Add**.
2. On the BugSplat connector, click **Connect** and sign in to BugSplat.

On a Team or Enterprise plan, an Owner or Primary Owner adds BugSplat once for the organization:

1. Go to **Organization settings > Connectors**.
2. Click **Browse connectors** at the bottom of the page.
3. Select BugSplat and click **Add to your team**.

Each member then finds BugSplat in **Customize > Connectors**, clicks **Connect**, and signs in with their own BugSplat account. Claude sees only the databases that member's login can open.

To use BugSplat in a conversation, click **+** in the message box, find BugSplat under **Connectors** or **Plugins**, and turn it on.

If you can't use the directory listing, for example on the Free plan, add `https://api.bugsplat.com/mcp` as a custom connector by following Anthropic's [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted).

## Try it

Ask a question about your crashes, for example *"List my BugSplat databases, then show the five crash groups with the most crashes in the default one."* [MCP Tools](tools.md) lists every tool and more example questions, and [MCP Server](README.md) explains how sign-in and permissions work.

## Find missing symbols with the BugSplat CLI

BugSplat's MCP server pairs well with the [BugSplat CLI](../bugsplat-cli.md), which finds and uploads missing symbol files. When the stack frames of a crash report have no function names, BugSplat usually doesn't have the symbol files for that version. `bugsplat symbols find` searches your build folders for symbol files by debug id or file name, and `bugsplat symbols upload` uploads them under the application name and version the report shows. Run the commands yourself or let a coding agent run them, then ask your assistant to process the report again with [`reprocess-report`](tools.md#reprocess-report).
