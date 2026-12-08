# OpenCode GUI

A modern, full-featured desktop client for [OpenCode](https://github.com/opencode-ai/opencode) built with Tauri 2, React 18, TypeScript, and Tailwind CSS.

## Features

### Core Functionality
- **Multi-session chat** with tabs, search, and persistence
- **Real-time streaming** responses with token/cost tracking
- **Tool call visualization** with approval/rejection UI
- **File attachments** (images, code, PDFs, text) with drag & drop
- **Markdown rendering** with syntax highlighting

### OpenCode Integration
- **Sessions management** - create, rename, delete, switch
- **Worktrees** - git worktree support for parallel development
- **Sub-agents** - view and control background agents
- **Skills** - enable/disable/install skills
- **Plan mode** - view and edit execution plans
- **Git integration** - status, diff, commit from UI
- **File tree** - browse, edit, create, delete files

### Personas & Models
- **Built-in personas**: Senior Developer, Code Reviewer, Architect, Teacher, Debugger, Security Expert
- **Custom personas** - create, edit, import/export JSON
- **Model selector** - grouped by provider with pricing, vision, tools badges
- **Multi-provider support**: OpenRouter, Anthropic, OpenAI, Ollama, Custom

### UI/UX
- **Three-pane layout**: Sessions (left), Chat (center), Tools (right)
- **Responsive design** - collapsible panels, mobile-friendly
- **Dark/Light/System themes** with CSS variables
- **Keyboard shortcuts** - Command palette (⌘K), quick navigation
- **Command palette** - fuzzy search for all actions
- **Toast notifications** - success, error, info, loading states

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18 + TypeScript + Vite |
| UI Kit | Radix UI + Tailwind CSS + Lucide Icons |
| State | Zustand + TanStack Query |
| Desktop | Tauri 2 (Rust) |
| IPC | Tauri Commands + Events |
| Database | SQLite (tauri-plugin-sql) |
| Editor | Monaco Editor |

## Project Structure

```
src/
├── main.tsx                 # Entry point
├── App.tsx                  # Root component
├── components/
│   ├── layout/              # Header, Sidebar, RightPanel, SessionTabs, etc.
│   ├── chat/                # Message, MessageInput, ModelSelector, PersonaSelector, etc.
│   ├── settings/            # SettingsModal
│   ├── personas/            # PersonasModal
│   ├── ui/                  # Button, Input, Tabs, DropdownMenu, Select, etc.
│   └── CommandPalette.tsx
├── hooks/                   # Custom React hooks
├── stores/                  # Zustand stores (sessions, chat, personas, models, etc.)
├── services/                # OpenCode IPC, models, utilities
├── types/                   # TypeScript type definitions
├── utils/                   # Helper functions
└── styles/                  # Global CSS, Tailwind

src-tauri/
├── src/
│   ├── main.rs              # Tauri entry point
│   ├── commands.rs          # Tauri commands (all OpenCode functionality)
│   ├── database.rs          # SQLite migrations
│   ├── opencode.rs          # OpenCode process management
│   ├── models.rs            # Rust models
│   └── events.rs            # Event emitters
├── Cargo.toml
└── tauri.conf.json
```

## Getting Started

### Prerequisites
- Node.js 18+ and pnpm
- Rust 1.70+
- Tauri CLI: `cargo install tauri-cli`
- OpenCode binary in PATH

### Development

```bash
# Install dependencies
pnpm install

# Start development server
pnpm tauri dev

# Or run frontend only
pnpm dev
```

### Build

```bash
# Build for current platform
pnpm tauri build

# Output locations:
# - Windows: .msi / .exe
# - macOS: .dmg / .app
# - Linux: .AppImage / .deb / .rpm
```

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘N` | New session |
| `⌘K` | Command palette |
| `⌘B` | Toggle sidebar |
| `⌘⇧B` | Toggle right panel |
| `⌘,` | Settings |
| `⌘Enter` | Send message |
| `Shift+Enter` | New line in input |
| `Esc` | Close modal / Abort streaming |

## Configuration

Settings are stored in SQLite database at:
- Linux: `~/.local/share/opencode-gui/opencode.db`
- macOS: `~/Library/Application Support/opencode-gui/opencode.db`
- Windows: `%APPDATA%\opencode-gui\opencode.db`

### OpenCode Binary
Configure in Settings → OpenCode:
- Binary path (default: `opencode`)
- Arguments
- Environment variables

### Models & Providers
Add API keys in Settings → Providers:
- OpenRouter (default, free models available)
- Anthropic
- OpenAI
- Ollama (local)
- Custom endpoints

## Personas

Built-in personas are available out of the box. Create custom personas in the Personas modal (⌘P or via command palette).

Each persona has:
- Name & avatar (emoji)
- System prompt
- Model parameters (temperature, top-p, max tokens, penalties)
- Allowed tools (optional)

Import/export personas as JSON for sharing.

## Architecture

### Frontend State (Zustand)
- `useSessionsStore` - sessions list, current session
- `useChatStore` - messages, attachments, streaming state
- `usePersonasStore` - personas list, active persona
- `useModelsStore` - models, providers, selected model
- `useWorktreesStore` - git worktrees
- `useSkillsStore` - skills list
- `useUIStore` - panel visibility, tabs, theme
- `useSettingsStore` - app settings
- `useOpenCodeStore` - connection status, git status, tool calls
- `useFileTreeStore` - file tree expansion/selection

### Backend (Rust/Tauri)
- SQLite database with migrations
- OpenCode process management (stdio JSON-RPC)
- File system operations
- Git operations (git2)
- Tauri commands for all functionality

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run `pnpm lint` and `pnpm format`
5. Submit a PR

## License

MIT License - see LICENSE file for details.

## Acknowledgments

- [OpenCode](https://github.com/opencode-ai/opencode) - The amazing AI coding agent
- [Tauri](https://tauri.app/) - For the excellent desktop framework
- [Radix UI](https://www.radix-ui.com/) - Accessible component primitives
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- [Lucide](https://lucide.dev/) - Beautiful icons