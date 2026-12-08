---
title: Quickstart MCP host on Windows
description: Get started quickly with Model Context Protocol (MCP) on Windows for a host
ms.date: 12/08/2026
ms.topic: quickstart
keywords: MCP, Model Context Protocol, Windows, quickstart, tutorial
no-loc: [Model Context Protocol, MCP, Windows AI Foundry]
---

# Quickstart: MCP host on Windows

This article shows how an MCP host app can list, connect to, and interact with the MCP servers registered on Windows using the [Windows odr.exe on-device agent registry tool](./odr-tool.md) `odr.exe`. This walkthrough will use a sample host app from the MCP on Windows samples repo, [github.com/microsoft/mcp-on-windows-samples](https://github.com/microsoft/mcp-on-windows-samples).

> [!NOTE]
> **Some information relates to pre-released product, which may be substantially modified before it's commercially released. Microsoft makes no warranties, express or implied, with respect to the information provided here.**

## Prerequisites

- Windows build 26220.7262 or higher
- An MCP host app with package identity. For more information on package identity, see [An overview of Package Identity in Windows apps](/windows/apps/desktop/modernize/package-identity-overview). Package identity is granted to apps that are packaged using the MSIX package format. For more information, see [What is MSIX?](/windows/msix/overview).
    - **Note** This requirement is not enforced in the public preview release but it will be in the stable release.

## Clone the sample

Clone the [MCP on Windows host sample](https://github.com/microsoft/mcp-on-windows-samples/tree/main/mcp-client-js) to your device and navigate to it:

```powershell
git clone https://github.com/microsoft/mcp-on-windows-samples.git
cd mcp-on-windows-samples/mcp-client-js
```

## Set up and build the sample

Run these commands: 

```powershell
npm install
npm run start
```

The tool will present you with a command line UI that lets you interact with the MCP servers registered on your device. The following sections will show the Javascript code used by the tool to implement various features of an MCP host app.

## List available MCP servers

List the available MCP servers executing the command line call `odr.exe list`. This command returns the list of servers in JSON format, which is stored and used in subsequent examples:

```js
const { stdout, stderr } = await execFileAsync('odr.exe', ['list']);

if (stderr) {
    console.error('Warning:', stderr);
}

const servers = JSON.parse(stdout);
```

## Connect to an MCP server 

Connect to one of the available MCP servers by getting the command and arguments from the JSON returned in the previous step. Create a `StdioClientTransport`, passing in the command and arguments. Create a new `Client` object. Call **connect** to connect to the MCP server.

> [!IMPORTANT]
> The following excerpt launches the configured executable directly through `StdioClientTransport`. Discovering its configuration through `odr.exe` doesn't establish that this launch runs in a Windows agent session. Don't assume that the agent-session containment and file-consent rules apply to this direct-launch path.

```js
const command = server.manifest?.server?.mcp_config?.command;
const args = server.manifest?.server?.mcp_config?.args || [];

if (!command) {
    throw new Error('Server configuration missing command.');
}

// Create MCP client with stdio transport
// Set stderr to 'ignore' to silence server info logs
const transport = new StdioClientTransport({
    command: command,
    args: args,
    stderr: 'ignore'
});

const client = new Client({
    name: 'mcp-client',
    version: '1.0.0'
}, {
    capabilities: {}
});

// Connect to the server
await client.connect(transport);
```

## List tools from a server

Call `listTools` to list the tools that are registered by the MCP server.

```js


// List available tools
const toolsResponse = await client.listTools();
const tools = toolsResponse.tools || [];
```

## Calling a tool

Each MCP tool has a name and an optional set of parameters. Before executing a tool in your application, validate its arguments and enforce your application's authorization policy outside the model. Tool discovery and a model's choice of tool don't authorize an operation. For consequential actions, show the affected resources and arguments to an authorized user and obtain approval before execution.

The `gatherToolParameters` function in the sample helps gather input parameters. The following excerpt demonstrates the protocol call, not a complete authorization or approval implementation:

```js
const parameters = await gatherToolParameters(tool); // This function is from the sample code

const result = await client.callTool({
    name: tool.name,
    arguments: parameters
});
```


### Apply containment and consent boundaries

Review [MCP server containment](servers/mcp-containment.md) before choosing how to launch a server. Don't assume that directly launching an executable provides the same protections as contained, Windows-mediated execution. In the current Windows preview described there, MCP bundles and unpackaged servers can't run contained in an agent session. Don't reduce agent-connector protections to make a production workflow work.

For servers running in a Windows agent session, file-access consent is granted to the host, not individually to each server used by that host. This agent-session consent rule doesn't describe every launch path, including the direct-launch excerpt above. Resource-access consent doesn't replace authorization for each tool operation or approval for a consequential action. Back-end services must still authenticate callers and authorize access.

Test denied or revoked access, canceled approvals, and retry behavior with non-production data. See [Test through the intended agent host](servers/test-mcp-server.md#test-through-the-intended-agent-host) and [Keep agents under human control](../rai.md#keep-agents-under-human-control) for additional guidance, including audit records and intervention outside the model's control.

## Next Steps

- Learn how to build and register an MCP server that can be discovered and used by a host app. For more information, see [Registering an MCP server](./servers/mcp-server-overview.md).