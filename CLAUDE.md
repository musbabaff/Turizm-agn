# CLAUDE.md — Turizm-agn (Tourism Agency)

This file provides guidance for AI assistants (Claude Code and similar) working in this repository. Keep it updated as the project evolves.

---

## Project Overview

**Turizm-agn** is a Tourism Agency web application. The project is in its initial setup phase — no source code has been committed yet. This document establishes conventions and workflows to follow as development begins.

- **Repository**: `musbabaff/Turizm-agn`
- **Domain**: Travel & Tourism
- **Status**: Early / bootstrapping

---

## Repository Structure (Planned)

As the project develops, the expected structure is:

```
Turizm-agn/
├── CLAUDE.md              # This file
├── README.md              # User-facing documentation
├── .gitignore
├── .env.example           # Environment variable template (never commit .env)
├── src/                   # Main application source
│   ├── components/        # Reusable UI components
│   ├── pages/             # Page-level components / routes
│   ├── services/          # API calls and external integrations
│   ├── models/            # Data models / types
│   ├── utils/             # Shared utility functions
│   └── assets/            # Images, fonts, static files
├── tests/                 # Test files mirroring src/ structure
├── public/                # Static public assets
└── docs/                  # Additional documentation
```

Update this section once the actual stack and structure are established.

---

## Tech Stack

> **To be determined.** Update this section once the stack is decided.

Likely candidates for a tourism agency platform:
- **Frontend**: React / Next.js or Vue / Nuxt
- **Backend**: Node.js (Express/Fastify) or Python (Django/FastAPI)
- **Database**: PostgreSQL (preferred for relational travel data) or MongoDB
- **Styling**: Tailwind CSS or CSS Modules
- **Authentication**: JWT / OAuth2
- **Deployment**: Docker + cloud provider (AWS / GCP / Azure / Vercel)

---

## Development Workflow

### Branching Strategy

- `main` — production-ready code only; never commit directly
- `develop` — integration branch for features
- `feature/<short-description>` — individual feature work
- `fix/<short-description>` — bug fixes
- `claude/<task-description>` — branches created by Claude Code sessions

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
```
feat(tours): add tour listing page with filters
fix(auth): resolve token expiry handling on refresh
docs: update CLAUDE.md with actual tech stack
```

### Pull Requests

- Keep PRs focused — one feature or fix per PR
- Add a clear description of what changed and why
- All PRs require at least one review before merging to `main`
- Link related issues in the PR description

---

## Key Conventions

### Code Style

- Use consistent formatting enforced by the project linter (ESLint/Prettier for JS, Black/Ruff for Python — confirm once stack is chosen)
- Run the formatter before committing; do not commit unformatted code
- Prefer explicit over implicit; avoid magic numbers/strings — use named constants

### Environment Variables

- Never commit `.env` files — only commit `.env.example` with placeholder values
- Document every new environment variable in `.env.example` with a comment explaining its purpose
- Required variables for local dev must be documented in README.md

### Secrets & Security

- No credentials, API keys, or tokens in source code or commit history
- Validate all user inputs at API boundaries
- Use parameterized queries — never build SQL strings from user input
- Keep dependencies updated; address security advisories promptly

### Testing

- Write tests for all new business logic
- Tests live in `tests/` mirroring the `src/` directory structure
- Aim for meaningful coverage on critical paths (booking, payment, auth) over arbitrary % targets
- Run tests before pushing: `npm test` / `pytest` (update once stack is confirmed)

---

## Domain Knowledge — Tourism Agency

Key entities in the domain that the codebase will likely model:

| Entity | Description |
|--------|-------------|
| `Tour` | A travel package with itinerary, price, availability |
| `Destination` | A travel location (city, country, region) |
| `Booking` | A customer reservation for a tour |
| `Customer` / `User` | Registered users who browse and book tours |
| `Guide` | Tour guides assigned to tours |
| `Review` | Customer reviews and ratings for tours |
| `Payment` | Payment records linked to bookings |

Business rules to be aware of:
- Booking availability must be checked atomically (race conditions matter)
- Prices may vary by season, group size, or promotional codes
- Cancellation policies differ per tour and must be clearly surfaced
- Multi-currency support may be required

---

## Commands Reference

> Update this section with actual commands once the project is set up.

```bash
# Install dependencies
npm install          # or: pip install -r requirements.txt

# Start development server
npm run dev          # or: python manage.py runserver

# Run tests
npm test             # or: pytest

# Lint & format
npm run lint
npm run format

# Build for production
npm run build

# Database migrations
npm run migrate      # or: python manage.py migrate
```

---

## AI Assistant Guidelines

When working in this repository:

1. **Read before modifying** — always read a file before editing it; understand the surrounding context
2. **Minimal changes** — make only what the task requires; do not refactor unrelated code
3. **No speculative features** — implement what is asked, not what might be needed someday
4. **Check for existing patterns** — search the codebase for similar implementations before writing new ones
5. **Security by default** — flag any security concerns immediately; never silently write insecure code
6. **Update this file** — when the stack, structure, or conventions change, update CLAUDE.md accordingly
7. **Commit to correct branch** — always develop on the branch specified for the session; never push directly to `main`
8. **Environment variables** — if new env vars are needed, update `.env.example` and document them
9. **Test new logic** — write or update tests for any business logic changes

---

## Getting Help

- Project issues: use GitHub Issues on `musbabaff/Turizm-agn`
- For Claude Code questions: run `/help` in the CLI or visit the [Claude Code documentation](https://docs.anthropic.com/claude-code)
- Report Claude Code bugs: [anthropics/claude-code](https://github.com/anthropics/claude-code/issues)
