# Collaborative To-Do List REST API

A modular Node.js, Express, and MongoDB RESTful API for managing collaborative to-do tasks with schema validation, query filtering, and structured error handling.

---

## Database & Environment Setup

1. **Database Initialization:** Open **MongoDB Compass**, connect to `mongodb://127.0.0.1:27017`, and create a database named `taskdb` containing a collection named `tasks`.
2. **Install Dependencies:** Open a terminal inside the `server` directory and install all required packages:

```bash
cd server
npm install
Environment Configuration: Create a .env file inside server/ (configured on a port other than 5000):

Code snippet
PORT=8000
MONGO_URI=mongodb://127.0.0.1:27017/taskdb
Start the Development Server: Run nodemon to connect to MongoDB and start listening on port 8000:

Bash
npm run dev
Test Live Endpoints: Import postman_collection.json into Postman, paste a created task's _id into the taskId collection variable, and execute requests against http://localhost:8000/api/tasks.

Step-by-Step Project Implementation
Phase 1: Project Initialization & Environment Configuration
Workspace Structure: Created the root TaskManagement workspace with a dedicated server/ directory for backend source files.

Node.js & Dependencies: Initialized package.json via npm init -y and installed express, mongoose, dotenv, and cors, plus nodemon as a dev dependency.

Environment & Security: Configured PORT=8000 and MONGO_URI inside server/.env, and excluded node_modules/ and .env via .gitignore.

Phase 2: Database Setup & Schema Modeling
Local MongoDB Setup: Created the taskdb database and tasks collection in MongoDB Compass.

Database Connection (server/config/db.js): Implemented an asynchronous connectDB() module using mongoose.connect().

Mongoose Data Model (server/model/task.js): Defined the Task schema with strict validation and automatic timestamps:

title: Required String with whitespace trimming ("Title is required").

description: Optional String for task details.

isCompleted: Boolean defaulting to false.

dueDate: Optional Date field for deadlines.

timestamps: true: Automatically manages createdAt and updatedAt.

Phase 3: RESTful API Architecture & Error Handling
CRUD & Filtered Routes (server/routes/taskRoutes.js): Built an Express Router mounted at /api/tasks:

POST /api/tasks — Validates payload and creates a new task (201 Created / 400 Bad Request).

GET /api/tasks — Retrieves all tasks (200 OK) and supports ?completed=true / ?completed=false query filtering.

GET /api/tasks/:id — Fetches a single task by ObjectID (200 OK / 404 Not Found / 400 Bad Request).

PUT /api/tasks/:id — Updates existing task fields with schema validation (200 OK / 404 Not Found).

DELETE /api/tasks/:id — Deletes a task document by ID (200 OK / 404 Not Found).

Server Entry Point (server/index.js): Configured cors(), express.json(), root health-check (GET /), /api/tasks routing, and global 500 Internal Server Error middleware.

Phase 4: API Testing & Database Verification
Postman Collection (postman_collection.json): Configured all happy-path (201, 200) and negative edge-case (400, 404) requests using a dynamic taskId variable.

Before & After Persistence: Verified every write operation (POST, PUT, DELETE, and post-deletion re-creation) in MongoDB Compass before and after executing requests in Postman.
