# Sprint board

**URL:** `/p/:projectId/board/:sprintId?`

A Kanban board for one sprint.

- **Grouping:** cards can be grouped, for example by story, into swim lanes. Each lane shows roll-up progress.
- **Drag and drop:** drag a card to change its status. If one of its prerequisites is not done, the card snaps back and the board explains why.
- **Work-in-progress limits** are shown per column.
- **Cards** have an assignee picker and a move menu (an alternative to dragging).
- **Side panel:** filters by type and assignee, team capacity, and a preview of the next sprint.
- **Board settings** and a full-screen mode are in the header.
