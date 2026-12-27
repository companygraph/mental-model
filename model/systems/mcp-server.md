---
id: 01a1256e-8662-7925-9097-a884e87a2658
source: Local
kind: Deployment
processor: Google Cloud
part-of: Cloud Run
environment: Production
---

# MCP server

> Answers questions about CompanyGraph's own model, read at one pinned commit when its image is built and not live, over the Model Context Protocol at mcp.companygraph.io, for any agent that connects and for the chat.

## Connects to

| System | As | Service | Carries | Via |
| --- | --- | --- | --- | --- |
| GitHub | the instance's repository, at image build | | Instance | HTTPS |

## Holds

| Concept | Data object | Access |
| --- | --- | --- |
| Instance | Snapshot | reads |

## Seats

| Seat | Held by |
| --- | --- |
| Owner | Robert Blust |

## References

| What | URL |
| --- | --- |
| The server's source and documentation | https://github.com/companygraph/mcp-server |
| The deployment's pins, configuration and infrastructure | https://github.com/companygraph/mcp-companygraph-io |
