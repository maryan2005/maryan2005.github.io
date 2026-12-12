---

title: "API Tutorial"

---



# API Tutorial



This tutorial explains how to use the Task Tracker REST API.



Base URL: http://localhost:8000/api



## Authentication



### POST /login



Logs in a user and returns an authentication token.



Demo email: demo@example.com



Demo password: password123



### POST /logout



Logs out the authenticated user. Requires a Bearer token.



## Project Endpoints



- GET /projects - List projects

- GET /projects/{id} - View one project

- POST /projects - Create a project

- PUT /projects/{id} - Update a project

- DELETE /projects/{id} - Delete a project



## Task Endpoints



- GET /tasks - List tasks

- GET /tasks/{id} - View one task

- POST /tasks - Create a task

- PUT /tasks/{id} - Update a task

- DELETE /tasks/{id} - Delete a task



## HTTP Status Codes



- 200 - Successful request

- 201 - Resource created

- 401 - Authentication required or invalid

- 404 - Resource not found

- 422 - Validation error



## Testing



Run bash test\_curl.sh to test the API.



Browser test client: http://localhost:8000/test\_client.html


