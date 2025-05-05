# 🤖 AyushAi – Custom Chatbot Web App

AyushAi is a full-stack, rule-based chatbot application built using the MERN (MongoDB, Express, React, Node.js) stack. Unlike typical AI bots, AyushAi does **not use OpenAI, ChatGPT, or any external APIs** — it uses a custom-built Q&A database to generate intelligent, context-aware responses based on user queries.

---

## 🧠 Why AyushAi?

- No dependency on expensive or rate-limited AI APIs.
- Easily extendable with your own knowledge base.
- Educational full-stack project demonstrating frontend-backend-database integration.
- Clean UI and RESTful architecture.

---

## 🛠 Tech Stack

| Layer       | Tech                             |
|-------------|----------------------------------|
| Frontend    | React.js, JavaScript, CSS        |
| Backend     | Node.js, Express.js              |
| Database    | MongoDB with Mongoose            |
| UI Styling  | Custom CSS (can add Tailwind)    |

---

## 🚀 Features

- 💬 Interactive chat interface
- 🧠 Rule-based response system
- 🔎 Database-driven Q&A matching
- 🔧 Easily add or edit Q&A entries
- 🖥 Responsive and clean UI
- 🛠 RESTful backend with organized route structure

---

## 📁 Project Structure

AyushAi/<br>
│<br>
├── Backend/ # Node.js & Express backend<br>
│ ├── controllers/ # Logic for chatbot and Q&A handling<br>
│ ├── models/ # Mongoose schemas<br>
│ ├── routes/ # Express routes<br>
│ ├── app.js # Entry point<br>
│ └── .env # Environment variables<br>
│<br>
├── Frontend/ # React.js frontend<br>
│ ├── public/ # Static files<br>
│ ├── src/
│ │ ├── components/ # Reusable UI components<br>
│ │ ├── pages/ # Page-level components (Chat UI)<br>
│ │ ├── App.js # Main App logic<br>
│ │ └── index.js # React entry point<br>
│<br>
├── README.md<br>
└── .gitignore<br>

