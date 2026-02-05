# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It allows users to describe components in natural language, generates React code via Claude AI, and displays it in a live preview using a virtual file system (no files written to disk).

**Tech Stack:**
- Next.js 15 (App Router) with React 19
- TypeScript
- Tailwind CSS v4
- Prisma with SQLite
- Anthropic Claude AI (Haiku 4.5)
- Vercel AI SDK with streaming and tool calling
- Vitest for testing
- Monaco Editor for code editing

## Development Commands

```bash
# First-time setup (installs deps, generates Prisma client, runs migrations)
npm run setup

# Development server (uses Turbopack, requires node-compat.cjs for Node polyfills)
npm run dev

# Run development server in background with logs
npm run dev:daemon

# Build for production
npm run build

# Start production server
npm run start

# Run linter
npm run lint

# Run tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run specific test file
npm test -- path/to/test.test.tsx

# Reset database (WARNING: deletes all data)
npm run db:reset
```

## Architecture

### Virtual File System

The core innovation is a client-side virtual file system (`src/lib/file-system.ts`) that stores files in memory without touching disk:

- **VirtualFileSystem class**: Implements file operations (create, read, update, delete, rename) on an in-memory tree structure
- **FileNode interface**: Represents files and directories with `type`, `name`, `path`, `content`, and `children`
- **Serialization**: Converts to/from JSON for database persistence and network transfer
- Files are normalized to always start with `/` and use absolute paths

### Context Providers

Two main React contexts manage application state:

**FileSystemContext** (`src/lib/contexts/file-system-context.tsx`):
- Wraps VirtualFileSystem instance
- Manages selected file state
- Handles tool calls from AI (file creation, updates, renames, deletes)
- Provides `refreshTrigger` to force UI updates
- Automatically selects `/App.jsx` on load if available

**ChatContext** (`src/lib/contexts/chat-context.tsx`):
- Uses Vercel AI SDK's `useChat` hook for streaming
- Sends serialized file system state with each request
- Intercepts tool calls via `onToolCall` callback
- Tracks anonymous user work in localStorage for later project save

### AI Integration & Tool Calling

The `/api/chat` route (`src/app/api/chat/route.ts`) handles AI interactions:

1. Receives messages and serialized file system
2. Reconstructs VirtualFileSystem from serialized data
3. Uses `streamText` from Vercel AI SDK with Claude Haiku 4.5
4. Provides two tools to the AI:
   - **str_replace_editor**: Create, view, and edit files (string replacement, insert at line)
   - **file_manager**: Rename/move and delete files/directories
5. On completion, saves messages and file system to database if user is authenticated

**Tool Implementations:**
- `src/lib/tools/str-replace.ts`: Wraps VirtualFileSystem methods for file editing
- `src/lib/tools/file-manager.ts`: Wraps rename and delete operations

**System Prompt** (`src/lib/prompts/generation.tsx`):
- Instructs AI to create React components with Tailwind CSS
- Requires `/App.jsx` as entry point with default export
- Uses `@/` import alias for local files
- No HTML files (App.jsx is the entry point)

### Mock Provider

When `ANTHROPIC_API_KEY` is not set, a `MockLanguageModel` (`src/lib/provider.ts`) generates static responses:
- Simulates streaming with character-by-character delays
- Creates basic Counter/Form/Card components based on user prompt keywords
- Performs 3-4 tool calls to demonstrate the flow
- Useful for development without API costs

### Live Preview System

The preview transforms code in real-time using Babel and ES modules:

**JSX Transformation** (`src/lib/transform/jsx-transformer.ts`):
1. Transforms JSX/TSX to JavaScript using `@babel/standalone`
2. Detects and removes CSS imports (collected separately)
3. Creates Blob URLs for each transformed file
4. Builds an import map mapping file paths and `@/` aliases to Blob URLs
5. Handles third-party packages via esm.sh CDN
6. Collects syntax errors per file

**Preview HTML** (`createPreviewHTML` function):
- Generates standalone HTML with Tailwind CDN
- Includes import map as `<script type="importmap">`
- Injects collected CSS styles
- Displays syntax errors with file paths and line numbers
- Uses React Error Boundary to catch runtime errors
- Dynamically imports `/App.jsx` as entry point

**PreviewFrame** (`src/components/preview/PreviewFrame.tsx`):
- Renders preview HTML in an iframe with `srcDoc`
- Refreshes on file system changes
- Displays loading state during transforms

### Database Schema

**User model:**
- `id`, `email`, `password` (bcrypt hashed), timestamps
- One-to-many relationship with Projects

**Project model:**
- `id`, `name`, `userId` (optional for anonymous), timestamps
- `messages`: JSON stringified array of chat messages
- `data`: JSON stringified VirtualFileSystem state
- Cascade delete when user is deleted

**Prisma Client:** Generated to `src/generated/prisma` (custom output path)

### Authentication

JWT-based auth using `jose` library (`src/lib/auth.ts`):
- **createSession**: Creates JWT with 7-day expiration, sets HttpOnly cookie
- **getSession**: Verifies JWT from cookie (server-side)
- **verifySession**: Verifies JWT from request (middleware)
- **deleteSession**: Removes auth cookie
- Middleware (`src/middleware.ts`) protects project routes

Anonymous users can work locally; their work is tracked in localStorage (`src/lib/anon-work-tracker.ts`) and can be saved when they sign up.

### File Structure

```
src/
├── actions/           # Server actions (create-project, get-projects, get-project)
├── app/               # Next.js App Router pages and API routes
│   ├── api/chat/      # AI streaming endpoint
│   ├── [projectId]/   # Dynamic project page
│   └── page.tsx       # Homepage
├── components/
│   ├── auth/          # SignInForm, SignUpForm, AuthDialog
│   ├── chat/          # ChatInterface, MessageList, MessageInput, MarkdownRenderer
│   ├── editor/        # FileTree, CodeEditor (Monaco)
│   ├── preview/       # PreviewFrame
│   └── ui/            # Radix UI components (button, dialog, tabs, etc.)
├── hooks/             # useAuth custom hook
├── lib/
│   ├── contexts/      # FileSystemContext, ChatContext
│   ├── prompts/       # System prompts for AI
│   ├── tools/         # AI tool implementations
│   ├── transform/     # JSX transformation and import map generation
│   ├── auth.ts        # JWT authentication
│   ├── file-system.ts # Virtual file system implementation
│   ├── prisma.ts      # Prisma client singleton
│   └── provider.ts    # AI provider (Anthropic or Mock)
└── middleware.ts      # Route protection
```

## Important Implementation Notes

### Import Alias Behavior

The project uses `@/` as an import alias pointing to the root `/` directory:
- AI-generated code uses `import X from '@/components/X'`
- Import map creates multiple entries: `/path`, `path`, `@/path`, `@/path` (with and without extensions)
- Works for both `.jsx` and `.tsx` files

### Node.js Compatibility

The `node-compat.cjs` file provides Node.js polyfills required by some dependencies. All dev/build/start scripts use `NODE_OPTIONS='--require ./node-compat.cjs'`.

### Testing Conventions

- Tests use Vitest with jsdom environment
- Test files located in `__tests__/` directories next to source files
- Use `@testing-library/react` for component tests
- Path aliases (`@/`) work in tests via `vite-tsconfig-paths`

### File System Operations

When working with the virtual file system:
- Always use absolute paths starting with `/`
- Paths are normalized automatically (multiple slashes, trailing slashes)
- Creating a file automatically creates parent directories
- Deleting a directory recursively deletes all children
- Renaming creates parent directories for destination

### AI Tool Responses

Tools return strings, not structured objects:
- `str_replace_editor` returns success/error messages
- `file_manager` returns JSON objects with `success`, `message`, and `error` fields
- Tool execution is synchronous within the VirtualFileSystem

### Database Migrations

Prisma migrations are in `prisma/migrations/`. Key migrations:
1. Initial schema with User and Project
2. Made userId optional for anonymous users
3. Moved file system data from separate table into Project.data JSON column

Run `npx prisma generate` after schema changes and `npx prisma migrate dev` to create migrations.
