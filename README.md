# 🎓 Edu-Nav – AI-Powered Educational Guidance Platform

Edu-Nav is a full-stack web platform designed to simplify educational decision-making for students by providing structured guidance, personalized recommendations, and intuitive navigation through academic options.

---

## 🚀 Overview

Choosing the right educational path can be overwhelming due to the abundance of information and lack of personalized guidance. Edu-Nav addresses this problem by offering a centralized platform where students can explore options, receive AI-powered suggestions, and make informed decisions.

The platform integrates **modern web technologies** with **AI-driven insights** to deliver a seamless and scalable experience.

---

## ✨ Features

* 🎯 **Personalized Guidance**
  Helps students explore suitable career and education paths

* 🤖 **AI-Powered Recommendations**
  Uses LLM APIs to generate insights based on user input

* 🔐 **Authentication System**
  Secure user login and session management

* 📊 **Dynamic Data Handling**
  Fetches and displays relevant educational content

* 🌐 **Responsive UI**
  Clean and interactive frontend built for smooth user experience

* 🔁 **Scalable Architecture**
  Designed with modular backend and RESTful APIs

---

## 🧠 System Architecture

```mermaid
graph TD
    A[User Interface - React] --> B[Frontend Logic]
    B --> C[API Requests]

    subgraph Backend
        C --> D[Node.js + Express]
        D --> E[Authentication]
        D --> F[AI Integration - Gemini API]
        D --> G[Database Operations]
    end

    G --> H[(MongoDB)]
    F --> I[AI Response]
    I --> B
```

---

## ⚙️ Tech Stack

### 🖥 Frontend

* React.js
* Redux (State Management)
* Tailwind CSS

### 🧠 Backend

* Node.js
* Express.js
* REST APIs

### 🤖 AI Integration

* Gemini API (for intelligent recommendations)

### 🗄 Database

* MongoDB

### 🛠 Tools

* Git & GitHub
* Postman

---

## 🔄 Execution Flow

```
User Input → Frontend → API Call → Backend Processing → AI Integration → Database → Response → UI Update
```

---

## 📊 Current Capabilities

* Provides structured educational navigation
* Generates AI-based recommendations
* Handles user authentication and data storage
* Ensures smooth interaction between frontend and backend

---

## 🚧 Future Enhancements

* 📊 Advanced recommendation engine with better personalization
* 📱 Mobile-friendly optimization
* 📈 Analytics dashboard for user insights
* 🔍 Smart filtering and ranking of courses/institutions

---

## ⚠️ Limitations

* AI recommendations depend on prompt quality
* Limited dataset for deep personalization
* Currently optimized for moderate-scale usage

---

## ▶️ Getting Started

### Clone the Repository

```bash
git clone https://github.com/rounak1208/SIH
cd SIH
```

### Install Dependencies

#### Frontend

```bash
cd frontend
npm install
npm start
```

#### Backend

```bash
cd backend
npm install
npm start
```

---

## 📂 Project Structure

```
SIH/
│── frontend/
│── backend/
│── routes/
│── models/
│── controllers/
```

---

## 🤝 Contribution

Contributions are welcome!
Feel free to fork the repository and submit pull requests.

---

## 📌 Note

This project was developed as part of a problem-solving initiative to improve access to educational guidance using modern web and AI technologies.

---

## ⭐ Acknowledgements

* Gemini API
* Open-source libraries and tools

```
```
