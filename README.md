# Task Manager Backend API

A RESTful API for task management built with Express.js and MongoDB.

## Features

- ✅ **CRUD Operations**: Create, Read, Update, Delete tasks
- ✅ **Task Status Management**: pending, in-progress, completed
- ✅ **Search Functionality**: Search tasks by title or description
- ✅ **Filter by Status**: Filter tasks by their current status
- ✅ **Pagination**: Support for paginated results
- ✅ **RESTful API**: Clean REST endpoints with proper HTTP methods

## Tech Stack

- **Backend Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Environment**: Node.js
- **Additional**: CORS, Body Parser, dotenv

## Project Structure

```
backend/
├── config/
│   └── database.js          # MongoDB connection configuration
├── models/
│   └── Task.js              # Task schema and model
├── routes/
│   └── tasks.js             # Task API routes
├── server.js                # Express server setup
├── package.json             # Dependencies and scripts
├── .env                     # Environment variables
└── README.md                # This file
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)

### Setup Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Update `.env` file with your MongoDB connection string:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/taskmanager
   NODE_ENV=development
   ```

3. **Start MongoDB:**
   - **Local MongoDB**: Start your local MongoDB service
   - **MongoDB Atlas**: Use your Atlas connection string in `.env`

4. **Start the server:**
   ```bash
   # Development mode (with nodemon)
   npm run dev
   
   # Production mode
   npm start
   ```

The API will be available at `http://localhost:5000`

## API Endpoints

### Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description | Query Parameters |
|--------|----------|-------------|------------------|
| GET | `/tasks` | Get all tasks | `status`, `search`, `page`, `limit` |
| GET | `/tasks/:id` | Get single task | - |
| POST | `/tasks` | Create new task | - |
| PUT | `/tasks/:id` | Update task | - |
| DELETE | `/tasks/:id` | Delete task | - |

### Query Parameters

- **status**: Filter by task status (`pending`, `in-progress`, `completed`)
- **search**: Search in title and description (case-insensitive)
- **page**: Page number for pagination (default: 1)
- **limit**: Number of tasks per page (default: 10)

### Example API Calls

**Get all tasks:**
```bash
GET /api/tasks
```

**Search tasks:**
```bash
GET /api/tasks?search=meeting
```

**Filter by status:**
```bash
GET /api/tasks?status=pending
```

**Pagination:**
```bash
GET /api/tasks?page=2&limit=5
```

**Combined filters:**
```bash
GET /api/tasks?status=in-progress&search=project&page=1&limit=10
```

**Create a task:**
```bash
POST /api/tasks
Content-Type: application/json

{
  "title": "Complete project documentation",
  "description": "Write comprehensive documentation for the task manager API",
  "status": "pending"
}
```

**Update a task:**
```bash
PUT /api/tasks/64f1a2b3c4d5e6f7a8b9c0d1
Content-Type: application/json

{
  "title": "Updated task title",
  "description": "Updated description",
  "status": "in-progress"
}
```

**Delete a task:**
```bash
DELETE /api/tasks/64f1a2b3c4d5e6f7a8b9c0d1
```

## Task Schema

```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  title: String,                    // Required, max 100 characters
  description: String,              // Required, max 500 characters
  status: String,                   // Enum: 'pending', 'in-progress', 'completed'
  createdAt: Date,                  // Auto-generated timestamp
  updatedAt: Date                   // Auto-updated timestamp
}
```

## Response Format

### Success Response
```javascript
// GET /api/tasks
{
  "tasks": [...],
  "totalPages": 3,
  "currentPage": 1,
  "total": 25
}

// POST, PUT /api/tasks
{
  "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
  "title": "Task title",
  "description": "Task description",
  "status": "pending",
  "createdAt": "2023-09-01T10:30:00.000Z",
  "updatedAt": "2023-09-01T10:30:00.000Z"
}
```

### Error Response
```javascript
{
  "message": "Error description"
}
```

## Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request
- `404` - Not Found
- `500` - Internal Server Error

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | 5000 |
| `MONGODB_URI` | MongoDB connection string | mongodb://localhost:27017/taskmanager |
| `NODE_ENV` | Environment mode | development |

## Development

### Running in Development Mode
```bash
npm run dev
```
Uses nodemon for automatic server restart on file changes.

### Testing the API
You can test the API using:
- **Postman** or **Insomnia** for GUI testing
- **curl** for command line testing
- **Thunder Client** VS Code extension

### Example curl commands:
```bash
# Get all tasks
curl http://localhost:5000/api/tasks

# Create a task
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Task","description":"This is a test task"}'

# Update a task
curl -X PUT http://localhost:5000/api/tasks/TASK_ID \
  -H "Content-Type: application/json" \
  -d '{"status":"completed"}'

# Delete a task
curl -X DELETE http://localhost:5000/api/tasks/TASK_ID
```

## Production Deployment

1. Set `NODE_ENV=production` in environment
2. Use a production MongoDB instance (MongoDB Atlas recommended)
3. Deploy to services like:
   - Heroku
   - Railway
   - DigitalOcean App Platform
   - AWS Elastic Beanstalk
   - Vercel (for serverless)

## Error Handling

The API includes comprehensive error handling:
- Input validation
- Database connection errors
- Resource not found errors
- Server errors with proper status codes

## Security Considerations

- CORS enabled for cross-origin requests
- Input validation and sanitization
- Error messages don't expose sensitive information
- Environment variables for sensitive configuration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License
