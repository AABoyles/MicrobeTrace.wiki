This page explains how AI agents can use MicrobeTrace through WebMCP, how to switch it on, and what an agent can see and change. WebMCP is off until you turn it on.

## What WebMCP is

WebMCP is a draft web standard that lets an AI agent running in your browser call tools that a page offers. MicrobeTrace offers its features as those tools.

## Turn it on

Choose **Settings**, then the **AI Agents** tab, and switch on **Let AI agents in this browser use MicrobeTrace (WebMCP)**. It is off by default. The choice lasts for this tab only. A new tab or window, or a restarted browser, starts with it off again. A reload of the same tab keeps it on.

## What an agent can do

With WebMCP on, an agent can use the same operations as the interface. It can load files, launch a network, query and style nodes and links, and draw views.

## Before you turn it on

An agent with these tools can read the whole session, including its sequences and case attributes. It can also change or delete your work. Turn WebMCP on only for a task you trust, and turn it off when you are done.

## Tool list

The tools, and the way they check their arguments, are described in [src/webmcp/README.md](https://github.com/aaboyles/MicrobeTrace/blob/master/src/webmcp/README.md).

## Related pages

- [Privacy](Privacy)
- [Network-View](Network-View)
