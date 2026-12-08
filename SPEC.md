# OpenCode GUI — Tauri + React Desktop Client

## Обзор
Полноценный десктоп-клиент для OpenCode с графическим интерфейсом, поддержкой персон, вложений, всех функций OpenCode CLI.

---

## Технологический стек

| Слой | Технология |
|------|------------|
| Frontend | React 18 + TypeScript + Vite |
| UI Kit | Radix UI + Tailwind CSS + Lucide Icons |
| State | Zustand + React Query (TanStack Query) |
| Backend | Tauri 2 (Rust) |
| IPC | Tauri Commands + Events |
| OpenCode API | JSON-RPC over stdio / HTTP |
| Хранилище | SQLite (tauri-plugin-sql) + файловый кэш |

---

## Архитектура

```
src/
├── main.ts                 # Tauri entry point
├── App.tsx                 # Root component
├── components/
│   ├── layout/             # Shell: Sidebar, Header, Tabs, Panels
│   ├── chat/               # Chat area: Messages, Input, Attachments
│   ├── personas/           # Persona manager modal/list
│   ├── sessions/           # Session list, worktree picker
│   ├── tools/              # Tool call visualization, approval
│   ├── settings/           # Settings panels
│   └── common/             # Buttons, Inputs, Dropdowns, Toasts
├── hooks/                  # Custom hooks (useChat, useSessions, etc.)
├── stores/                 # Zustand stores
├── services/               # OpenCode IPC, API clients
├── types/                  # Shared TypeScript types
├── utils/                  # Helpers
└── styles/                 # Global CSS, Tailwind
```

---

## Основные экраны/панели

### 1. Главное окно (Three-pane layout)
```
┌─────────────────────────────────────────────────────────────┐
│ Header: [Logo] [Session Tabs] [Model Selector] [Settings]  │
├──────────┬────────────────────────────┬────────────────────┤
│          │                            │                    │
│ Sessions │         Chat Area          │   Right Panel      │
│  List    │  - Messages                │  - Files Tree      │
│  (Left)  │  - Tool calls              │  - Git Diff        │
│          │  - Attachments             │  - Agent Logs      │
│          │  - Input + Persona picker  │  - Skills          │
│          │                            │                    │
├──────────┴────────────────────────────┴────────────────────┤
│ Status Bar: [Model] [Tokens] [Cost] [Connection] [Persona] │
└─────────────────────────────────────────────────────────────┘
```

### 2. Chat Area
- **Messages**: Streaming, Markdown, Syntax highlight, Copy buttons
- **Tool Calls**: Expandable cards с аргументами/результатом, Approve/Reject
- **Attachments**: Drag&Drop, Preview, Remove, поддерживает images, pdf, txt, code
- **Input**: Multi-line, @mentions (files, personas), Slash commands, Persona selector

### 3. Sessions Panel (Left)
- List sessions with preview, model, last message, tokens
- New session button (with persona template picker)
- Worktree selector
- Search/filter

### 4. Right Panel (Tabs)
- **Files**: Tree view, open in editor modal, create/delete/rename
- **Git**: Status, diff, commit, push/pull, branches
- **Agents**: Running sub-agents, logs, control
- **Skills**: Available/enabled skills, install new
- **Plan**: Current plan (if in plan mode)

### 5. Persona Manager (Modal)
- List: Built-in + Custom
- Create/Edit: Name, Avatar, System Prompt, Model Params (temp, top_p), Tools allowed
- Import/Export JSON
- Set as default for new chats

### 6. Settings (Modal/Tabs)
- **General**: Theme, Language, Auto-save, Startup
- **Models**: Providers (OpenRouter, Anthropic, OpenAI, Local), API Keys, Default model
- **OpenCode**: Binary path, Args, Env vars, Auto-start server
- **Personas**: Manage (redirect to Persona Manager)
- **Advanced**: Logging, Debug, Data folder, Reset

---

## Функциональность (MVP → Full)

### Phase 1: Foundation (MVP)
- [ ] Tauri + React + Vite setup
- [ ] Basic layout (3 panes, responsive)
- [ ] OpenCode connection (start/stop, health check)
- [ ] Chat: Send/Receive messages, streaming
- [ ] Sessions: List, Create, Delete, Switch
- [ ] Settings: Model config, Theme
- [ ] Personas: Basic CRUD, Select in chat

### Phase 2: Core Features
- [ ] Tool calls visualization + Approval UI
- [ ] Attachments: Drag&Drop, Preview, Base64 upload
- [ ] File Tree: Browse, Open, Edit (Monaco/CodeMirror), Create/Delete
- [ ] Git Panel: Status, Diff, Commit
- [ ] Model Selector with params (temp, max_tokens)
- [ ] Streaming tokens/cost display

### Phase 3: Advanced OpenCode Features
- [ ] Sub-agents: List, Logs, Kill
- [ ] Plan Mode UI: View/Edit plan
- [ ] Skills: List, Toggle, Install from registry
- [ ] Worktrees: List, Create, Remove, Switch
- [ ] Web Search / Web Fetch results view
- [ ] MCP Servers management

### Phase 4: Polish
- [ ] Keyboard shortcuts (Command Palette)
- [ ] Export/Import chats (JSON, Markdown)
- [ ] Themes: Custom CSS variables, Marketplace
- [ ] Notifications (native)
- [ ] Auto-update (tauri-updater)
- [ ] Onboarding wizard

---

## Данные / Типы (TypeScript)

```typescript
// types/index.ts

interface Persona {
  id: string;
  name: string;
  avatar?: string;        // emoji или URL
  systemPrompt: string;
  modelParams: ModelParams;
  allowedTools?: string[]; // пусто = все
  isBuiltIn: boolean;
  createdAt: number;
  updatedAt: number;
}

interface ModelParams {
  temperature: number;
  topP: number;
  maxTokens: number;
  presencePenalty?: number;
  frequencyPenalty?: number;
}

interface Session {
  id: string;
  title: string;
  personaId?: string;
  modelId: string;
  worktreeId?: string;
  messages: Message[];
  createdAt: number;
  updatedAt: number;
  tokenUsage: TokenUsage;
  cost: number;
}

interface Message {
  id: string;
  role: 'user' | 'assistant' | 'system' | 'tool';
  content: string | ContentBlock[];
  attachments?: Attachment[];
  toolCalls?: ToolCall[];
  toolResults?: ToolResult[];
  personaId?: string;
  modelId: string;
  timestamp: number;
  streaming?: boolean;
}

interface ContentBlock {
  type: 'text' | 'image' | 'file';
  text?: string;
  imageUrl?: string;
  fileName?: string;
  mimeType?: string;
  size?: number;
}

interface Attachment {
  id: string;
  name: string;
  mimeType: string;
  size: number;
  data: string; // base64
  previewUrl?: string;
}

interface ToolCall {
  id: string;
  name: string;
  arguments: Record<string, any>;
  status: 'pending' | 'approved' | 'rejected' | 'running' | 'done' | 'error';
  result?: any;
  error?: string;
}

interface Model {
  id: string;
  name: string;
  provider: string;
  contextLength: number;
  supportsVision: boolean;
  supportsTools: boolean;
  pricing: { input: number; output: number }; // per 1M tokens
}

interface Worktree {
  id: string;
  name: string;
  path: string;
  branch?: string;
  isCurrent: boolean;
}

interface Skill {
  id: string;
  name: string;
  description: string;
  enabled: boolean;
  version: string;
  source: 'builtin' | 'local' | 'registry';
}
```

---

## IPC / Tauri Commands

```rust
// commands.rs

// OpenCode lifecycle
#[tauri::command]
async fn opencode_start(config: OpenCodeConfig) -> Result<(), String>

#[tauri::command]
async fn opencode_stop() -> Result<(), String>

#[tauri::command]
async fn opencode_status() -> Result<OpenCodeStatus, String>

// Sessions
#[tauri::command]
async fn sessions_list() -> Result<Vec<SessionSummary>, String>

#[tauri::command]
async fn session_create(params: CreateSessionParams) -> Result<Session, String>

#[tauri::command]
async fn session_get(id: String) -> Result<Session, String>

#[tauri::command]
async fn session_delete(id: String) -> Result<(), String>

#[tauri::command]
async fn session_rename(id: String, title: String) -> Result<(), String>

// Chat
#[tauri::command]
async fn chat_send(session_id: String, input: ChatInput) -> Result<MessageStream, String>

#[tauri::command]
async fn chat_abort(session_id: String) -> Result<(), String>

#[tauri::command]
async fn tool_approve(session_id: String, tool_call_id: String, approve: bool) -> Result<(), String>

// Files
#[tauri::command]
async fn fs_list(path: String) -> Result<Vec<FileEntry>, String>

#[tauri::command]
async fn fs_read(path: String) -> Result<String, String>

#[tauri::command]
async fn fs_write(path: String, content: String) -> Result<(), String>

#[tauri::command]
async fn fs_create(path: String, is_dir: bool) -> Result<(), String>

#[tauri::command]
async fn fs_delete(path: String) -> Result<(), String>

#[tauri::command]
async fn fs_rename(old: String, new: String) -> Result<(), String>

// Git
#[tauri::command]
async fn git_status(worktree: String) -> Result<GitStatus, String>

#[tauri::command]
async fn git_diff(worktree: String, file?: String) -> Result<String, String>

#[tauri::command]
async fn git_commit(worktree: String, message: String) -> Result<(), String>

// Worktrees
#[tauri::command]
async fn worktrees_list() -> Result<Vec<Worktree>, String>

#[tauri::command]
async fn worktree_create(name: String, branch?: String) -> Result<Worktree, String>

#[tauri::command]
async fn worktree_remove(path: String, force: bool) -> Result<(), String>

// Personas
#[tauri::command]
async fn personas_list() -> Result<Vec<Persona>, String>

#[tauri::command]
async fn persona_create(persona: Persona) -> Result<Persona, String>

#[tauri::command]
async fn persona_update(id: String, persona: Partial<Persona>) -> Result<Persona, String>

#[tauri::command]
async fn persona_delete(id: String) -> Result<(), String>

// Models
#[tauri::command]
async fn models_list() -> Result<Vec<Model>, String>

#[tauri::command]
async fn models_add_provider(config: ProviderConfig) -> Result<(), String>

// Settings
#[tauri::command]
async fn settings_get() -> Result<AppSettings, String>

#[tauri::command]
async fn settings_update(settings: Partial<AppSettings>) -> Result<(), String>

// Events (Tauri Events)
/* 
  "opencode://message" - новое сообщение (streaming chunks)
  "opencode://tool_call" - вызов инструмента
  "opencode://tool_result" - результат инструмента
  "opencode://session_change" - смена сессии
  "opencode://status_change" - статус подключения
  "fs://change" - файл изменен
  "git://change" - git статус изменился
*/
```

---

## UI/UX Детали

### Тема (CSS Variables)
```css
:root {
  --bg-primary: #0d1117;
  --bg-secondary: #161b22;
  --bg-tertiary: #21262d;
  --fg-primary: #e6edf3;
  --fg-secondary: #8b949e;
  --accent: #58a6ff;
  --accent-hover: #79b8ff;
  --success: #3fb950;
  --warning: #d29922;
  --error: #f85149;
  --border: #30363d;
  --radius: 8px;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
  --font-sans: 'Inter', system-ui, sans-serif;
  --shadow: 0 4px 12px rgba(0,0,0,0.4);
  --transition: 150ms ease;
}

[data-theme="light"] {
  --bg-primary: #ffffff;
  --bg-secondary: #f6f8fa;
  --bg-tertiary: #eaeef2;
  --fg-primary: #1f2328;
  --fg-secondary: #656d76;
  --border: #d0d7de;
  --shadow: 0 4px 12px rgba(0,0,0,0.1);
}
```

### Компоненты
- **MessageBubble**: Role badge, Avatar (persona), Content (MDX), ToolCalls, Copy, Regenerate, Branch
- **ToolCallCard**: Collapsible, Syntax-highlighted args/result, Approve/Reject buttons, Spinner
- **AttachmentChip**: Thumbnail (images), Icon (files), Name, Size, Remove
- **ModelSelector**: Searchable, Grouped by provider, Shows context/price/vision badges
- **PersonaPicker**: Avatar + Name, Tooltip with prompt preview, "New Persona" action
- **FileTree**: Virtualized, Context menu, Drag&Drop, Inline rename
- **CommandPalette**: Cmd+K, Fuzzy search, Actions + Navigation

### Горячие клавиши
| Комбинация | Действие |
|------------|----------|
| `Cmd/Ctrl + N` | Новый чат |
| `Cmd/Ctrl + Shift + P` | Command Palette |
| `Cmd/Ctrl + K` | Быстрое переключение сессий |
| `Cmd/Ctrl + B` | Toggle Sidebar |
| `Cmd/Ctrl + Shift + B` | Toggle Right Panel |
| `Cmd/Ctrl + ,` | Settings |
| `Cmd/Ctrl + Enter` | Send message |
| `Shift + Enter` | New line in input |
| `Esc` | Abort streaming / Close modal |
| `Cmd/Ctrl + 1-9` | Switch tabs in right panel |

---

## Конфигурация OpenCode

```toml
# opencode.toml (managed by app)
[server]
host = "127.0.0.1"
port = 0  # random

[model]
provider = "openrouter"
model = "nvidia/nemotron-3-ultra-550b-a55b:free"
temperature = 0.7
max_tokens = 8192

[personas]
default = "senior-dev"
auto_apply = true

[ui]
theme = "dark"
language = "ru"
font_size = 14
```

---

## Безопасность

- API Keys: Tauri Keyring (Encrypted storage)
- File Access: Scoped to workspace + explicit user permission
- Shell Commands: Confirmation dialog with preview
- IPC: Capability-based (tauri permissions)
- CSP: Strict, no inline scripts

---

## Сборка и Дистрибуция

```bash
# Dev
pnpm tauri dev

# Build
pnpm tauri build

# Output
# - .msi / .exe (Windows)
# - .dmg / .app (macOS)
# - .AppImage / .deb / .rpm (Linux)
```

---

## Зависимости (package.json)

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "zustand": "^4.5.0",
    "@tanstack/react-query": "^5.0.0",
    "@radix-ui/react-*": "latest",
    "tailwindcss": "^3.4.0",
    "lucide-react": "^0.400.0",
    "monaco-editor": "^0.47.0",
    "markdown-it": "^14.0.0",
    "highlight.js": "^11.9.0",
    "date-fns": "^3.6.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.2.0"
  },
  "devDependencies": {
    "@tauri-apps/cli": "^2.0.0",
    "@tauri-apps/api": "^2.0.0",
    "vite": "^5.0.0",
    "typescript": "^5.3.0",
    "@types/react": "^18.2.0"
  }
}
```

---

## Roadmap / Milestones

| Milestone | Target | Deliverable |
|-----------|--------|-------------|
| M1: Foundation | Week 1-2 | Running Tauri app, basic chat, sessions |
| M2: Core UI | Week 3-4 | File tree, Git, Tool calls, Attachments |
| M3: Personas & Models | Week 5 | Full persona manager, model selector |
| M4: Advanced Features | Week 6-7 | Sub-agents, Skills, Worktrees, Plan mode |
| M5: Polish & Release | Week 8 | Shortcuts, Themes, Export, Build config |

---

## Начало работы

```bash
cd /home/kostya/NEW_OPENCODE_GUI
pnpm create tauri-app@latest . --template react-ts
# Настроить tailwind, radix, zustand, react-query
# Реализовать по фазам
```

---

*Документ будет обновляться по ходу разработки.*