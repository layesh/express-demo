# Express Task Manager

A full-stack Task Manager web application built with Express.js and MongoDB. This CRUD application allows users to create, view, edit, and delete tasks with a simple and intuitive interface.

## 🚀 Technologies

### Backend
- **Express.js** (v4.21.0) - Node.js web framework
- **Mongoose** (v8.7.0) - MongoDB object modeling
- **Node.js** with Nodemon - Development server with auto-reload
- **dotenv** - Environment variable management

### Frontend
- **Vanilla JavaScript** - Plain DOM manipulation
- **Axios** - HTTP client for API requests
- **HTML5/CSS3** - Markup and styling
- **Font Awesome** - Icon library

### Deployment
- **Docker** & **Docker Compose** - Containerization
- **MongoDB** - NoSQL database
- **Mongo Express** - MongoDB admin UI

## 📁 Project Structure

```
/express-demo/
├── app.js                      # Main Express application entry point
├── package.json                # Project dependencies
├── Dockerfile                  # Docker configuration
├── docker-compose.yaml         # Multi-container orchestration
│
├── /controllers/
│   └── tasks.controller.js     # Business logic for task operations
│
├── /models/
│   └── task.model.js           # Mongoose schema for tasks
│
├── /routes/
│   └── tasks.route.js          # API route definitions
│
├── /db/
│   └── connect.js              # MongoDB connection setup
│
├── /middlewares/
│   ├── async.js                # Async error wrapper
│   ├── error-handler.js        # Global error handling
│   └── not-found.js            # 404 handler
│
├── /errors/
│   └── custom-error.js         # Custom error class
│
└── /public/                    # Static frontend files
    ├── index.html              # Task list page
    ├── task.html               # Edit task page
    ├── browser-app.js          # Main frontend logic
    ├── edit-task.js            # Edit task logic
    └── *.css                   # Stylesheets
```

## ✨ Features

### Backend API Endpoints
- `GET /api/v1/tasks` - Fetch all tasks
- `POST /api/v1/tasks` - Create new task
- `GET /api/v1/tasks/:id` - Get single task by ID
- `PATCH /api/v1/tasks/:id` - Update task (name/completion status)
- `DELETE /api/v1/tasks/:id` - Delete task

### Frontend Features
- View all tasks with loading states
- Create new tasks via form submission
- Delete tasks with confirmation
- Edit task name and completion status
- Real-time UI updates
- Success/error notifications with auto-dismiss

### Data Validation
- Task name: required, max 20 characters
- Default completion status: false
- MongoDB ObjectID for unique identification

## 🛠️ Prerequisites

Choose one of the following:

### Option 1: Docker (Recommended)
- Docker
- Docker Compose

### Option 2: Local Development
- Node.js (v14 or higher)
- MongoDB (running locally or remote instance)

## 🚀 Getting Started

### Option 1: Run with Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd express-demo
   ```

2. **Start all services with Docker Compose**
   ```bash
   docker-compose up -d
   ```

   This will start three services:
   - **MongoDB** on port `27017`
   - **Mongo Express** (admin UI) on port `8081`
   - **Express App** on port `5000`

3. **Access the application**
   - Task Manager: http://localhost:5000
   - Mongo Express UI: http://localhost:8081
     - Username: `user`
     - Password: `1234`

4. **Stop the services**
   ```bash
   docker-compose down
   ```

5. **Stop and remove volumes (clean slate)**
   ```bash
   docker-compose down -v
   ```

### Option 2: Run Locally

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd express-demo
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**

   Create a `.env` file in the root directory:
   ```env
   MONGO_URI=mongodb://admin:password@localhost:27017/task-manager?authSource=admin
   PORT=5000
   ```

   Or for a local MongoDB without authentication:
   ```env
   MONGO_URI=mongodb://localhost:27017/task-manager
   PORT=5000
   ```

4. **Start MongoDB**

   Make sure MongoDB is running on your system. If using Docker:
   ```bash
   docker run -d -p 27017:27017 --name mongodb \
     -e MONGO_INITDB_ROOT_USERNAME=admin \
     -e MONGO_INITDB_ROOT_PASSWORD=password \
     mongo
   ```

5. **Start the application**
   ```bash
   npm start
   ```

6. **Access the application**
   - Open your browser and navigate to http://localhost:5000

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGO_URI` | MongoDB connection string | Required |
| `PORT` | Application port | `5000` |

### Docker Compose Services

| Service | Port | Credentials |
|---------|------|-------------|
| MongoDB | 27017 | admin/password |
| Mongo Express | 8081 | user/1234 |
| Express App | 5000 | - |

## 📊 Database Schema

### Task Model
```javascript
{
  name: {
    type: String,
    required: true,
    maxlength: 20,
    trim: true
  },
  completed: {
    type: Boolean,
    default: false
  }
}
```

## 🏗️ Architecture

The project follows the **MVC (Model-View-Controller)** pattern:
- **Model**: Mongoose schemas in `/models`
- **View**: Static HTML/CSS/JS in `/public`
- **Controller**: Business logic in `/controllers`
- **Routes**: Endpoint definitions in `/routes`

## 🧪 API Testing

You can test the API using curl, Postman, or any HTTP client:

```bash
# Get all tasks
curl http://localhost:5000/api/v1/tasks

# Create a new task
curl -X POST http://localhost:5000/api/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{"name": "My new task"}'

# Update a task
curl -X PATCH http://localhost:5000/api/v1/tasks/<task-id> \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete a task
curl -X DELETE http://localhost:5000/api/v1/tasks/<task-id>
```

## 📝 Development

The application uses Nodemon for development, which automatically restarts the server when file changes are detected.

```bash
npm start  # Runs nodemon app.js
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

ISC

## 👤 Author

Your Name

---

Made with ❤️ using Express.js and MongoDB
