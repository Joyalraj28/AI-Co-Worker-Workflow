# AI Co-Worker Workflow

A practical workflow for working with AI coding agents and chat-based AI assistants while keeping the developer in control.

![AI Co-Worker Workflow overview](assets/ai-co-worker-overview.png)

This project provides a reusable prompt and documentation structure for AI-assisted software development. It focuses on verified project knowledge, clear change history, learning while building, and safe continuation between different AI tools.

## Purpose

The AI Co-Worker Workflow helps developers use AI as a project co-worker instead of treating it as a simple code generator.

It is designed to:

- Improve coding skills while using AI.
- Maintain verified project knowledge.
- Track actual AI-assisted code changes.
- Reduce incorrect assumptions across AI sessions.
- Verify source code before implementation.
- Support reliable AI-to-AI project continuation.

## Main Features

- AI co-worker prompt for coding agents.
- Chat-only assistant prompt for tools that cannot edit files directly.
- Command tags such as `//Plan`, `//Verify`, `//Implement`, and `//Review`.
- `AI_understand.md` for verified project knowledge only.
- `AI_log.log` for actual code modifications and project history.
- AI Knowledge Verification before implementation.
- AI Model Handoff for continuing work across multiple AI tools.
- Example project knowledge and log files.

## Repository Contents

```text
.
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   └── AI-Co-Worker-Workflow.docx
├── examples/
│   ├── AI_understand.md
│   └── AI_log.log
└── assets/
    └── extracted document images and diagrams
```

## How To Use The AI Co-Worker Prompt

1. Copy the AI Co-Worker Prompt from the document in `docs/`.
2. Paste it into your AI coding agent or chat assistant.
3. Replace the project title and project path placeholders.
4. Ask the AI to read `AI_understand.md` and `AI_log.log` when they exist.
5. Use the correct command tag for the task:
   - `//Doubt` for questions only.
   - `//Learn` for learning.
   - `//Plan` for implementation planning.
   - `//Verify` for checking project knowledge before implementation.
   - `//Implement` for code changes.
   - `//Review` for code review.
6. Before implementation, require the AI to verify current source code.
7. After implementation, update `AI_log.log`.
8. Update `AI_understand.md` only when verified long-term project knowledge changes.

## AI_understand.md

`AI_understand.md` stores verified project knowledge only.

Use it for stable information such as:

- Project overview.
- Project goal.
- Technology stack.
- Folder structure.
- Architecture.
- Coding standards.
- Database structure.
- Authentication.
- API structure.
- Environment variables.
- Important decisions.
- Verified project discoveries.

Do not store:

- Assumptions.
- Guesses.
- Temporary ideas.
- Personal opinions.
- Unverified information.

Current source code is always the highest authority. If `AI_understand.md` conflicts with the project, report the conflict before making changes.

## AI_log.log

`AI_log.log` stores actual code modifications and related project history.

Use it to record:

- Date and time.
- Change description.
- Files changed.
- Line numbers when useful.
- Short implementation summary.

Do not use it for:

- Questions.
- Planning-only discussions.
- Reviews without modifications.
- Learning sessions.
- Unverified notes.

## AI Knowledge Verification

Before implementation, every AI model should verify project knowledge against the current source code.

Recommended verification flow:

1. Read `AI_understand.md`.
2. Read `AI_log.log`.
3. Inspect the current source files required for the task.
4. Compare documentation with the real project.
5. Report conflicts, stale notes, or missing information.
6. Continue only after verification.

This prevents incorrect assumptions from becoming code changes.

## AI Model Handoff

The workflow supports safe continuation across multiple AI tools. When one AI session ends and another begins, the next model should not rely on memory or assumptions.

Each model should:

1. Read `AI_understand.md`.
2. Read `AI_log.log`.
3. Verify important knowledge against the current source code.
4. Report conflicts before implementation.
5. Continue only after verification.

This allows reliable AI-to-AI project continuation without passing incorrect assumptions between sessions.

## Supported AI Tools

This workflow can be used with:

- Claude Code
- Codex
- Cursor
- Gemini CLI
- Aider
- ChatGPT

It can also be adapted for other coding agents and chat-based AI assistants.

## Privacy And Independence Disclaimer

This is an independent personal open-source project.

It is provided for educational and productivity purposes.

It does not represent any employer, company, or organization.

Do not publish private project files, account details, environment variables, credentials, personal emails, company details, or hidden document metadata when adapting this workflow.

## License

MIT License is recommended for this project because it is simple, permissive, and suitable for educational open-source workflow documentation.

See `LICENSE`.
