# 💬 IntelliChat
### AI-Powered Smart Messaging

IntelliChat is a real-time chat application that uses AI to suggest your next reply. Click one button, and AI reads the conversation and drafts a message you can review, edit and send.

---

## 📸 Screenshots

<img src="/frontend/public/screenshots/intellichat-chat.webp" width="800" />
<img src="/frontend/public/screenshots/intellichat-ai-response.webp" width="800" />

---

🔗 **[Live Demo](https://intellichat-frontend-d8rz.onrender.com/login)**

---

## ✨ Features
- Sign up and log in (JWT)
- Real-time chat between users (Socket.IO)
- **IntelliChat button**: reads the conversation and drafts the next reply for whichever user clicks it
- The draft appears in a modal. Edit it or send it. Nothing sends until you approve.

---

## 🖥️ How It Works

1. **Start chatting** with another user
2. **Click "IntelliChat"** when you want help with a reply
3. **AI reads** the conversation and drafts the next message
4. **Review** the draft in the modal
5. **Send** it as-is, or edit first

**Example:**

```
User A: "Hey, do you still need a quote on the computer repair?"
User B: [clicks IntelliChat]

AI drafts: "Yes, the screen is still not working and maybe need a new one. How much do you charge?"

User B: [reviews, sends]
```

---

## 🛠️ Tech Stack

**Frontend**
- React
- Context API (state management)
- Socket.IO Client (real-time)
- Custom CSS styling

**Backend**
- Node.js
- Express.js
- Socket.IO (WebSocket real-time messaging)
- JWT Authentication

**Database**
- MongoDB Atlas: users and message history

**AI Integration**
- AI API: gets the conversation, returns a suggested next message

**Deployment**
- Render: frontend and backend as two separate services
- MongoDB Atlas (database)

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- AI API key (OpenAI, Anthropic, or Google)
- JWT secret for authentication

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ryoshi1001/IntelliChat.git
   cd IntelliChat
   ```

2. **Install frontend dependencies:**
   ```bash
   cd frontend
   npm install
   ```

3. **Install backend dependencies:**
   ```bash
   cd ../server
   npm install
   ```

4. **Set up environment variables:**

   Create `.env` in server folder:
   ```bash
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   AI_API_KEY=your_ai_api_key_here
   PORT=5000
   ```

   Create `.env.local` in frontend folder:
   ```bash
   REACT_APP_API_URL=http://localhost:5000
   REACT_APP_SOCKET_URL=http://localhost:5000
   ```

5. **Run the backend:**
   ```bash
   cd server
   npm run dev
   ```

6. **Run the frontend:**
   ```bash
   cd frontend
   npm run dev
   ```

7. **Open your browser:**
   ```
   http://localhost:3000
   ```

---

## 📦 Deployment

**Backend (Render web service):**
1. Connect the GitHub repo, root folder `server`
2. Add environment variables: `MONGODB_URI`, `JWT_SECRET`, `AI_API_KEY`
3. Allow the frontend's address in Socket.IO CORS

**Frontend (Render static site):**
1. Connect the GitHub repo, root folder `frontend`
2. Add environment variables: `REACT_APP_API_URL`, `REACT_APP_SOCKET_URL` (the backend's Render address)

**Database:**
- MongoDB Atlas: allow Render's network access, add the connection string

---

## 🎓 What I Learned

**1. Real-time communication with Socket.IO**
Managing WebSocket connections, handling disconnections, broadcasting messages, and delivering messages in real time.

**2. Context API for state management**
Using React's Context API to manage global state across components, especially for user authentication and chat data.

**3. JWT authentication flow**
Implementing user authentication with JSON Web Tokens, protecting routes, and managing user sessions.

**4. MongoDB data modeling**
Designing schemas for users, messages, and conversations. Understanding document relationships and querying patterns.

**5. AI context integration**
Sending conversation history to an AI model for context-aware replies. Balancing context length with API costs.

**6. Express.js backend architecture**
Building REST APIs, middleware chains, error handling, and integrating Socket.IO with Express.

---

## 📄 License

MIT. Free to use and modify.

---

## 🤝 Contact

Built by Ryoshi1001. Started from GreatStack's chat tutorial; I built the IntelliChat AI feature and redesigned the UI.

**Thanks for checking out IntelliChat! 💬✨**
