# Hackathon Event Hub — Design Spec

**Date:** 2026-07-18
**Course:** FER202 (Front-End development with React) — SWP-themed assignment
**Goal:** A small but complete React app that manages Hackathon events and demonstrates every knowledge area learned in class.

## 1. Scope

A public visitor **views** hackathon events. An **admin** logs in and **manages** events (CRUD + status change).

**In scope**
- Public: browse events (search / filter by status / sort), view event detail.
- Admin: login, dashboard with events table, create / edit / delete event, change status.

**Out of scope (cut for assignment size)**
- Team registration, judging/scoring, project submission, team member management,
  favorites, account sign-up, notifications, payment, real-time.

## 2. Roles

| Role | Capabilities |
|------|--------------|
| Guest/User | View events list + detail. No login needed. |
| Admin | Everything above + CRUD events. Must log in (role must be `admin`). |

## 3. Data model (json-server, `db.json`)

```
events: {
  id, title, theme, description, image, startDate, endDate,
  location, maxTeams, status   // "upcoming" | "ongoing" | "closed"
}
accounts: {
  id, username, password, role  // role: "admin"
}
```

`registrations` is intentionally NOT modeled — users do not register.

## 4. Architecture

- **Vite + React 19**, function components + hooks only.
- **Redux Toolkit + createAsyncThunk** is the data layer for `events`
  (fetch list, fetch one, create, update, delete). Both the public list and the
  admin dashboard read from the same store.
- **AuthContext (useContext)** holds the logged-in admin + role, persisted to
  localStorage via the `useLocalStorage` custom hook.
- **React Router** handles navigation, `:id` detail route, and a `ProtectedRoute`
  guarding `/admin`.
- **axios** instance (`api/axiosClient.js`) points at json-server.

### Knowledge → location map

| Knowledge | Where it lives |
|-----------|----------------|
| useState / useEffect | throughout (UI + data loading) |
| useContext | `context/AuthContext.jsx` |
| useReducer | filter/search/sort state on Events page |
| Redux Toolkit + createAsyncThunk | `redux/eventsSlice.js`, `redux/store.js` |
| React Router + ProtectedRoute | `routes/AppRoutes.jsx`, `components/common/ProtectedRoute.jsx` |
| Custom hooks | `hooks/useDebounce.js`, `hooks/useLocalStorage.js` |
| React-Bootstrap | Navbar, Card, Table, Modal, Form, Badge |
| Formik + Yup | Login form + event create/edit form |
| Admin login / role guard | AuthContext + ProtectedRoute |
| Git/GitHub | repo + `.gitignore` |

## 5. Folder structure

```
src/
├── api/            axiosClient.js
├── components/
│   ├── common/     AppNavbar, ProtectedRoute, ConfirmModal, StatusBadge
│   └── events/     EventCard, EventFilterBar, EventFormModal
├── context/        AuthContext.jsx
├── hooks/          useDebounce.js, useLocalStorage.js
├── pages/          EventsPage, EventDetailPage, LoginPage,
│                   AdminDashboardPage, NotFoundPage
├── redux/          store.js, eventsSlice.js
├── routes/         AppRoutes.jsx
├── utils/          constants.js
├── App.jsx         app shell (Navbar + routes)
└── main.jsx        providers (Redux, Auth, Router)
```

## 6. Pages

1. **EventsPage** (`/`) — Cards grid. Search box (debounced), filter by status,
   sort by date/title. Filter state via `useReducer`. Data from Redux.
2. **EventDetailPage** (`/events/:id`) — full detail of one event. `useParams`.
3. **LoginPage** (`/login`) — Formik/Yup form; on success sets AuthContext and
   redirects to `/admin`.
4. **AdminDashboardPage** (`/admin`) — protected. Table of events, "New event"
   button, edit/delete actions, status dropdown. Create/edit via `EventFormModal`
   (Formik/Yup). Delete via `ConfirmModal`.
5. **NotFoundPage** (`*`).

## 7. Error handling

- Redux thunks store `status` (idle/loading/succeeded/failed) and `error`.
- Pages show a Spinner while loading and an Alert on error.
- Login shows an inline error on wrong credentials.
- Admin mutations show a toast/alert and refresh the list.

## 8. Success criteria

- All routes work; `/admin` is unreachable without admin login.
- Admin can create, edit, delete an event and change its status; changes persist
  in json-server and reflect on the public list.
- Every knowledge item in the map above appears in the codebase.
- `npm run dev` (app) + `npm run server` (json-server) run together.
```
