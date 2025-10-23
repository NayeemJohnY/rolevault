# 🚀 RoleVault
>A modern, full-stack web app with role-based access control, user management, file operations, and request approval workflows. Built with React, Express, MongoDB, and JWT authentication.

## 🏗️ Architecture

**Backend (Express + MongoDB)**
- Unified auth middleware (`auth.js`)
- Universal response handler (`responseHandler.js`)
- Consolidated validation (Joi)
- Streamlined route handlers

**Frontend (React + Tailwind CSS)**
- Universal API hook (`useApi.js`)
- Simplified auth context
- Paginated data hook (`usePaginatedData.js`)
- Streamlined components

## 🔧 Prerequisites

Before running the project, make sure you have:

1. **Node.js** (v16 or higher) and **npm**
2. **MongoDB Atlas account** (cloud database)

## ⚙️ Environment Setup

### MongoDB Atlas Setup
1. Create account at [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a new cluster (free tier works fine)
3. Create a database user with read/write permissions
4. Whitelist your IP address (or use `0.0.0.0/0` for development)
5. Get your connection string

### Environment Variables
Copy `backend/.env.example` to `backend/.env` and update:
```bash
TESTENV=staging
MONGODB_URI=mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRE=7d
ROLE_VAULT_ENCRYPTION_KEY=role-vault-encryption-key
MAX_FILE_SIZE=10485760
```
## 🚀 Running the Application

After setting up the environment variables, you can start the application using below commands

```bash
# Make scripts executable (Linux/Mac)
chmod +x start-app.sh

# Start the application
./start-app.sh

# OR
# Start the application by seeding data to database
./start-app.sh --seed

# Access the app
# Open http://localhost:5000 (prod) in your browser
# Open http://localhost:5001 (staging) in your browser
```

## 👤 User Roles & Test Users

- **Admin**: admin@rolevault.com / admin123
- **Contributor**: contributor@rolevault.com / contributor123
- **Viewer**: viewer@rolevault.com / viewer123

## 🔑 Features

- Role-based access control (Admin, Contributor, Viewer)
- JWT authentication
- User management (Admin)
- API key management
- File upload/download with permissions
- Request approval workflow
- Drag-and-drop dashboard widgets (@dnd-kit)
- Dark/light theme (Tailwind CSS)
- Responsive design
- Real-time notifications
- Form validation (Joi)
- Consistent error handling
- Security headers & rate limiting
- **Random engagement popups** - Dynamic overlay popups that appear at random intervals across all pages with helpful tips and information
- **Smart popup management** - User-friendly popup system with snooze functionality and session limits

## 📁 Project Structure

```
RoleVault/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── contexts/
│   │   └── utils/
│   └── public/
└── backend/
    ├── routes/
    ├── models/
    ├── middleware/
    ├── utils/
    └── scripts/
```

## 🎯 API Endpoints (Simplified)

All endpoints return:
```json
{
    "success": true|false,
    "message": "Status message",
    "data": { ... },
    "errors": [ ... ]
}
```

**Authentication**
- `POST /api/auth/register` - Register
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/me` - Update profile

**Users (Admin only)**
- `GET /api/users` - List users (paginated)
- `POST /api/users` - Create user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

**API Keys**
- `GET /api/apikeys` - List API keys
- `POST /api/apikeys` - Create API key
- `DELETE /api/apikeys/:id` - Delete API key

**Requests**
- `GET /api/requests` - List requests
- `POST /api/requests` - Submit request
- `PUT /api/requests/:id/review` - Review request (Admin)

**Files**
- `POST /api/files/upload` - Upload file
- `GET /api/files` - List files
- `GET /api/files/:id/download` - Download file

**Dashboard**
- `GET /api/dashboard/stats` - Dashboard stats

## 🧪 Testing

- All components have `data-testid` attributes for Playwright testing

## 🛡️ Security

- Helmet.js for security headers
- Rate limiting (100 requests/15 min)
- JWT token expiration
- Password hashing (bcrypt)
- Input validation (Joi)
- CORS configuration
- File upload restrictions

## 🌙 Development Notes

- Modern JavaScript & React hooks
- File uploads stored in `backend/uploads/`
- JWT tokens expire after 24 hours
- Passwords hashed with bcryptjs (salt rounds: 10)

## 📦 Technology Stack

**Backend**: Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs, Multer, Joi
**Frontend**: React 18, React Router v6, @dnd-kit, Tailwind CSS, Axios, React Hot Toast

## 📚 Learn More

- Backend: Express.js, MongoDB, Mongoose
- Frontend: React, Context API, Hooks
- Styling: Tailwind CSS
- Auth: JWT, role-based middleware
- Validation: Joi
- File Handling: Multer
