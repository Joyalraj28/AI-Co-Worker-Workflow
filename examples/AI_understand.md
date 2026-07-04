# AI_understand.md

This is an example file. Replace the content with verified project knowledge from your own project.

Do not store assumptions, guesses, temporary ideas, personal opinions, secrets, or unverified information in this file.

## Project Overview

Example App is a sample task management application used to demonstrate the AI Co-Worker Workflow.

## Project Goal

Help users create, update, and track tasks with a simple web interface.

## Technology Stack

- Frontend: React
- Backend: Node.js
- Database: PostgreSQL
- Styling: CSS modules

## Folder Structure

```text
src/
  components/
  pages/
  services/
  styles/
server/
  routes/
  models/
  db/
```

## Architecture

The frontend calls backend API routes through a service layer. The backend handles validation, persistence, and response formatting.

## Coding Standards

- Keep functions small and readable.
- Reuse existing components before creating new ones.
- Keep API validation close to route handlers.
- Avoid changing unrelated files.

## Database Structure

- `users` stores user accounts.
- `tasks` stores task records.
- `task_comments` stores task discussion history.

## Authentication

Authentication uses session-based login with server-side validation.

## API Structure

- `GET /api/tasks`
- `POST /api/tasks`
- `PATCH /api/tasks/:id`
- `DELETE /api/tasks/:id`

## Important Decisions

- Source code is the highest authority.
- Update this file only when verified long-term project knowledge changes.
- If this file conflicts with the current project, report the conflict before implementation.

## Known Issues

- None verified.

## Future Improvements

- Add due-date reminders.
- Add task labels.

## Verified AI Notes

- Last verified against example source structure: 2026-07-04.
