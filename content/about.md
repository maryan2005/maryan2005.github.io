---
title: "About"
---

# About This Project

## Project Background

The Task Tracker API demonstrates how a backend application manages projects and their associated tasks through RESTful web services.

The application provides endpoints that allow clients to retrieve, create, update, and delete project and task records.

## Main Features

- Project management with create, read, update, and delete operations.
- Task management with create, read, update, and delete operations.
- Relationships between projects and their tasks.
- Input validation for incoming requests.
- JSON responses and appropriate HTTP status codes.
- Token-based authentication using Laravel Sanctum.

## Database Design

**Project:** Stores a project's name, description, and status.

**Task:** Stores a task's title, description, status, due date, and associated project ID.

Each project can have multiple tasks. Each task belongs to one project.

## Development Tools

The project uses Laravel and PHP for backend development, MySQL for data storage, Docker Compose for managing services, and NGINX for handling HTTP requests.

## Learning Objectives

This project demonstrates REST API development, relational database integration, authentication, application deployment, and technical documentation.
