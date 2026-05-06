# 📌 Task Manager API (Backend - Spring Boot)

## 🔗 Base URL

http://localhost:8080/api/tasks

---

## 📦 📌 Format d'une tâche (JSON)

{
"id": 1,
"title": "Task title",
"description": "Task description",
"completed": false
}

---

## 🚀 📌 API Endpoints

### 🔹 1. Get all tasks

GET /api/tasks

➡️ Description :
Retourne la liste de toutes les tâches

➡️ Response :
[
{
"id": 1,
"title": "Task",
"description": "desc",
"completed": false
}
]

---

### 🔹 2. Get task by ID

GET /api/tasks/{id}

➡️ Exemple :
GET /api/tasks/1

---

### 🔹 3. Add new task

POST /api/tasks

➡️ Body (JSON) :
{
"title": "New Task",
"description": "Task description",
"completed": false
}

---

### 🔹 4. Update task

PUT /api/tasks/{id}

➡️ Exemple :
PUT /api/tasks/1

➡️ Body :
{
"title": "Updated Task",
"description": "Updated description",
"completed": true
}

---

### 🔹 5. Delete task

DELETE /api/tasks/{id}

➡️ Exemple :
DELETE /api/tasks/1

---

## ⚠️ 📌 Important

* Le backend fonctionne sur : http://localhost:8080
* Le frontend (React) doit fonctionner sur : http://localhost:3000
* CORS est déjà configuré ✅

---

## 🔧 📌 Instructions pour Frontend

👉 Utiliser Axios pour appeler l'API

Exemple :

GET :
axios.get("http://localhost:8080/api/tasks")

POST :
axios.post("http://localhost:8080/api/tasks", task)

PUT :
axios.put(`http://localhost:8080/api/tasks/${id}`, task)

DELETE :
axios.delete(`http://localhost:8080/api/tasks/${id}`)

---

## 🧪 📌 Test

* Backend doit être lancé avant le frontend
* Tester avec navigateur ou Thunder Client

---

## 👨‍💻 📌 Notes

* Les données sont stockées en mémoire (H2)
* Les données disparaissent après arrêt du serveur
* Projet version 1 (CRUD)

---

## 🚀 📌 Prochaines améliorations

* Authentication (Login / JWT)
* Base de données MySQL
* Ajout de dates
* Ajout de filtres (completed / pending)

---
