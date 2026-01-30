# 📝 MERN Notes App

A full-stack notes management application built with the MERN stack. Create, read, update, and delete notes with a beautiful, responsive user interface.

## 🎯 Features

- ✅ **Create Notes** - Add new notes with title and description
- ✅ **View Notes** - Display all notes in a clean card layout
- ✅ **Edit Notes** - Update existing notes
- ✅ **Delete Notes** - Remove notes from your collection
- ✅ **Responsive Design** - Works on desktop and mobile devices
- ✅ **Real-time Updates** - Instant UI updates using React
- ✅ **Docker Support** - Easy deployment with Docker & Docker Compose
- ✅ **RESTful API** - Clean API endpoints for note management

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Fast build tool
- **Axios** - HTTP client
- **React Router** - Client-side routing
- **Animate.css** - Smooth animations
- **SweetAlert2** - Beautiful alerts

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **CORS** - Cross-origin resource sharing
- **Dotenv** - Environment variables

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- **Docker** (optional) - [Download](https://www.docker.com/)

## 🚀 Installation

### Option 1: Manual Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/aaziy/mern-notes-app.git
   cd mern-notes-app
   ```

2. **Install server dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Setup environment variables**

   Create `.env` file in the `server` directory:
   ```bash
   cd ../server
   echo 'MONGODB_URI=your_mongodb_connection_string' > .env
   ```

5. **Start the application**

   Terminal 1 - Start backend:
   ```bash
   cd server
   npm run dev
   ```

   Terminal 2 - Start frontend:
   ```bash
   cd frontend
   npm run dev
   ```

   The app will open at `http://localhost:5173`

### Option 2: Docker Compose

1. **Clone the repository**
   ```bash
   git clone https://github.com/aaziy/mern-notes-app.git
   cd mern-notes-app
   ```

2. **Update environment variables** in `docker-compose.yml`

3. **Run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

   The app will be available at `http://localhost`

## 📂 Project Structure

```
mern-notes-app/
├── server/
│   ├── controllers/
│   │   ├── noteController.js
│   │   └── messageController.js
│   ├── models/
│   │   ├── note.js
│   │   └── message.js
│   ├── routes/
│   │   └── routes.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AddNote.jsx
│   │   │   ├── NoteCard.jsx
│   │   │   ├── DetailCard.jsx
│   │   │   └── Head.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── AddForm.jsx
│   │   │   ├── EditForm.jsx
│   │   │   └── NoteDetails.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
└── README.md
```

## 🎨 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/notes` | Get all notes |
| GET | `/api/notes/:id` | Get a specific note |
| POST | `/api/notes` | Create a new note |
| PUT | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

## 💡 Usage

1. **Create a Note**: Click "Add Note" button, fill in title and description, click save
2. **View Details**: Click on any note card to see full details
3. **Edit a Note**: Click the edit button and update the fields
4. **Delete a Note**: Click the delete button to remove a note

## 🔄 Data Flow

```
User Interface (React)
        ↓
   Axios HTTP Calls
        ↓
Express API Server
        ↓
MongoDB Database
```

## 🌟 Future Enhancements

- [ ] User authentication and authorization
- [ ] Search and filter functionality
- [ ] Note categories/tags
- [ ] Rich text editor
- [ ] Dark mode
- [ ] Export notes to PDF
- [ ] Cloud sync
- [ ] Collaborative editing

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 👨‍💻 Author

**Aziq Rauf** - [@aaziy](https://github.com/aaziy)

## 📞 Support

If you encounter any issues, please create an issue in the repository.

---

**Made with ❤️ using MERN Stack**
4. Start the frontend (in a separate terminal)
    ```bash
    cd frontend
    npm run dev
    ```
