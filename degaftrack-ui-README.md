# DegafTrack UI

Frontend (Angular) for **DegafTrack** — a full-stack IT support ticketing system. This app provides the user interface for registration/login, ticket management, dashboards, and real-time support messaging, backed by the `user-service` Spring Boot API.

> Status: 🚧 In active development — currently in **Phase 1 (Environment Setup & Project Foundation)** / **Phase 3 (Angular Frontend — UI & Forms)** of the build roadmap. Only the default Angular scaffold exists so far.

---

## Tech Stack

- **Angular** 20.x (standalone components, Router, Reactive Forms)
- **TypeScript**
- **RxJS**
- **CSS** (no UI framework yet — to be decided in Phase 3)
- Planned: `@stomp/stompjs` (real-time messaging), `ng2-charts`/Chart.js (dashboards)

---

## Prerequisites

- Node.js **v22.22.3+** (or v24.15.0+ / v26+)
- npm 10+
- Angular CLI: `npm install -g @angular/cli`
- Backend API running locally (see [`user-service`](../user-service) — defaults to `http://localhost:8080`)

---

## Getting Started

```bash
# Clone the repo
git clone <your-repo-url>
cd degaftrack-ui

# Install dependencies
npm install

# Start the dev server
ng serve
```

Open [http://localhost:4200](http://localhost:4200) in your browser. The app will reload automatically on file changes.

---

## Available Scripts

| Command | Description |
|---|---|
| `ng serve` | Run the development server on port 4200 |
| `ng build` | Build the production bundle into `dist/` |
| `ng test` | Run unit tests (Karma & Jasmine) |
| `ng generate component <name>` | Scaffold a new component |

---

## Project Structure

```
degaftrack-ui/
├── src/
│   ├── app/
│   │   ├── app.ts            # Root component
│   │   ├── app.routes.ts      # Route definitions
│   │   └── app.config.ts      # App-wide providers/config
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── public/
├── angular.json
└── package.json
```

As features are added, this will expand with `core/` (services, guards, interceptors), `features/` (auth, tickets, dashboard, messages), and `shared/` (reusable components, models).

---

## Related Repositories

- **Backend API**: `user-service` (Spring Boot 3.5, Java 21, PostgreSQL) — handles authentication, tickets, messaging, and dashboard data.

---

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| 1 | Environment setup & project scaffolding | ✅ Done |
| 2 | Backend — Users & Auth (Spring Boot) | 🔄 In progress |
| 3 | Frontend — Routing, forms, auth UI | ⬜ Not started |
| 4 | Ticket management UI | ⬜ Not started |
| 5 | Dashboard, charts & real-time messaging | ⬜ Not started |
| 6 | 2FA & advanced security UI | ⬜ Not started |
| 7 | Testing (Karma/Jasmine) & push notifications | ⬜ Not started |
| 8 | Microservices integration & Docker deployment | ⬜ Not started |

---

## License

Personal learning project — not yet licensed for external use.
