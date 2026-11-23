# Sprint Manager

A sprint-planning and task-management web app for software teams. Managers create projects, sprints and work items. The app then **suggests a sprint plan** (who should do which task) by combining a dependency graph with its critical path and an optimal assignment algorithm (Hungarian). The result is shown on a board, a dashboard and a set of reports.

## Pages

| Page | URL | Who |
|---|---|---|
| [Login and Register](Login) | `/login` | everyone |
| [Projects](Projects) | `/projects` | everyone |
| [Overview](Overview) | `/p/:projectId` | project members |
| [Work items](Work-items) | `/p/:projectId/work-items` | project members |
| [Sprint board](Sprint-board) | `/p/:projectId/board/:sprintId?` | project members |
| [Backlog](Backlog) | `/p/:projectId/backlog` | project members |
| [Sprint planning](Sprint-planning) | `/p/:projectId/planning/:sprintId?` | project members (managers edit) |
| [Dashboard](Dashboard) | `/p/:projectId/dashboard/:sprintId?` | project members |
| [Reports](Reports) | `/p/:projectId/reports` | project members |
| [Team](Team) | `/p/:projectId/team` | project members (managers edit) |
| [Project settings](Project-settings) | `/p/:projectId/settings` | project members (managers edit) |
| [Task detail](Task-detail) | `/p/:projectId/tasks/:taskId` | project members |
| [My tasks](My-tasks) | `/me/tasks` | members |
| [Profile](Profile) | `/profile` | everyone |

Every project member sees every page. Only the editing controls are reserved for managers.

## Tech stack

| Layer | Technology |
|---|---|
| Client | React 19, TypeScript, Vite, MUI, TanStack Query, React Router, dnd-kit, motion |
| Server | C# / .NET 9, ASP.NET Core MVC controllers, JWT auth, background job runner |
| Database | MongoDB |
| Tests | xUnit |

## Algorithms

| Problem | Approach |
|---|---|
| Dependency order and cycles | Kahn topological sort. A cycle is returned as data so the UI can show it. |
| Critical path and slack | CPM forward and backward pass |
| Who does what | Hungarian algorithm with capacity slots, compared with a Greedy baseline (Strategy pattern) |
| Member task priority | Score from due date, critical path and number of blocked tasks |
| Forecast | Completion estimate from velocity and burndown |

## More

Setup, demo logins and tests are in `docs/running.md` in the repository. The design decisions are in `docs/decision-log.md` and the benchmarks in `docs/performance.md`.
