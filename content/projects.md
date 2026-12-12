---
title: "Projects"
---

# Projects

## Task Tracker Application

The Task Tracker application helps organize projects and manage their associated tasks.

### Project Management

Users can:

- View all projects.
- View an individual project.
- Create a new project.
- Update project information.
- Delete a project.

Each project includes a name, description, and status.

### Task Management

Users can:

- View all tasks.
- View an individual task.
- Create a task.
- Update task information.
- Delete a task.

Each task includes a title, description, status, due date, and project association.

## Database Relationships

The application uses a one-to-many relationship:

- One project can contain multiple tasks.
- Each task belongs to one project.
- Deleting a project also deletes its associated tasks.

## Authentication and Security

Laravel Sanctum provides Bearer token authentication. Creating projects, updating projects, creating tasks, updating tasks, and logging out require authentication.

## Testing

The application includes a Bash test script and an HTML browser test client.

The Bash test script checks successful requests and error responses, including authentication failures, validation errors, and missing resources.
