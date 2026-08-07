# Task API

A simple REST API built with **FastAPI** that performs CRUD (Create, Read, Update, Delete) operations on an in-memory task list.

This project was developed as part of the **FlyRank Backend Internship – Week 2 Assignment A1**.

---

## Features

- Create a task
- Read all tasks
- Read a single task
- Update a task
- Delete a task
- Input validation
- Proper HTTP status codes
- Interactive Swagger UI

---

## Technologies Used

- Python 3
- FastAPI
- Uvicorn
- Pydantic

---

## Project Structure

```
TaskAPI/
│
├── t.py
├── README.md
├── requirements.txt
└── venv/
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/TaskAPI.git
```

### 2. Move into the project

```bash
cd TaskAPI
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows

```bash
venv\Scripts\activate
```

Mac/Linux

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install fastapi uvicorn
```

### 6. Run the application

```bash
uvicorn t:app --reload
```

The server starts at

```
http://127.0.0.1:8000
```

---

## Swagger Documentation

Open

```
http://127.0.0.1:8000/docs
```

Swagger UI provides interactive API documentation where every endpoint can be tested.

---

## API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | / | API Information |
| GET | /health | Health Check |
| GET | /tasks | Get all tasks |
| GET | /tasks/{task_id} | Get a task by ID |
| POST | /tasks | Create a new task |
| PUT | /tasks/{task_id} | Update a task |
| DELETE | /tasks/{task_id} | Delete a task |

---

## Example Request

### Create a Task

**POST /tasks**

Request

```json
{
    "title": "Complete Assignment"
}
```

Response

```json
{
    "id": 4,
    "title": "Complete Assignment",
    "done": false
}
```

Status Code

```
201 Created
```

---

## Example curl Command

```bash
curl -X POST "http://127.0.0.1:8000/tasks" ^
-H "Content-Type: application/json" ^
-d "{\"title\":\"Complete Assignment\"}"
```

---

## HTTP Status Codes

| Status Code | Meaning |
|-------------|---------|
| 200 | Success |
| 201 | Resource Created |
| 204 | Resource Deleted |
| 400 | Bad Request |
| 404 | Task Not Found |

---

## Future Improvements

- Connect to a database
- User authentication
- Task filtering
- Search tasks
- Pagination

---

