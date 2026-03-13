# CommitCoach - AI Commit Checker

CommitCoach is a VS Code/Cursor extension plus backend API that analyzes **only staged Git changes** with an LLM and highlights issues in the editor before committing.

## Features

- Checks only `git diff --cached` (staged changes).
- Sends added lines (or suspicious added lines) to an AI backend.
- Highlights issues (debug logs, secrets, TODOs, commented-out code) as diagnostics.

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Run the backend server:

```bash
npm run server
```

3. In VS Code/Cursor, run the extension in a development host and execute:

- **Command Palette** → `CommitCoach: Check Commit`

Make sure you have staged changes (`git add ...`) before running the command.

## Configuration

- `commitCoach.serverUrl`: Backend API base URL (default `http://localhost:4000`).
- `commitCoach.apiKey`: Optional API key sent as `Authorization: Bearer <apiKey>`.
- `commitCoach.useLocalPreFilter`: If enabled, only suspicious lines are sent to AI.

