# AgentClinic — Roadmap

Implementation is organized into **very small vertical slices**, each delivering a working, verifiable piece of the clinic.

## Phase 1: Server & Frontend Foundation
- Set up the Fastify TypeScript API server with a healthcheck endpoint (`/api/health`).
- Initialize the React + Vite TypeScript frontend and connect it to the API.

## Phase 2: SQLite Schema & Seed Data
- Initialize SQLite database connection and migration/setup script.
- Define tables for `ailments`, `therapies`, `agents`, and `appointments`.
- Seed realistic, playful sample ailments (e.g., *Prompt Whiplash*, *Context Overload*) and therapies.

## Phase 3: Ailments & Therapies Catalog
- Build the home/catalog page displaying available ailments and matching therapies.
- Add simple filtering or detail views so agents can explore relief options.

## Phase 4: Appointment Booking
- Create a booking form allowing an agent to select an ailment, choose a therapy, and pick a time slot.
- Persist bookings to SQLite and return an immediate confirmation state.

## Phase 5: Agent & Staff Dashboard
- Build the shared dashboard view for agents and clinic staff.
- Allow staff to view upcoming appointments and update appointment statuses (e.g., *Scheduled*, *In Therapy*, *Relieved*).

## Phase 6: Visual Polish & Marketing Readiness
- Refine typography, spacing, color palette, and responsive layout for modern browsers.
- Polish empty states, validation messages, and playful clinic copy.
