# Task Management System – Backend (Node.js, Express, MongoDB)

A REST API where users can register, create tasks, assign priorities, set deadlines,
update progress, and organize tasks by status. Each user only sees their own tasks.

## Setup
1. Install Node.js (v18+) and MongoDB (local) or use MongoDB Atlas.
2. `npm install`
3. Copy `.env.example` to `.env` and set `MONGO_URI` and `JWT_SECRET`.
4. `npm run dev` (or `npm start`) -> http://localhost:5000

## Folder structure
```
server.js              entry point
src/app.js             express app, middleware, routes
src/config/db.js       MongoDB connection
src/models/            User, Task (Mongoose schemas)
src/controllers/       business logic
src/routes/            endpoints + validation rules
src/middleware/        auth (JWT), validation, error handling
src/utils/             AppError, asyncHandler
```

## Task fields
| Field | Details |
|-------|---------|
| title | required, max 120 chars |
| description | optional |
| priority | `low` \| `medium` (default) \| `high` |
| status | `todo` (default) \| `in-progress` \| `completed` |
| progress | number 0-100 |
| deadline | ISO date, e.g. `2026-12-31` |
| tags | array of strings |
| isOverdue | computed: deadline passed and not completed |

Status and progress stay in sync: progress 100 -> `completed`; status `completed` -> progress 100;
progress > 0 -> `in-progress`; progress 0 -> `todo`.

## API endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | `{ name, email, password }` -> token |
| POST | /api/auth/login | `{ email, password }` -> token |
| GET | /api/auth/me | current user (needs token) |

Send the token as `Authorization: Bearer <token>` on every task request.

### Tasks
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/tasks | create a task |
| GET | /api/tasks | list with filters, search, sort, pagination |
| GET | /api/tasks/grouped | tasks organized as todo / in-progress / completed |
| GET | /api/tasks/stats | counts by status & priority, overdue, completion rate |
| GET | /api/tasks/:id | single task |
| PUT | /api/tasks/:id | update task |
| PATCH | /api/tasks/:id/progress | `{ "progress": 60 }` |
| PATCH | /api/tasks/:id/status | `{ "status": "completed" }` |
| DELETE | /api/tasks/:id | delete task |

### Query parameters for `GET /api/tasks`
`status`, `priority`, `search`, `tag`, `overdue=true`, `dueBefore`, `dueAfter`,
`sortBy` (createdAt, deadline, priority, progress, title), `order` (asc/desc), `page`, `limit`

Examples:
```
GET /api/tasks?status=todo&priority=high
GET /api/tasks?overdue=true
GET /api/tasks?sortBy=deadline&order=asc&page=1&limit=5
GET /api/tasks?search=report
```

## Sample requests
```json
POST /api/auth/register
{ "name": "Girija", "email": "girija@example.com", "password": "secret123" }

POST /api/tasks
{
  "title": "Finish project report",
  "description": "Complete chapters 1-3",
  "priority": "high",
  "deadline": "2026-12-31",
  "tags": ["college"]
}
```
Test using Postman, Thunder Client, or curl.
