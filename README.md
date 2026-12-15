# NoteFlow

Full-stack MERN note-taking web application featuring RESTful CRUD APIs, MongoDB Atlas persistence, Upstash Redis sliding-window rate limiting, and a responsive React + Tailwind CSS interface.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://noteflow-kdoh.onrender.com)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Redis](https://img.shields.io/badge/Upstash_Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Live Application:** [https://noteflow-kdoh.onrender.com](https://noteflow-kdoh.onrender.com)

---

## Features

- **Full CRUD Operations:** Create, view, update, and delete notes with persistent cloud storage in MongoDB Atlas.
- **Distributed Rate Limiting:** Protects API routes from abuse using Upstash Redis (`@upstash/ratelimit`) with a sliding-window policy and dedicated rate-limit state handling on the client.
- **Modular MVC Backend:** Clean separation across `routes`, `controllers`, `models`, `config`, and `middleware`.
- **Responsive UI:** Built with React, Vite, Tailwind CSS, and DaisyUI with real-time toast notifications (`react-hot-toast`).
- **Single-Origin Production Build:** Express serves the compiled Vite frontend bundle directly in production on Render.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, React Router, Tailwind CSS, DaisyUI, Axios, Lucide React, React Hot Toast |
| **Backend** | Node.js, Express.js (ES Modules) |
| **Database** | MongoDB Atlas, Mongoose |
| **Rate Limiting** | Upstash Redis (`@upstash/redis`, `@upstash/ratelimit`) |
| **Deployment** | Render, GitHub |

---

## Project Structure

~~~text
NoteFlow/
├── backend/
│   ├── src/
│   │   ├── config/          # MongoDB & Upstash Redis configuration
│   │   ├── controllers/     # Request handlers for note CRUD operations
│   │   ├── middleware/      # Sliding-window rate limiter middleware
│   │   ├── models/          # Mongoose Note schema & model
│   │   ├── routes/          # Express REST API routes (/api/notes)
│   │   └── server.js        # Server entry point & static asset serving
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/      # Navbar, NoteCard, RateLimitedUI
│   │   ├── lib/             # Pre-configured Axios client
│   │   ├── pages/           # HomePage, CreatePage, NoteDetailPage
│   │   └── App.jsx          # Client-side routing
│   └── package.json
├── .gitignore
├── package.json             # Root build & production start scripts
└── README.md
~~~

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/notes` | Retrieve all notes sorted by latest |
| `GET` | `/api/notes/:id` | Retrieve a single note by ID |
| `POST` | `/api/notes` | Create a new note (`title`, `content`) |
| `PUT` | `/api/notes/:id` | Update an existing note by ID |
| `DELETE` | `/api/notes/:id` | Delete a note by ID |

---

## Environment Variables

Create a `.env` file inside `backend/` with the following variables to run the project locally:

~~~env
MONGO_URI=your_mongodb_atlas_connection_string
PORT=5001
UPSTASH_REDIS_REST_URL=your_upstash_redis_rest_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_rest_token
NODE_ENV=development
~~~

---

## Local Setup & Installation

1. **Clone the repository**
   ~~~bash
   git clone [https://github.com/AryanPatro04/NoteFlow.git](https://github.com/AryanPatro04/NoteFlow.git)
   cd NoteFlow
   ~~~

2. **Install dependencies and build**
   ~~~bash
   npm run build
   ~~~

3. **Start the backend server**
   ~~~bash
   cd backend
   npm run dev
   ~~~

4. **Start the frontend dev server (in a separate terminal)**
   ~~~bash
   cd frontend
   npm run dev
   ~~~

---

## Deployment (Render)

- **Build Command:** `npm run build`
- **Start Command:** `npm start`
- **Environment Variables:** Configure `MONGO_URI`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, and `NODE_ENV=production` in Render service settings.

---

## Author

**Aryan Patro**  
GitHub: [@AryanPatro04](https://github.com/AryanPatro04)