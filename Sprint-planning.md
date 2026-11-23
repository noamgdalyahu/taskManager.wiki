# Sprint planning

**URL:** `/p/:projectId/planning/:sprintId?`

The core page of the project. It decides who works on what.

## Building a plan
- **Backlog picker:** choose which work items go into the sprint.
- **Sprint capacity:** the hours the team has against the hours planned.
- **Dependency chains** and a **critical path** show what must happen in order.

## Suggest plan
Pressing **Suggest plan** returns at once. The calculation runs in a background worker and the page polls until the result is ready.

The suggested plan shows:
- the assignments, each with a **reason**
- the **workload after assignment** for every member
- **warnings:** overloaded members, missing skills, dependency cycles

Accept the plan to apply the assignments.

## Compare
**Compare** puts three plans side by side on the same cost function:
1. the current manual assignment
2. a naive **Greedy** baseline
3. the **Hungarian** optimum

## How it works
The planner builds a dependency graph (Kahn topological sort, CPM critical path). It then assigns tasks with the Hungarian algorithm, using capacity slots, skills and workload balance as costs.
