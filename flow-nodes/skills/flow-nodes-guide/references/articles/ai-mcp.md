# MCP

Source route: `/docs/ai/mcp`. Media is not bundled; public route availability must be verified.

MCP (Model Context Protocol) lets an external AI assistant inspect and edit the current open flow in Flow Nodes on **macOS**. It can discover nodes, connect wires, read outlet values, and change supported properties.

## Connect an assistant

1. Open Flow Nodes and open a flow.
2. In **Settings → MCP**, turn on **Enable MCP** and check its status.
3. Copy the **Add to Codex** or **Add to Claude** command shown there and run it in Terminal.
4. Open your assistant and ask it to inspect the flow or create a node.

Keep Flow Nodes running with the intended flow open. Changes affect that flow, so review the Canvas as you work. Turn off **Enable MCP** when you want to disconnect access.

For a locally hosted model, follow [Local AI Model via MCP](info-local-ai-model-mcp.md). Add the [agent skills plugin](ai-agent-skills.md) for Flow Nodes documentation and wiring guidance alongside MCP.
