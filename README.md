# 🏏 Cricket Info - Fullstack Application

Cricket Info is a **Fullstack Web Application** built using **Spring Boot (Backend)** and **Angular 17 (Frontend)**.

The system allows users to view cricket match information such as **live matches, match history, and points table** through a clean UI while the backend manages the data and APIs.

This project is part of the **Spring Boot + Angular Fullstack Development Series**.

---

# 🚀 Tech Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA
- REST API
- Maven

### Frontend
- Angular 17
- TypeScript
- HTML
- CSS
- Angular Routing
- HTTP Client

---

# 📂 Backend Project Structure

```
cricketInfoBackend
│
└── src/main
    │
    ├── controllers        # REST API Controllers
    ├── entities           # Database entity classes
    ├── repositories       # Spring Data JPA repositories
    ├── services           # Business logic layer
    │
    ├── CricketInfoBackendApplication.java
    │
    └── resources
          └── application.properties
```

---

# 📂 Frontend Project Structure

```
cricketInfoFrontend
│
├── .angular
├── .vscode
├── node_modules
│
└── src
    │
    ├── app
    │   │
    │   ├── components
    │   │     └── match-card
    │   │         ├── match-card.component.html
    │   │         ├── match-card.component.css
    │   │         ├── match-card.component.ts
    │   │         └── match-card.component.spec.ts
    │   │
    │   ├── pages
    │   │     ├── home
    │   │     ├── live
    │   │     ├── history
    │   │     └── point-table
    │   │
    │   ├── services
    │   │     ├── api-call.service.ts
    │   │     └── api-call.service.spec.ts
    │   │
    │   ├── app.component.ts
    │   ├── app.component.html
    │   ├── app.component.css
    │   ├── app.routes.ts
    │   ├── app.config.ts
    │   └── app.config.server.ts
    │
    ├── assets
    ├── environments
    │
    ├── favicon.ico
    └── index.html
```

---

# 📌 Frontend Module Explanation

### components
Reusable UI components.

Example:
```
match-card
```

Displays match details like:

- Teams
- Score
- Match status

---

### pages

Application pages:

| Page | Description |
|-----|-------------|
| Home | Dashboard page |
| Live | Shows live cricket matches |
| History | Shows past matches |
| Point Table | Displays team rankings |

---

### services

Handles **API communication with Spring Boot backend**.

Example service:

```
api-call.service.ts
```

Used for:

- Fetching match data
- Sending API requests
- Handling HTTP responses

---

# ⚙️ Backend Setup

Clone the repository

```
git clone https://github.com/Manu577228/cricket-info-backend.git
```

Navigate to backend folder

```
cd cricket-info-backend
```

---

### Configure Database

Update `application.properties`

```
spring.datasource.url=jdbc:mysql://localhost:3306/cricket_db
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### Run Spring Boot

Run the main class

```
CricketInfoBackendApplication.java
```

or using Maven

```
mvn spring-boot:run
```

Backend runs on

```
http://localhost:8080
```

---

# ⚙️ Frontend Setup

Navigate to frontend folder

```
cd cricket-info-frontend
```

Install dependencies

```
npm install
```

Run Angular app

```
ng serve
```

Frontend runs on

```
http://localhost:4200
```

---

# 🔗 API Communication

Angular communicates with backend using **REST APIs**.

Example endpoints:

```
GET     /matches
POST    /matches
PUT     /matches/{id}
DELETE  /matches/{id}
```

These APIs are consumed inside

```
api-call.service.ts
```

---

# 🎯 Features

✔ View live matches  
✔ View match history  
✔ View points table  
✔ Clean Angular UI  
✔ REST API integration  
✔ Spring Boot backend architecture  

---

# 📌 Future Improvements

- Player statistics
- Authentication (JWT)
- Admin panel
- Real-time match updates
- WebSockets for live score

---

# 🎥 YouTube Series

This project is explained step-by-step in my **Spring Boot + Angular Fullstack Series**.

Subscribe:

https://youtube.com/@code-with-Bharadwaj

---

# 👨‍💻 Author

**Bharadwaj**

GitHub  
https://github.com/Manu577228

YouTube  
https://youtube.com/@code-with-Bharadwaj

Portfolio  
https://manu-bharadwaj-portfolio.vercel.app/portfolio

---

⭐ If you like this project, give it a **star on GitHub**.
