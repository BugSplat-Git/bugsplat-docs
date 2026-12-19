---
description: >-
  Connect BugSplat to Claude Code, Claude, ChatGPT, Codex, and more. BugSplat's
  hosted MCP server can query all your crash data via plain-english without
  package installs or credential management.
---

# MCP Server

Ask your AI assistant which crash groups showed up in your latest build, and it answers from your BugSplat databases. BugSplat hosts a Model Context Protocol (MCP) server at this address:

```
https://api.bugsplat.com/mcp
```

Add the address to Claude, Claude Code, Grok Build, Codex, ChatGPT, or any other MCP client that connects to remote servers and signs in with OAuth.

In Claude, you can skip the address and add BugSplat from its [listing in the Claude directory](https://claude.ai/plugins/id/plugin_01Q9YQWUzCfq1AUbjDHDnDux).

The first time your assistant connects, your browser opens BugSplat's sign-in page. After you sign in, the server works with your own BugSplat permissions: the assistant can read every database your login can open. You don't create a Client ID and Client Secret for each database the way you do for the [REST API](../oauth2.md), where each pair belongs to one database.

The server's tools list and read crash reports, crash groups, versions, and symbol files. One tool asks BugSplat to process a crash report again after you upload its symbols, three file a crash group as a defect in your connected issue tracker or manage that link, and one marks a crash group fixed or sets its other statuses. [MCP Tools](tools.md) lists each tool's arguments, the filter syntax, the JSON output format, and example questions.

In an assistant that supports MCP Apps, such as Claude or ChatGPT, BugSplat can also open in the conversation. Ask to see the Dashboard, your crash groups, a crash report, or the Stack Explorer, and your assistant shows an interactive version of that page. See [Views](tools.md#views).

{% hint style="info" %}
API and MCP access is included on every plan. On the Free plan, access is rate limited. See [Plans and Billing Overview](../../../../administration/billing/plans-and-billing-guide.md).
{% endhint %}

## Connect your assistant

Each page has the setup steps for one client:

| Client | Setup |
| --- | --- |
| Claude and Claude Desktop | [Connect Claude to BugSplat](claude.md) |
| Claude Code | [Connect Claude Code to BugSplat](claude-code.md) |
| Grok Build | [Connect Grok Build to BugSplat](grok-build.md) |
| Codex | [Connect Codex to BugSplat](codex.md) |
| ChatGPT | [Connect ChatGPT to BugSplat](chatgpt.md) |

## The BugSplat CLI

The [BugSplat CLI](../bugsplat-cli.md) runs the same tools from a terminal or a script: `bugsplat groups list` returns what the `list-groups` tool returns. Use it where there is no MCP client, such as a build script or a CI job.

BugSplat's MCP server pairs well with the [BugSplat CLI](../bugsplat-cli.md), which finds and uploads missing symbol files. When the stack frames of a crash report have no function names, BugSplat usually doesn't have the symbol files for that version. `bugsplat symbols find` searches your build folders for symbol files by debug id or file name, and `bugsplat symbols upload` uploads them under the application name and version the report shows. Run the commands yourself or let a coding agent run them, then ask your assistant to process the report again with [`reprocess-report`](tools.md#reprocess-report).

## The bugsplat-mcp package

The [bugsplat-mcp](https://github.com/BugSplat-Git/bugsplat-mcp) package is an MCP server that runs on your own computer. Each configuration reads one database with that database's [Client ID and Client Secret](../oauth2.md). Its README covers setup.
