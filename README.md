Task Manager API

A production-ready backend API built using Django and Django REST Framework to manage projects and tasks, similar to tools like Trello.

Features
* JWT Authentication (secure APIs)
* User-specific projects and tasks
* Create and manage multiple projects
* Task status tracking (todo, in-progress, done)
* Priority management (low, medium, high)
* Deadline support
* Filter tasks by status and project
* Custom API to mark tasks as done

Tech Stack
* Python
* Django
* Django REST Framework
* SimpleJWT

API Endpoints
Authentication
POST /api/token/
POST /api/token/refresh/

Projects
GET /api/projects/
POST /api/projects/
PUT /api/projects/{id}/
DELETE /api/projects/{id}/

Tasks
GET /api/tasks/
GET /api/tasks/?status=todo
GET /api/tasks/?project=1
POST /api/tasks/

Custom API
POST /api/tasks/{id}/mark_done/

Key Concepts
* Model relationships (Project → Task)
* ForeignKey usage
* Query parameter filtering
* Custom ViewSet actions
* JWT authentication
* User-based data isolation

Author
Hariprakash
