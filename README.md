# Unisphere Exam Platform - Backend

A modern, TypeScript-based examination system backend built with Express.js and PostgreSQL. This platform provides a complete solution for creating, managing, and taking online exams with real-time result tracking.

## Features

- **User Management**
  - User registration and authentication with JWT
  - Bulk user creation with automated welcome emails
  - Admin authentication and authorization

- **Exam Management**
  - Create and manage exams with custom durations and schedules
  - Support for multiple-choice questions with images
  - Image upload functionality for questions
  - Automatic exam scheduling with start/end times

- **Exam Taking**
  - Timed exam sessions
  - Real-time answer submission
  - Automatic session management

- **Results & Analytics**
  - Automatic scoring and result calculation
  - Detailed result viewing for students and admins
  - Individual and bulk result retrieval
  - Answer analysis with correct/incorrect feedback

## Tech Stack

- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer
- **Email**: Nodemailer (Gmail service)
- **Password Hashing**: bcrypt

## Prerequisites

- Node.js (v16 or higher)
- PostgreSQL database
- Gmail account (for email notifications)

## Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd Exam-Platform-backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Setup**

Create a `.env` file in the root directory with the following variables:

```env
# Database
DATABASE_URL=postgres://user:password@host:port/database

# JWT Secret
JWT_SECRET=your-secure-jwt-secret-key

# Server
PORT=3000

# Email Configuration (for welcome emails)
EMAIL=your-gmail@gmail.com
PASSWORD=your-gmail-app-password
```

> **Note**: For Gmail, you need to use an [App Password](https://support.google.com/accounts/answer/185833) instead of your regular password.

4. **Database Setup**

```bash
# Push schema to database
npm run db:push

# (Optional) Seed sample exam data
npm run db:seed
```

5. **Start the server**

```bash
# Development mode (with hot reload)
npm run dev

# Production mode
npm run build
npm start
```

The server will run at `http://localhost:3000` (or your configured PORT).

## API Documentation

### Base URL
All endpoints are prefixed with `/api`

### Response Format

**Success Response:**
```json
{
  "data": {
    // Response data
  }
}
```

**Error Response:**
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Error description"
  }
}
```

## API Endpoints

### Authentication (`/api/auth`)

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123",
  "username": "JohnDoe"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123"
}

Response:
{
  "data": {
    "user": { "id": "...", "email": "...", "username": "..." },
    "token": "jwt-token"
  }
}
```

#### Get Current User
```http
GET /api/auth/me
Authorization: Bearer {token}
```

#### Logout
```http
POST /api/auth/logout
Authorization: Bearer {token}
```

---

### Admin Routes (`/api/admin`)

#### Admin Login
```http
POST /api/admin/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "adminPassword"
}

Response:
{
  "data": {
    "admin": { "id": "...", "email": "...", "name": "..." },
    "token": "jwt-token"
  }
}
```

#### Get All Exams
```http
GET /api/admin/exams
Authorization: Bearer {admin-token}
```

#### Create Exam
```http
POST /api/admin/exams
Authorization: Bearer {admin-token}
Content-Type: application/json

{
  "title": "Midterm Exam",
  "description": "Computer Science Midterm",
  "duration": 60,
  "startTime": "2024-01-20T10:00:00Z",
  "endTime": "2024-01-20T12:00:00Z",
  "questions": [
    {
      "text": "What is 2+2?",
      "imageUrls": ["https://example.com/image1.jpg"],
      "options": [
        { "text": "3", "correct": false },
        { "text": "4", "correct": true },
        { "text": "5", "correct": false }
      ]
    }
  ]
}
```

#### Get Exam Details
```http
GET /api/admin/exams/:examId
Authorization: Bearer {admin-token}
```

#### Delete Exam
```http
DELETE /api/admin/exams/:examId
Authorization: Bearer {admin-token}
```
> Deletes exam and all related sessions, answers, questions, and options in a single transaction.

#### Get All Results for an Exam
```http
GET /api/admin/exams/:examId/results
Authorization: Bearer {admin-token}

Response:
{
  "data": [
    {
      "sessionId": "...",
      "userId": "...",
      "userEmail": "user@example.com",
      "username": "JohnDoe",
      "score": 85.5,
      "totalQuestions": 10,
      "startTime": "...",
      "endTime": "...",
      "completed": true,
      "answers": [...]
    }
  ]
}
```

#### Get Specific Student's Result
```http
GET /api/admin/exams/:examId/results/:userId
Authorization: Bearer {admin-token}

Response:
{
  "data": {
    "sessionId": "...",
    "score": 85.5,
    "totalQuestions": 10,
    "correctAnswers": 8,
    "answers": [
      {
        "questionId": "...",
        "questionText": "What is 2+2?",
        "selectedOptionId": "...",
        "selectedOptionText": "4",
        "correctOptionId": "...",
        "correctOptionText": "4",
        "isCorrect": true
      }
    ]
  }
}
```

#### Get All Users
```http
GET /api/admin/users
Authorization: Bearer {admin-token}
```

#### Bulk Create Users
```http
POST /api/admin/users/bulk
Authorization: Bearer {admin-token}
Content-Type: application/json

{
  "users": [
    {
      "email": "user1@example.com",
      "password": "password123",
      "username": "User1"
    },
    {
      "email": "user2@example.com",
      "password": "password456",
      "username": "User2"
    }
  ]
}

Response:
{
  "data": {
    "message": "Bulk user creation processed. 2 users created, 0 skipped.",
    "created": [...],
    "skipped": []
  }
}
```
> Automatically sends welcome emails with credentials to newly created users.

#### Upload Image
```http
POST /api/admin/upload-image
Authorization: Bearer {admin-token}
Content-Type: multipart/form-data

Field: image (file)

Response:
{
  "data": {
    "url": "https://unisphere-api.clusterider.tech/api/uploads/images/image-1234567890.jpg",
    "filename": "image-1234567890.jpg"
  }
}
```
> Accepts images up to 5MB. Supported formats: jpg, jpeg, png, gif, etc.

---

### Exam Routes (`/api/exams`)

#### List Available Exams
```http
GET /api/exams
Authorization: Bearer {token}
```
> Returns exams available to the authenticated user.

#### Get Exam Details
```http
GET /api/exams/:examId
Authorization: Bearer {token}
```
> Returns exam information with questions (without correct answers).

#### Start Exam
```http
POST /api/exams/:examId/start
Authorization: Bearer {token}

Response:
{
  "data": {
    "sessionId": "...",
    "examId": "...",
    "startTime": "...",
    "duration": 60
  }
}
```
> Creates an exam session. Only one active session allowed per user per exam.

#### Submit Exam
```http
POST /api/exams/:examId/submit
Authorization: Bearer {token}
Content-Type: application/json

{
  "answers": [
    {
      "questionId": "question-uuid",
      "selectedOptionId": "option-uuid"
    }
  ]
}

Response:
{
  "data": {
    "message": "Exam submitted successfully",
    "score": 75,
    "totalQuestions": 10
  }
}
```

#### Get Exam Results
```http
GET /api/exams/:examId/results
Authorization: Bearer {token}

Response:
{
  "data": {
    "sessionId": "...",
    "score": 75,
    "totalQuestions": 10,
    "answers": [
      {
        "questionId": "...",
        "questionText": "What is 2+2?",
        "selectedOptionId": "...",
        "selectedOptionText": "4",
        "isCorrect": true
      }
    ]
  }
}
```

#### Get All User Results
```http
GET /api/exams/results
Authorization: Bearer {token}
```
> Returns all exam results for the authenticated user.

---

## Error Codes

| Code | Description |
|------|-------------|
| `VALIDATION_ERROR` | Invalid or missing input data |
| `AUTH_ERROR` | Authentication failed or invalid credentials |
| `NOT_FOUND` | Resource not found |
| `SESSION_EXISTS` | Active exam session already exists |
| `INVALID_TIME` | Exam not available at this time |
| `SESSION_NOT_FOUND` | No active exam session found |
| `RESULTS_NOT_FOUND` | No completed exam session found |
| `SERVER_ERROR` | Internal server error |

## Project Structure

```
src/
├── db/
│   ├── index.ts           # Database connection setup
│   ├── schema.ts          # Database schema (tables, relations)
│   └── migrations/        # Auto-generated migrations
├── middleware/
│   ├── auth.ts            # User authentication middleware
│   └── admin-auth.ts      # Admin authentication middleware
├── routes/
│   ├── auth.ts            # User authentication routes
│   ├── admin.ts           # Admin management routes
│   └── exams.ts           # Exam-related routes
├── scripts/
│   └── init-data.ts       # Database seeding script
├── types/
│   └── express.ts         # TypeScript type definitions
├── utils/
│   └── email.ts           # Email utility functions
└── index.ts               # Application entry point

uploads/
└── images/                # Uploaded exam question images
```

## Database Schema

### Tables
- **admins** - Administrator accounts
- **users** - Student/examinee accounts
- **exams** - Exam definitions
- **questions** - Exam questions with optional images
- **question_options** - Multiple choice options for questions
- **exam_sessions** - User exam attempts
- **exam_answers** - User's submitted answers

## Development Scripts

```bash
# Development
npm run dev              # Start dev server with hot reload

# Production
npm run build            # Compile TypeScript to JavaScript
npm start                # Run production server

# Database
npm run db:generate      # Generate migration files
npm run db:push          # Apply schema changes to database
npm run db:studio        # Open Drizzle Studio (database GUI)
npm run db:seed          # Seed sample exam data
```

## File Upload Configuration

- **Location**: `/uploads/images`
- **Max Size**: 5MB per image
- **Allowed Types**: All image formats (jpg, png, gif, etc.)
- **Access**: Static files served at `/api/uploads/images`

## Email Notifications

The system automatically sends welcome emails when users are created in bulk via the admin panel. Emails include:
- Username
- Plain text password (for first login)
- Login instructions

Configure Gmail credentials in `.env` to enable this feature.

## Security Features

- Password hashing with bcrypt (10 salt rounds)
- JWT-based authentication with configurable expiration
- Separate admin and user authentication
- Protected routes with middleware validation
- SQL injection prevention via Drizzle ORM
- File upload validation and size limits

## License

ISC

## Contributing

Contributions are welcome! Please follow the existing code style and add tests for new features.

---

**Built with ❤️ for the Unisphere platform**
