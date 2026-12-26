# Imposter Hunt

**A social deduction word game built with React and a Node.js backend.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

Players join a room, receive secret words, submit clues, discuss suspicions and vote to identify the imposter. The application includes a multi-stage game flow, account screens, scoring and a leaderboard.

## Highlights

- Room creation and joining, lobby and game state
- Word reveal, clue submission and discussion
- Voting, elimination and results screens
- CPU opponents, difficulty selection and game scoring
- Player profiles and leaderboard screens
- Express API with Socket.IO server setup and MySQL storage

## Technology

| Layer | Technologies |
| --- | --- |
| Frontend | React, React Router, Vite |
| Backend | Node.js, Express, Socket.IO |
| Database | MySQL |
| Authentication | JWT, bcryptjs |

## Run locally

Prerequisites: Node.js (a version compatible with Vite 8), npm, and MySQL.

1. Clone the repository:

   ```bash
   git clone https://github.com/someswaraoRao/IMPOSTER.git
   cd IMPOSTER
   ```

2. Create the local database using the [backend database setup instructions](backend/setup_instructions.md). Configure your own database credentials and JWT secret locally; never commit real credentials.

3. Start the backend:

   ```bash
   cd backend
   npm ci
   npm start
   ```

   The default backend port is 5000.

4. In a second terminal, from the repository root, start the frontend:

   ```bash
   npm ci
   npm run dev
   ```

   Open the local URL shown by Vite.

## Project layout

- `src/` — React screens, game state, visual effects and game logic
- `backend/` — Express server, routes, controllers, database and sockets
- `backend/database/` — SQL schema and database resources

```bash
npm run lint
npm run build
```

The current frontend uses a local backend URL for API requests. Configure the URL, CORS and secrets appropriately before any public deployment.

---
Developed by [Someswara Rao Perabathula](https://github.com/someswaraoRao).
