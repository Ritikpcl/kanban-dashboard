# Kanban Dashboard

An interactive Kanban board built with React that fetches tickets from a REST API and lets you regroup and reorder them on the fly — by status, assignee or priority.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

## Features

- **Dynamic grouping** — switch the board between three layouts from the *Display* menu:
  - **Status**: Backlog, Todo, In Progress, Done, Canceled
  - **User**: one column per assignee
  - **Priority**: No Priority, Urgent, High, Medium, Low
- **Sorting** — order cards by priority (highest first) or alphabetically by title
- **Persistent view settings** — the chosen grouping and ordering are saved to `localStorage` and restored on reload
- **Live data** — tickets and users are fetched from a REST API on load, with a loading state
- **Ticket cards** — ticket id, title, assignee avatar, status icon and tag, with per-column ticket counts
- **Global state with Context API + `useReducer`** — no external state library

## Tech stack

| Area | Technology |
| --- | --- |
| UI | React ^18.2.0 (Create React App, react-scripts 5.0.1) |
| State | React Context API + `useReducer` |
| Styling | Plain CSS per component |
| Data | `fetch` from a REST endpoint |
| Persistence | Browser `localStorage` |

## Project structure

```
kanban-dashboard/
├── public/
└── src/
    ├── App.js                 # Layout: header + board, loading state
    ├── context/
    │   └── KanbanContext.js   # Provider: fetches data, persists view settings
    ├── reducers/
    │   └── kanbanReducer.js   # LOAD_STATE, CHANGE_GROUPING, CHANGE_SORTING
    ├── components/
    │   ├── Header/            # Display menu (grouping + ordering selects)
    │   ├── Board/             # Sorts tickets and picks the grouping view
    │   ├── Groups/            # Status, User and Priority column layouts
    │   └── Card/              # Single ticket card
    ├── assets/icons/          # SVG/PNG icons
    └── Data.js                # Sample dataset (same shape as the API)
```

## How it works

1. `KanbanProvider` loads saved view settings from `localStorage`, then fetches `{ tickets, users }` from the API and dispatches `LOAD_STATE`.
2. The `Header` dispatches `CHANGE_GROUPING` / `CHANGE_SORTING` when you change the selects.
3. `Board` sorts the tickets and renders the `Status`, `User` or `Priority` layout, each of which filters tickets into its columns.
4. Every state change writes the current grouping and ordering back to `localStorage`.

## Getting started

### Prerequisites

- Node.js (LTS recommended) and npm

### Installation

```bash
git clone https://github.com/Ritikpcl/kanban-dashboard.git
cd kanban-dashboard
npm install
```

No environment variables are required.

### Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Runs the dev server at http://localhost:3000 |
| `npm run build` | Creates an optimised production build in `build/` |
| `npm test` | Runs the test runner in watch mode |

## Future improvements

- Drag and drop to move cards between columns
- Fall back to the bundled sample data (`Data.js`) when the API is unreachable
- Add, edit and delete tickets from the column "+" buttons

## Author

**Ritik Panchal** — [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
