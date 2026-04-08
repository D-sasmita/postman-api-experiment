# 🧪 Experiment 8: Postman API Testing (Node.js)

---

## 📌 Overview

This project demonstrates how to build and test a REST API using **Node.js**, **Express.js**, and **Postman**.  
CRUD operations are implemented and tested using both a local API and a public API.

---

## 🎯 Objectives

- Understand REST API concepts  
- Perform CRUD operations (GET, POST, PUT, DELETE)  
- Test APIs using Postman  
- Analyze request and response behavior  

---

## 🛠️ Technologies Used

- Node.js  
- Express.js  
- Postman  

---

## 📂 Project Structure

├── index.js
├── package.json


---

## ⚙️ Setup Instructions

### 1. Install dependencies

```bash
npm install
2. Run server
node index.js

Server runs at:

http://localhost:3000
```
🔗 API Endpoints
Method            	Endpoint	        Description
GET               	/students       	Get all students
GET	                /students/:id	    Get student by ID
POST	              /students	        Add new student
PUT	                /students/:id	    Update student
DELETE	            /students/:id	    Delete student

🧪 Testing Using Postman
Example POST Request
http://localhost:3000/students
{
  "name": "Sasmita",
  "branch": "CE"
}
Public API Testing

Used API:

https://jsonplaceholder.typicode.com/posts

Performed:

GET
POST
PUT
DELETE
📊 Output
Successfully tested CRUD operations on local API
Verified responses using Postman
Tested public API using JSONPlaceholder
🧠 Learning Outcomes
Understood REST API development
Learned API testing using Postman
Gained practical knowledge of HTTP methods
👩‍💻 Author

Sasmita Das

⭐ Acknowledgement

This experiment was performed as part of the Open Source Technologies Lab.
