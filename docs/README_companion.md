# README Companion Overview

This companion document is designed to make it easier to review the high-level contents of the main `README.md` in real time. Each section points back to the corresponding portion of the primary README so feedback can be given quickly without scrolling through the entire file.

## Feature Highlights
- **Casino Rooms** – Token ranges for Bronze, Silver, and Gold battles, plus notes about real-time status updates.
- **Authentication & Tokens** – Telegram Web App login, prize delivery, and the current mock Solana token exchange.
- **Gameplay Mechanics** – Weighted winner selection, room-specific prize links, and WebSocket-powered updates.
- **PWA Experience** – Responsive layout, installability, offline support, and Tailwind-driven styling.

## Technology Stack
- **Backend** – FastAPI service connected to MongoDB, Telegram Bot API, and Socket/WebSocket support.
- **Frontend** – React application styled with Tailwind CSS and Shadcn UI, using WebSockets for live data.

## Setup Flow
1. Install backend dependencies from `backend/requirements.txt`.
2. Install frontend dependencies with `yarn` inside `frontend`.
3. Configure environment variables via `.env` files in both projects.
4. Restart services (e.g., `sudo supervisorctl restart all`).

## Configuration Keys
- **Backend** – `MONGO_URL`, `TELEGRAM_BOT_TOKEN`, `DB_NAME`.
- **Frontend** – `REACT_APP_BACKEND_URL`.

## API Surface
- `/api/auth/*` – Authentication endpoints.
- `/api/rooms/*` – Room creation and management.
- `/api/tokens/*` – Token-related operations.
- `/api/prizes/*` – Prize delivery and tracking.
- `/api/history/*` – Game history retrieval.

## Project Status Snapshot
- **Completed** – Telegram authentication, betting rooms, real-time communication, PWA functionality, mock Solana integration, prize delivery.
- **Pending** – Live Solana payment detection and blockchain monitoring.

## Collaboration & Licensing
- Private development only; contact the maintainer for access.
- Licensed under a private, all-rights-reserved agreement.
