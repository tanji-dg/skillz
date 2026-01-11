# Skillz Project Context

## Project Overview

**Skillz** is an MCP (Model Context Protocol) server that exposes [Claude-style skills](https://github.com/anthropics/skills) to any MCP-compliant client. It acts as a bridge, discovering skills defined in local directories or zip archives and registering them as executable tools within the MCP server.

**Key Features:**
*   **Skill Discovery:** Recursively finds skills in a specified root directory (default: `~/.skillz`).
*   **Flexible Structure:** Supports skills in flat directories, nested subdirectories, and zip archives (`.zip`, `.skill`).
*   **Resource Exposure:** Exposes skill resources (scripts, datasets, etc.) via the MCP `resource://` protocol.
*   **Helper Tools:** Provides a fallback `fetch_resource` tool for clients that don't natively support MCP resources.

## Architecture

The core logic resides in `src/skillz/`:

*   **`_server.py`**: The main entry point and logic hub.
    *   `SkillRegistry`: Scans the file system to discover and load skills.
    *   `Skill`: Represents a loaded skill (metadata, instructions, resources). Handles transparent access to files whether they are on disk or inside a zip.
    *   `FastMCP`: Used to implement the MCP server. Each discovered skill becomes a tool in the MCP server.
*   **`__main__.py`**: CLI entry point.

## Development Setup

This project uses **[uv](https://github.com/astral-sh/uv)** for dependency management and build workflows.

### Prerequisites
*   Python 3.12+
*   `uv` installed

### Common Commands

**1. Install Dependencies:**
```bash
uv sync
```

**2. Run Tests:**
```bash
uv run pytest
```

**3. Run the Server (Development):**
To run the server locally pointing to a specific skills directory:
```bash
uv run skillz /path/to/your/skills --verbose
```
Or simply:
```bash
uv run skillz
```

**4. Linting:**
The project uses `ruff` for linting.
```bash
uv run ruff check .
```

## Skill Structure

A "Skill" is essentially a directory or zip file containing a `SKILL.md` file and optional resources.

**`SKILL.md` Format:**
```markdown
---
name: my-skill
description: A short description of what this skill does.
license: MIT
allowed-tools: [tool1, tool2]
---
# Instructions

Detailed instructions for the AI on how to perform the skill...
```

**Supported Layouts:**
*   **Directory:** `skills/my-skill/SKILL.md`
*   **Zip:** `skills/my-skill.zip` (containing `SKILL.md` at root or in a top-level folder)

## Docker

The project includes a `Dockerfile` for building a containerized version of the server.

```bash
docker build -t skillz .
docker run -v /path/to/skills:/skillz -p 8000:8000 skillz /skillz --transport sse
```
