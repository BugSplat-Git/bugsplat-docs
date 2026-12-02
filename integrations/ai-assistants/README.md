---
description: >-
  Connect Claude, Claude Code, Grok Build, Codex, or ChatGPT to your BugSplat
  crash data through BugSplat's hosted MCP server.
---

# AI Assistants

Connect an AI assistant to BugSplat, and it answers questions about your crashes from your BugSplat databases. The assistant reads crash reports, crash groups, versions, and symbol files, files a crash group as a defect in your issue tracker, and marks a crash group fixed. You sign in with your BugSplat account, and the assistant has the access you have in the BugSplat web app.

The BugSplat web app shows the same setup steps: click **AI Tools** in the sidebar.

Each page has the setup steps for one client:

{% content-ref url="../../introduction/development/web-services/mcp-server/claude.md" %}
[claude.md](../../introduction/development/web-services/mcp-server/claude.md)
{% endcontent-ref %}

{% content-ref url="../../introduction/development/web-services/mcp-server/claude-code.md" %}
[claude-code.md](../../introduction/development/web-services/mcp-server/claude-code.md)
{% endcontent-ref %}

{% content-ref url="../../introduction/development/web-services/mcp-server/grok-build.md" %}
[grok-build.md](../../introduction/development/web-services/mcp-server/grok-build.md)
{% endcontent-ref %}

{% content-ref url="../../introduction/development/web-services/mcp-server/codex.md" %}
[codex.md](../../introduction/development/web-services/mcp-server/codex.md)
{% endcontent-ref %}

{% content-ref url="../../introduction/development/web-services/mcp-server/chatgpt.md" %}
[chatgpt.md](../../introduction/development/web-services/mcp-server/chatgpt.md)
{% endcontent-ref %}

Every client connects to the same server. [MCP Server](../../introduction/development/web-services/mcp-server/README.md) describes the server and how it signs you in, and [MCP Tools](../../introduction/development/web-services/mcp-server/tools.md) lists every tool and its arguments.

BugSplat is also listed in the [Claude directory](https://claude.ai/plugins/id/plugin_01Q9YQWUzCfq1AUbjDHDnDux), where Claude users can add it without entering the server address.
