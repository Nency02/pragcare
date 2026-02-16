# MaatraShield – Smart Pregnancy Monitoring & Emergency Alert System

MaatraShield is a Progressive Web Application prototype that helps expectant mothers log daily health updates, receive risk insights, and keep their families informed. Everything now runs fully in the browser: authentication, health data, and alerts are persisted with `localStorage`, while an optional chatbot endpoint can provide guided advice.

## Tech Stack

- React (Vite) + TypeScript
- Tailwind CSS for the design system
- React Router, Context API, and React Hook Form
- Local storage data engine that simulates the original backend flows
- Optional chatbot API (`VITE_CHAT_URL`, defaults to `http://127.0.0.1:8081/chat`)

## Key Features

- Patient and family roles with local session storage (no external auth server)
- Patient dashboard for health logs, risk scoring, SOS trigger, reminders, and the new chatbot assistant
- Family dashboard showing risk status, activity history, and emergency alerts
- Push notification opt-in (works when a public VAPID key is supplied)
- Risk scoring logic and emergency records preserved locally so the experience works offline

## Project Structure

```
frontend/   # React PWA
.github/    # Copilot workflow instructions
```

## Prerequisites

- Node.js 18+
- npm 9+

## Setup

1. Install frontend dependencies:

  ```bash
  cd frontend
  npm install
  ```

2. Copy `.env.example` to `.env` inside `frontend/` and adjust values:
  - `VITE_CHAT_URL` – chatbot endpoint (defaults to `http://127.0.0.1:8081/chat`)
  - `VITE_PUBLIC_VAPID_KEY` – optional VAPID key if you run a push gateway

3. (Optional) Clear previous demo data with the browser dev tools by removing the following keys: `maatreshield.user`, `maatreshield.token`, `maatreshield.localBackend`.

## Running Locally

```bash
cd frontend
npm run dev
```

Vite serves the app on `http://localhost:5173`. The chatbot card calls `VITE_CHAT_URL` directly from the browser—ensure your chatbot API allows CORS from the origin if you host it elsewhere.

## Environment Variables

| Location      | Variable                | Description                                            |
|---------------|-------------------------|--------------------------------------------------------|
| frontend/.env | `VITE_CHAT_URL`         | Chatbot POST endpoint (defaults to local API)          |
| frontend/.env | `VITE_PUBLIC_VAPID_KEY` | Public VAPID key for push notifications (optional)     |

## Chatbot Contract

The frontend sends a `POST` request with `{ "message": "..." }` to the configured chatbot endpoint. It expects a JSON response shaped like:

```json
{
  "message": "assistant reply",
  "risk_assessment": "optional risk summary",
  "stage": "optional pregnancy stage context",
  "follow_up": "optional next steps"
}
```

Any missing fields simply render as plain assistant text.

## Risk Scoring Logic

```
score = 0
if systolic > 140 or diastolic > 90: +3
if headache == Severe: +2
if swelling: +2
if fetal movement == Reduced: +3
if vision problems: +2

0-2  -> LOW
3-5  -> MODERATE
6+   -> HIGH
```

Health logs, computed risk, and emergency alerts are persisted inside `localStorage` to simulate a full backend workflow.

## Building for Production

```bash
cd frontend
npm run build
```

Static assets are emitted to `frontend/dist`. You can deploy them to any static host; just make sure the chatbot endpoint configured via `VITE_CHAT_URL` is reachable from the deployed origin.

## Resetting Demo Data

Open your browser dev tools and remove the following keys from `localStorage`:

- `maatreshield.localBackend`
- `maatreshield.user`
- `maatreshield.token`

Refreshing the page afterwards starts with a clean state. The reset button inside the chatbot only clears the current conversation transcript.
