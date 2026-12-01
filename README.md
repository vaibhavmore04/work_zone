
# 🚀 Work-Zone

### A Developer Collaboration & Project Sharing Platform

Work-Zone is a full-stack web application designed to connect developers, share project ideas, explore programming-related projects and encourage collaboration within a developer community.

---

## 📌 Project Overview

Work-Zone provides a common platform where developers can create accounts, maintain personal profiles, share project ideas, describe technical problems and communicate with other users.

The platform organizes projects into different technology categories, making it easier for developers to explore projects based on their interests.

---

## ✨ Features

- User registration and login
- Password hashing using bcrypt
- Session-based authentication
- Personalized user profiles
- Project creation and sharing
- Category-based project filtering
- Community messaging
- MongoDB database integration
- Dynamic web pages using EJS
- User logout and session management

---

## 🛠️ Tech Stack

### Frontend

![HTML](https://skillicons.dev/icons?i=html,css,js)

- HTML5
- CSS3
- JavaScript
- EJS Template Engine

### Backend

![Backend](https://skillicons.dev/icons?i=nodejs,express)

- Node.js
- Express.js

### Database

![MongoDB](https://skillicons.dev/icons?i=mongodb)

- MongoDB
- Mongoose ODM

### Tools & Technologies

![Tools](https://skillicons.dev/icons?i=git,github,vscode,npm)

- Git & GitHub
- VS Code
- npm
- bcrypt
- Express Session
- Connect Mongo
- dotenv
- Nodemon

---

## 📂 Project Categories

Work-Zone supports the following project categories:

| Category | Description |
|---|---|
| Frontend | UI and frontend development projects |
| Backend | Server-side development projects |
| C++ | C++ programming projects |
| Python | Python-based projects |
| Java | Java development projects |

---

## ⚙️ How It Works

1. Users register and create their accounts.
2. Passwords are hashed before being stored in MongoDB.
3. Registered users log in to access their dashboard.
4. Users can maintain their personal profiles.
5. Developers can submit project ideas and problem descriptions.
6. Projects can be explored by technology category.
7. Users can communicate through the messaging feature.

---

## 📁 Project Structure

```text
work_zone/
│
├── public/
│   └── Images and static assets
│
├── views/
│   ├── index.ejs
│   ├── home.ejs
│   ├── login.ejs
│   ├── signup.ejs
│   ├── user.ejs
│   ├── about.ejs
│   ├── service.ejs
│   ├── products.ejs
│   └── products1-5.ejs
│
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

---

## 🚀 Installation & Setup

### 1. Download the repository

Download or clone the repository and open the project folder.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory.

```env
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
```

### 4. Start the application

```bash
npm start
```

### 5. Open in your browser

```text
http://localhost:3000
```

---

## 🔐 Authentication & Security

- Password hashing using bcrypt
- Session-based user authentication
- MongoDB-backed session storage
- Environment variables for sensitive configuration
- Authentication checks for user dashboards

---

## 🔮 Future Enhancements

- Real-time messaging using WebSockets
- Advanced project search and filtering
- Developer connection and collaboration requests
- Project editing and deletion
- Improved user interface
- Enhanced security and authorization
- Cloud deployment

---

## 🎯 Learning Outcomes

- Full Stack Web Development
- Backend Development using Node.js and Express.js
- MongoDB Database Management
- User Authentication and Session Management
- API Development
- Server-Side Rendering using EJS

---

## 👨‍💻 GitHub Profile

- [GitHub — Vaibhav More](https://github.com/vaibhavmore04)
- [LinkedIn](https://www.linkedin.com/in/vaibhav-more-a80399325)

---

⭐ If you find this project interesting, consider giving it a star!
