# Taskr — Full-Stack CRUD Task Manager

A simple task manager built with Node.js, Express, and MongoDB.

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Create a `.env` file in the root directory:
```
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/todoDB?retryWrites=true&w=majority
PORT=3000
```
Replace the URI with your actual MongoDB Atlas connection string.

### 3. Run the app
```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

Then open http://localhost:3000 in your browser.

## API Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/tasks | Fetch all tasks |
| POST | /api/tasks | Create a new task |
| PUT | /api/tasks/:id | Update a task (title or completed status) |
| DELETE | /api/tasks/:id | Delete a task |

## Tech Stack
- **Backend**: Node.js, Express
- **Database**: MongoDB (via Mongoose)
- **Frontend**: Vanilla JS, HTML/CSS (no framework)
