# SprintFlow

A full-stack project management platform featuring collaborative workspaces, role-based access control (RBAC), task assignment, and Kanban-based workflows.

> **Note:** Source code modules are currently being organized into this repository. UI previews and architecture documentation are available below.

---

## Key Features

- **Collaborative Workspaces:** Organize teams, projects, and sprints in dedicated multi-user workspaces.
- **Role-Based Access Control (RBAC):** Fine-grained permissions for Admins, Project Leads, and Team Members.
- **Kanban-Based Workflows:** Drag-and-drop task boards with priority tags, assignees, and status tracking.
- **RESTful Backend APIs:** Built with Node.js and Express.js, backed by PostgreSQL for structured user, project, and task management.
- **Reliability & DevOps:** Database-driven validation, centralized error handling, automated testing, Docker-based deployment, and CI/CD integration.

---

## Tech Stack

- **Frontend:** React.js, TypeScript
- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL
- **DevOps & Testing:** Docker, CI/CD (GitHub Actions), Automated API & Integration Tests

---

## UI Previews

### Kanban Board & Task Workflow
![SprintFlow Kanban Board](docs/images/kanban_board.png)

### Workspace Members & Role-Based Access
![SprintFlow Workspace Roles](docs/images/workspace_roles.png)

---

## Repository Structure

```text
SprintFlow/
│
├── backend/                  # Node.js + Express.js REST API
│   ├── src/
│   │   ├── config/           # Environment & PostgreSQL connection config
│   │   ├── controllers/      # Route handlers for auth, projects, tasks
│   │   ├── middleware/       # RBAC, validation, error handling
│   │   ├── models/           # Database schemas & query helpers
│   │   └── routes/           # Express API route definitions
│   └── tests/                # Automated API & workflow tests
│
├── frontend/                 # React.js + TypeScript Web App
│   ├── public/               # Static assets
│   └── src/
│       ├── components/       # Reusable UI components (Kanban cards, modals)
│       ├── pages/            # Workspace, Board, Team & Roles views
│       └── services/         # API client integrations
│
├── database/
│   └── migrations/           # PostgreSQL schema migrations
│
├── docker/                   # Dockerfiles & Compose configuration
├── .github/workflows/        # CI/CD pipeline definitions
├── docs/images/              # UI preview screenshots
├── .gitignore
├── LICENSE
└── README.md
```

---

## Author

**K Abhinash Prabhu**  
GitHub: [@Abhinash08](https://github.com/Abhinash08)
