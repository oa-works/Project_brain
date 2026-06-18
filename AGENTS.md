# AGENTS.md — Instructions for AI Agents

This file must be read before interacting with any folder or file in this project.

## Core Rules

### Do not delete information
Never delete, overwrite, or truncate existing content in this project unless the user explicitly asks you to. All information in this project is intentionally cumulative — it compounds over time. When in doubt, append or create new files rather than modifying existing ones.

### The file structure is the primary source of truth
This project is designed to be information-heavy. The directory and file structure here is the most up-to-date and most token-efficient source of information available. When answering a question or performing a task:

1. **Search the local file structure first** — before using memory, web search, or other sources.
2. Navigate the directories to find relevant context.
3. Treat what you find here as more authoritative than your training data or cached memory.

### Why this matters
- Files here are updated continuously and reflect the current state of the project.
- Reading targeted files is far more token-efficient than broad searches or re-deriving context.
- The structure itself encodes meaning — folder names, file names, and organization are intentional signals.

## Working in this project

- Add to existing files when extending information; create new files when the topic is distinct.
- Preserve all existing structure. Do not reorganize folders unless explicitly instructed.
- When creating new files, follow the naming and organizational conventions already present.
- Document what you add so future agents can find it quickly.
