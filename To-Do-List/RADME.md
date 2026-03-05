

# 📝 To-Do List REST API

A simple **To-Do List REST API** using **Node.js, Express, MongoDB**, tested with **Postman**. Allows creating, reading, updating, and deleting tasks.

---

## ⚡ Stack

* **Backend:** Node.js + Express
* **Database:** MongoDB
* **Testing:** Postman

---

## 🔧 Setup

1. Install dependencies:

```bash
npm install
```

2. Create `.env`:

```env
MONGO_URI=mongodb://localhost:27017/to-do-api
PORT=5000
```

3. Run server:

```bash
npm run dev
```

---

## 🔗 API Endpoints

| Method | Endpoint       | Description     |
| ------ | -------------- | --------------- |
| POST   | /api/tasks     | Create new task |
| GET    | /api/tasks     | Get all tasks   |
| PUT    | /api/tasks/:id | Update task     |
| DELETE | /api/tasks/:id | Delete task     |

---

## 🌐 API Flow Diagram

```
[Client / Postman]
        |
        | HTTP Request (POST, GET, PUT, DELETE)
        v
   [Express Server]
        |
        | Mongoose queries
        v
     [MongoDB]
```

* **POST /api/tasks** → Adds a task
* **GET /api/tasks** → Retrieves all tasks
* **PUT /api/tasks/:id** → Updates a task
* **DELETE /api/tasks/:id** → Deletes a task

---

## 📌 Notes

* Database `to-do-api` and collection `tasks` are auto-created on first task insertion.
* Make sure MongoDB service is running locally.

---

## 📝 Author

Yash Chavhan – Full Stack Web Deveopment(MERN) – 05-03-2026

