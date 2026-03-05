# Dynamic To-Do List Application

This project is a simple Dynamic To-Do List web application built using HTML, CSS, JavaScript, Node.js, Express, and SQLite. The application allows users to add tasks, delete tasks, mark tasks as completed, and filter tasks. All tasks are stored in a SQLite database so they remain saved even after refreshing the page.

Features
- Add new tasks with priority (Low, Medium, High)
- Delete tasks
- Mark tasks as completed
- Filter tasks (All / Active / Completed)
- Tasks persist after refresh using SQLite database

Technologies Used

Frontend
HTML  
CSS  
JavaScript  

Backend
Node.js  
Express.js  
SQLite  


Database Schema

Table: tasks

id          INTEGER PRIMARY KEY AUTOINCREMENT  
title       TEXT NOT NULL  
priority    TEXT DEFAULT 'Medium'  
isDone      INTEGER DEFAULT 0  
createdAt   DATETIME DEFAULT CURRENT_TIMESTAMP  

API Endpoints

GET /tasks  
Returns all tasks.

POST /tasks  
Adds a new task.

PUT /tasks/:id  
Updates task title or priority.

PATCH /tasks/:id/status  
Toggles task completed status.

DELETE /tasks/:id  
Deletes a task.

How to Run the Project

1. Open the project folder in VS Code.

2. Go to the backend folder in terminal:

cd backend

3. Install required packages:

npm install express cors sqlite3

4. Start the server:

node server.js

Server will run at:

http://localhost:5000

5. Open the frontend by opening the file:

frontend/index.html

You can open it directly in the browser or use Live Server in VS Code.

Example Usage

Add task: Buy groceries  
Priority: High  

Mark the task as completed or delete it.  
Tasks will remain saved even after refreshing the page because they are stored in the SQLite database.

Conclusion

This project demonstrates a simple full-stack web application where the frontend interacts with backend APIs and a database to perform CRUD operations on tasks.
