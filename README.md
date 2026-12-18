# Exercise Tracker

A full-stack MERN app for logging workouts. Create, view, edit, and delete exercises (name, reps, weight, unit, date) through a React UI backed by a REST API and MongoDB.

## Tech Stack

- **Frontend:** React 18, React Router 6, Vite, react-icons
- **Backend:** Node.js, Express 4, express-async-handler
- **Database:** MongoDB via Mongoose 8
- **Tooling:** nodemon, dotenv, ESLint

## Project Structure

```
exerciseTracker/
├── exercises_rest/              # REST API (Express + Mongoose)
│   ├── exercises_controller.mjs # Routes and request validation
│   ├── exercises_model.mjs      # Mongoose schema and DB functions
│   └── a9-test-requests.http    # Sample requests for manual testing
└── exercises_react/             # Frontend (Vite + React)
    └── src/
        ├── pages/               # HomePage, CreatePage, EditPage
        └── components/          # ExerciseTable, ExerciseRow, EditRow, DeleteRow, Navigation
```

## Prerequisites

- Node.js 18+ and npm
- A MongoDB instance (local or MongoDB Atlas)

## Setup

### 1. Backend

```bash
cd exercises_rest
npm install
```

Create `exercises_rest/.env`:

```
MONGODB_CONNECT_STRING=<your MongoDB connection string>
PORT=3000
```

Start the server:

```bash
npm start
```

The API connects to the `exercise_db` database and serves on the configured `PORT`. Use `3000`, since the frontend dev proxy targets `http://localhost:3000`.

### 2. Frontend

In a second terminal:

```bash
cd exercises_react
npm install
npm run dev
```

Open the URL Vite prints (typically `http://localhost:5173`). Requests to `/exercises` are proxied to the backend (see `vite.config.js`).

## API Reference

Base path: `/exercises`

| Method | Endpoint          | Description                          | Success       |
| ------ | ----------------- | ------------------------------------ | ------------- |
| POST   | `/exercises`      | Create an exercise                   | `201` + JSON  |
| GET    | `/exercises`      | List exercises (supports query filters, e.g. `?unit=kgs`) | `200` + JSON array |
| GET    | `/exercises/:id`  | Get one exercise by ID               | `200` + JSON  |
| PUT    | `/exercises/:id`  | Replace an exercise's fields         | `200` + JSON  |
| DELETE | `/exercises/:id`  | Delete an exercise                   | `204`         |

Error responses: `400 {"Error": "Invalid request"}` for failed validation, `404 {"Error": "Not found"}` for an unknown ID.

### Exercise Schema

| Field    | Type   | Rules                                          |
| -------- | ------ | ---------------------------------------------- |
| `name`   | string | Non-empty                                      |
| `reps`   | number | Integer, ≥ 1                                   |
| `weight` | number | Integer, ≥ 1                                   |
| `unit`   | string | `"lbs"` or `"kgs"`                             |
| `date`   | string | Format `MM-DD-YY` (e.g. `07-18-24`)            |

All five fields are required, and no additional properties are accepted.

### Example

```bash
curl -X POST http://localhost:3000/exercises \
  -H "Content-Type: application/json" \
  -d '{"name":"Deadlift","reps":12,"weight":30,"unit":"kgs","date":"07-18-24"}'
```

More examples are in `exercises_rest/a9-test-requests.http` (usable with the VS Code REST Client extension).

## Frontend Pages

- `/` — table of all exercises with edit and delete controls
- `/create` — form to add a new exercise
- `/edit` — form to update the selected exercise

## Scripts

**exercises_rest**: `npm start` (runs the server with nodemon)

**exercises_react**: `npm run dev` · `npm run build` · `npm run preview` · `npm run lint`

## Author

Owen Badzinski
