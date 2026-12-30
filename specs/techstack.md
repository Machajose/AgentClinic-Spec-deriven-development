# AgentClinic — Tech Stack

## Core Architecture
AgentClinic uses a **React + Vite** single-page application (SPA) frontend paired with a **server-side TypeScript** REST API, backed by **SQLite** for local, zero-config persistence.

## Recommended Backend Framework: Fastify
For the server-side TypeScript API, **Fastify** is recommended over Express or NestJS:
- **First-class TypeScript support:** Strong typing for routes, request/response payloads, and plugins out of the box.
- **Lightweight & fast:** Minimal boilerplate (unlike NestJS) while offering built-in JSON schema validation and structured logging.
- **Clean separation:** Ideal for serving a JSON API to the React + Vite frontend and serving static production assets.

## Stack Choices
- **Frontend:** React + Vite (TypeScript) for a responsive, modern-browser dashboard and booking UI.
- **Styling:** Modern CSS (e.g., Tailwind CSS or clean CSS Modules) for an attractive, approachable clinic interface.
- **Backend:** Node.js + **Fastify** (TypeScript, `strict: true`) exposing a typed REST API.
- **Database:** **SQLite** (e.g., `better-sqlite3`) for fast, file-based relational storage of ailments, therapies, agents, and appointments.
- **Validation & Testing:** Type-safe validation (e.g., `zod` or Fastify schemas) and lightweight automated tests (e.g., `vitest` or `node:test`).

## Rationale
- **Engineering (Mary):** TypeScript end-to-end (React + Fastify + SQLite) is a popular, reliable stack with shared types between frontend and backend.
- **Marketing (Steve):** React + Vite enables a polished, interactive UI that works smoothly in modern browsers.
- **Demo & Learning Friendly:** Clear client/server boundary without heavy enterprise overhead.
