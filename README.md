<div align="center">

# swAItch

### Switch IDEs without losing your AI conversation context.

[![PyPI version](https://img.shields.io/pypi/v/swaitch?color=blue&logo=pypi&logoColor=white)](https://pypi.org/project/swaitch/)
[![Python](https://img.shields.io/pypi/pyversions/swaitch?logo=python&logoColor=white)](https://pypi.org/project/swaitch/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-Compatible-purple?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEwIi8+PC9zdmc+)](https://modelcontextprotocol.io/)

**An MCP server that bridges AI conversations across coding assistants.**
<br/>
Stop losing context. Start where you left off — in any IDE.

[Install](#install) · [Quick Start](#quick-start) · [Tools](#tools) · [Docs](https://swaitch.mintlify.app) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

---

## Why swAItch?

You're deep in a conversation with your AI assistant in Cursor. You've discussed architecture, iterated on a plan, debugged a tricky issue. Now you want to switch to another IDE — but **all that context is gone**.

swAItch makes IDE conversations portable. It's an [MCP server](https://modelcontextprotocol.io/) that reads your conversation history from any supported IDE and exposes it as tools that any MCP-compatible client can call.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Cursor    │     │  VS Code    │     │  Windsurf   │
│  (source)   │     │  (source)   │     │  (source)   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────┬───────┘───────────────────┘
                   │
           ┌───────▼────────┐
           │    swAItch     │
           │   MCP Server   │
           │                │
           │  ┌───────────┐ │
           │  │  Parsers  │ │  ← Extensible parser registry
           │  │  Registry │ │
           │  └───────────┘ │
           │  ┌───────────┐ │
           │  │   File    │ │  ← Live updates via filesystem watching
           │  │  Watcher  │ │
           │  └───────────┘ │
           └───────┬────────┘
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
  list_sources  list_convs  get_conv
  (MCP tools exposed to any client)
```

## Highlights

- **MCP-native** — built with [FastMCP v3](https://gofastmcp.com), works with any MCP client (Cursor, Claude Desktop, etc.)
- **Extensible** — plugin-style parser system. Add new IDEs by implementing one class.
- **Live updates** — file system watcher detects new conversations in real-time.
- **Zero config** — auto-detects installed IDEs and their conversation data.
- **One command** — `pip install swaitch && swaitch` and you're running.
- **SOLID architecture** — clean abstractions, dependency inversion, single-responsibility modules.

## Supported IDEs

| IDE | Status | Storage Format |
|-----|--------|---------------|
| **Cursor** | Supported | SQLite (`state.vscdb`) |
| **VS Code Copilot** | Roadmap | JSON (`chatSessions/`) |
| **Windsurf** | Roadmap | Protobuf (`.pb`) |
| **Codex** | Roadmap | Pending |

> Want to add support for your IDE? See [Contributing](#contributing) — just implement `BaseParser`!

## Install

### pip

```bash
pip install swaitch
```

### uv (recommended)

```bash
uv pip install swaitch
```

### From source (development)

```bash
git clone https://github.com/yourusername/swaitch.git
cd swaitch
uv pip install -e ".[dev]"
```

## Quick Start

### 1. Run the server

```bash
# stdio mode (default — for MCP clients)
swaitch

# HTTP mode (for remote/web access)
swaitch --transport http --port 8000
```

### 2. Connect from your IDE

Add to your MCP client configuration:

**Cursor / Claude Desktop** (`mcp_config.json`):
```json
{
  "mcpServers": {
    "swaitch": {
      "command": "swaitch",
      "args": []
    }
  }
}
```

### 3. Use the tools

Once connected, your AI assistant can:

```
You: "What conversations do I have from my other IDEs?"
→ Agent calls list_sources → list_conversations

You: "Bring in that architecture discussion from Cursor"
→ Agent calls get_conversation with the ID
→ Full context is now available in your current session
```

## Tools

swAItch exposes three MCP tools:

| Tool | Description | Parameters |
|------|-------------|------------|
| `list_sources` | Discover which IDEs have conversation data available | — |
| `list_conversations` | List conversations from an IDE with summaries | `source`, `limit` |
| `get_conversation` | Get full conversation content (messages + artifacts) | `conversation_id`, `source` |

### Typical Workflow

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant swAItch

    User->>Agent: "Bring in my Cursor conversations"
    Agent->>swAItch: list_sources()
    swAItch-->>Agent: [{ide: "cursor", status: "available", count: 4}]
    Agent->>swAItch: list_conversations(source="cursor")
    swAItch-->>Agent: [{id: "abc-123", title: "Auth Architecture", ...}]
    Agent->>User: "Found 4 conversations. Which one?"
    User->>Agent: "The auth architecture one"
    Agent->>swAItch: get_conversation(id="abc-123", source="cursor")
    swAItch-->>Agent: {messages: [...], artifacts: {...}}
    Agent->>User: "Got it! Here's the context..."
```

## Architecture

swAItch follows **SOLID principles** with a clean, extensible design:

```
src/swaitch/
├── server.py          # FastMCP server + lifespan management
├── models.py          # Pydantic v2 data models (the shared language)
├── config.py          # Platform-aware path resolution
├── tools.py           # MCP tool definitions (depend on abstractions)
├── watcher.py         # Async file system watcher (watchfiles)
└── parsers/
    ├── base.py        # Abstract BaseParser (the contract)
    ├── registry.py    # Parser registry (discovery + lookup)
    └── cursor.py      # Cursor parser implementation
```

### Adding a new IDE parser

```python
from swaitch.parsers.base import BaseParser
from swaitch.models import IDEType, IDESource, ConversationSummary, Conversation

class MyIDEParser(BaseParser):
    @property
    def ide_type(self) -> IDEType:
        return IDEType.MY_IDE

    @property
    def display_name(self) -> str:
        return "My IDE"

    def detect(self) -> IDESource:
        # Check if data exists on the system
        ...

    def get_watch_paths(self) -> list[Path]:
        # Return directories to monitor
        ...

    def list_conversations(self, limit=50) -> list[ConversationSummary]:
        # Return lightweight conversation summaries
        ...

    def get_conversation(self, conversation_id: str) -> Conversation:
        # Return full conversation with messages
        ...
```

Then register it in `server.py`:

```python
registry.register(MyIDEParser())
```

## Roadmap

- [x] Parser registry with auto-detection
- [x] Cursor parser
- [x] File system watcher
- [x] SQLite central caching database
- [x] PyPI packaging setup
- [ ] VS Code Copilot parser
- [ ] Codex parser
- [ ] Windsurf parser
- [ ] Semantic search across conversations
- [ ] Web dashboard
- [ ] Conversation analytics

## Configuration

swAItch works with **zero configuration** — it auto-detects IDE data paths based on your OS:

| OS | Cursor Data |
|----|------------|
| macOS | `~/Library/Application Support/Cursor/User/globalStorage/state.vscdb` |
| Linux | `~/.config/Cursor/User/globalStorage/state.vscdb` |
| Windows | `%APPDATA%\Cursor\User\globalStorage\state.vscdb` |

### Custom transport

```bash
# Default: stdio (for MCP clients)
swaitch

# HTTP mode
swaitch --transport http --host 0.0.0.0 --port 9000
```

## Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Clone your fork: `git clone https://github.com/yourusername/swaitch.git`
3. Install dev dependencies: `uv pip install -e ".[dev]"`
4. Create a branch: `git checkout -b feature/my-parser`
5. Make your changes
6. Run linting: `ruff check .`
7. Submit a PR

### Adding a new IDE parser

The fastest way to contribute is by adding support for a new IDE:

1. Add the IDE type to `IDEType` enum in `models.py`
2. Add data paths to `IDEPaths` in `config.py`
3. Create `parsers/my_ide.py` extending `BaseParser`
4. Register it in `server.py`'s `_build_registry()`

## License

MIT — see [LICENSE](LICENSE)

---

<div align="center">

**Built with [FastMCP v3](https://gofastmcp.com)**

[⬆ Back to top](#swaitch)

</div>
