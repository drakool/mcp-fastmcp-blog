# FastMCP Sample: Dice Roller & Greet Server

This repository contains a sample Model Context Protocol (MCP) server and client built using [FastMCP](https://github.com/jlowin/fastmcp).

## Project Structure

- `server.py`: A "Dice Roller" MCP server that provides a `roll_dice` tool.
- `myserver.py`: A simple "Greet" MCP server that provides a `greet` tool.
- `my_client.py`: A client to interact with the MCP server.

## Getting Started

### Prerequisites

- Python 3.10+
- `fastmcp` library

### Running Locally

To run the Dice Roller server:
```bash
fastmcp run server.py
```

To run the Greet server:
```bash
fastmcp run myserver.py
```

### Deployment to Prefect Horizon

This server is designed to be deployed to [Prefect Horizon](https://www.prefect.io/horizon), the context layer for AI agents.

To deploy your MCP server to Prefect Horizon:
1. Push this repository to GitHub.
2. Connect your repository to your Prefect Horizon account.
3. Configure the entrypoint (e.g., `server.py`).

## Reference

- [Gemini CLI + FastMCP: Simplifying MCP Server Development](https://developers.googleblog.com/gemini-cli-fastmcp-simplifying-mcp-server-development/)
