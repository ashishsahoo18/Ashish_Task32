# To-Do List App – REST API Documentation

## 1. Project Overview

This project identifies and plans the RESTful APIs required to develop a To-Do List application using Express.js.

The application allows users to create, view, update, delete, and manage tasks.

## 2. API Endpoints

### API 1: Create a Task

- HTTP Method: POST
- Endpoint: `/api/tasks`
- Purpose: Create a new task.

**Request Body:**
```json
{
  "title": "Learn Express.js",
  "description": "Understand REST APIs",
  "completed": false
}
```

**Expected Response: 201 Created**
```json
{
  "id": "101",
  "title": "Learn Express.js",
  "description": "Understand REST APIs",
  "completed": false
}
```

**Reason:** POST is used because the client is creating a new resource on the server.

### API 2: Get All Tasks

- HTTP Method: GET
- Endpoint: `/api/tasks`
- Purpose: Retrieve all tasks.

**Expected Response: 200 OK**
```json
[
  {
    "id": "101",
    "title": "Learn Express.js",
    "description": "Understand REST APIs",
    "completed": false
  },
  {
    "id": "102",
    "title": "Practice JavaScript",
    "description": "Solve coding problems",
    "completed": true
  }
]
```

**Reason:** GET retrieves existing resources without modifying them.

### API 3: Get Task by ID

- HTTP Method: GET
- Endpoint: `/api/tasks/101`
- Purpose: Retrieve a specific task using its unique ID.

**Expected Response: 200 OK**
```json
{
  "id": "101",
  "title": "Learn Express.js",
  "description": "Understand REST APIs",
  "completed": false
}
```

**Reason:** This API allows users to access the details of one particular task.

### API 4: Update a Task

- HTTP Method: PUT
- Endpoint: `/api/tasks/101`
- Purpose: Update an existing task.

**Request Body:**
```json
{
  "title": "Learn Advanced Express.js",
  "description": "Learn routing and middleware",
  "completed": false
}
```

**Expected Response: 200 OK**
```json
{
  "message": "Task updated successfully",
  "task": {
    "id": "101",
    "title": "Learn Advanced Express.js",
    "description": "Learn routing and middleware",
    "completed": false
  }
}
```

**Reason:** PUT is used to replace the existing task representation with the updated information.

### API 5: Delete a Task

- HTTP Method: DELETE
- Endpoint: `/api/tasks/101`
- Purpose: Delete a task using its unique ID.

**Expected Response: 200 OK**
```json
{
  "message": "Task deleted successfully"
}
```

**Reason:** DELETE removes the specified task from the application.

### API 6: Update Task Status

- HTTP Method: PATCH
- Endpoint: `/api/tasks/101/status`
- Purpose: Change the completion status of a task.

**Request Body:**
```json
{
  "completed": true
}
```

**Expected Response: 200 OK**
```json
{
  "message": "Task status updated successfully",
  "id": "101",
  "completed": true
}
```

**Reason:** PATCH updates only a specific property of an existing task without replacing the entire resource.

## 3. Unique Task Identification

Each task must have a unique identifier.

When a new task is created, the server generates a unique ID using a UUID (Universally Unique Identifier) or another unique ID generation method.

The generated ID is stored with the task and used to identify it during retrieval, updating, and deletion.

## 4. CRUD Operations

CRUD represents the four basic operations performed on application data.

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Create | POST | `/api/tasks` |
| Read | GET | `/api/tasks` |
| Read One | GET | `/api/tasks/:id` |
| Update | PUT / PATCH | `/api/tasks/:id` |
| Delete | DELETE | `/api/tasks/:id` |

These APIs collectively provide all essential CRUD functionality for the To-Do List application.

## 5. Error Handling

The application should handle errors and return appropriate HTTP status codes.

| Status Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created successfully |
| 400 | Invalid request data |
| 404 | Task not found |
| 500 | Internal server error |

Example error response:

```json
{
  "error": "Task not found"
}
```

## 6. Potential Implementation Challenges

1. Generating unique IDs for every task.
2. Validating user input before creating or updating tasks.
3. Handling invalid or missing task IDs.
4. Managing tasks that do not exist.
5. Handling server errors properly.
6. Maintaining consistent API response formats.

## 7. Conclusion

The six RESTful API endpoints provide the essential functionality required for a To-Do List application.

Using Express.js and REST principles, these APIs establish a clear structure for implementing Create, Read, Update, and Delete operations.

This API plan will serve as the foundation for the actual application implementation in subsequent classes.