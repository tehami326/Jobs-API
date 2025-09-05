# JOBS API

A secure REST API for job tracking and management built with Node.js, Express, and MongoDB. Users can register, authenticate, and manage their job applications with full CRUD operations.

## Features

- **User Authentication**: Register and login with JWT tokens
- **Job Management**: Create, read, update, and delete job entries
- **Security**: Rate limiting, CORS, XSS protection, and input validation
- **User Isolation**: Users can only access their own job entries
- **Error Handling**: Comprehensive error handling with custom error classes

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JSON Web Tokens (JWT)
- **Security**: Helmet, CORS, XSS-Clean, Rate Limiting
- **Password Hashing**: bcryptjs
- **Validation**: Mongoose schema validation

## Project Structure

```
jobs-api/
├── controllers/
│   ├── auth.js              # Authentication controllers
│   └── jobs.js              # Job management controllers
├── db/
│   └── connect.js           # MongoDB connection setup
├── errors/
│   ├── bad-request.js       # 400 error class
│   ├── custom-api.js        # Base error class
│   ├── index.js             # Error exports
│   ├── not-found.js         # 404 error class
│   └── unauthenticated.js   # 401 error class
├── middleware/
│   ├── authentication.js   # JWT authentication middleware
│   ├── error-handler.js     # Global error handler
│   └── not-found.js         # 404 route handler
├── models/
│   ├── Job.js               # Job schema and model
│   └── User.js              # User schema and model
├── routes/
│   ├── auth.js              # Authentication routes
│   └── jobs.js              # Job management routes
├── app.js                   # Main application file
└── package.json
```

## Installation & Setup

### Prerequisites

- Node.js (v14 or higher)
- MongoDB database
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd jobs-api

# Install dependencies
npm install

# Create .env file
touch .env
```

### Environment Variables

Create a `.env` file in the root directory:

```env
MONGO_URI=mongodb://localhost:27017/jobs-api
JWT_SECRET=your_jwt_secret_key_here
JWT_LIFETIME=30d
PORT=3000
```

### Running the Application

```bash
# Development
npm start

# The server will start on http://localhost:3000
```

## API Endpoints

### Authentication Routes

#### Register User
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "user": {
    "name": "John Doe"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Login User
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "user": {
    "name": "John Doe"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Job Routes

All job routes require authentication. Include the token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

#### Get All Jobs
```http
GET /api/v1/jobs
```

**Response:**
```json
{
  "jobs": [
    {
      "_id": "64a1b2c3d4e5f6789abc123",
      "company": "Google",
      "position": "Software Engineer",
      "status": "pending",
      "createdBy": "64a1b2c3d4e5f6789abc456",
      "createdAt": "2023-07-02T10:30:00Z",
      "updatedAt": "2023-07-02T10:30:00Z"
    }
  ],
  "count": 1
}
```

#### Get Single Job
```http
GET /api/v1/jobs/:id
```

#### Create Job
```http
POST /api/v1/jobs
Content-Type: application/json

{
  "company": "Microsoft",
  "position": "Frontend Developer",
  "status": "pending"
}
```

#### Update Job
```http
PATCH /api/v1/jobs/:id
Content-Type: application/json

{
  "company": "Apple",
  "position": "iOS Developer",
  "status": "interview"
}
```

#### Delete Job
```http
DELETE /api/v1/jobs/:id
```

## Data Models

### User Model

```javascript
{
  name: {
    type: String,
    required: true,
    minlength: 3,
    maxlength: 50
  },
  email: {
    type: String,
    required: true,
    unique: true,
    match: email_regex_pattern
  },
  password: {
    type: String,
    required: true,
    minlength: 6
  }
}
```

### Job Model

```javascript
{
  company: {
    type: String,
    required: true,
    maxlength: 30
  },
  position: {
    type: String,
    required: true,
    maxlength: 60
  },
  status: {
    type: String,
    enum: ['interview', 'declined', 'pending'],
    default: 'pending'
  },
  createdBy: {
    type: ObjectId,
    ref: 'User',
    required: true
  }
}
```

## Security Features

### Authentication & Authorization
- **JWT Tokens**: Secure stateless authentication
- **Password Hashing**: bcrypt with salt rounds
- **User Isolation**: Users can only access their own data

### Security Middleware
- **Rate Limiting**: 100 requests per 15 minutes per IP
- **Helmet**: Sets various HTTP headers for security
- **CORS**: Cross-Origin Resource Sharing protection
- **XSS Protection**: Sanitizes user input to prevent XSS attacks

### Error Handling
- **Custom Error Classes**: Structured error responses
- **Input Validation**: Mongoose schema validation
- **Duplicate Key Handling**: Friendly error messages for unique constraints

## Error Responses

The API returns consistent error responses:

```json
{
  "msg": "Error message describing what went wrong"
}
```

### Common Error Status Codes

- **400**: Bad Request (validation errors, missing fields)
- **401**: Unauthorized (invalid credentials, missing token)
- **404**: Not Found (job not found, route not found)
- **500**: Internal Server Error (database issues, server problems)

## Testing the API

### Using cURL

```bash
# Register a user
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@test.com","password":"123456"}'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@test.com","password":"123456"}'

# Create a job (replace TOKEN with actual JWT)
curl -X POST http://localhost:3000/api/v1/jobs \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"company":"Google","position":"Developer","status":"pending"}'
```

### Using Postman

1. Import the API endpoints into Postman
2. Set up an environment variable for the base URL
3. Use the Bearer Token authentication type
4. Set the token from login response in Authorization header

## Deployment

### Environment Setup for Production

```env
NODE_ENV=production
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/jobs-api
JWT_SECRET=your_super_secure_secret_key
JWT_LIFETIME=30d
PORT=5000
```

### Deployment Platforms

The API can be deployed to:
- **Heroku**: Easy deployment with MongoDB Atlas
- **Railway**: Modern deployment platform
- **DigitalOcean**: App platform or droplets
- **Vercel**: Serverless deployment
- **AWS**: EC2, Elastic Beanstalk, or Lambda

## Development

### Available Scripts

```bash
# Start the server
npm start

# Start with nodemon (if installed)
npm run dev
```

### Adding New Features

1. **Controllers**: Add new route handlers in `controllers/`
2. **Models**: Define new schemas in `models/`
3. **Routes**: Add new route definitions in `routes/`
4. **Middleware**: Add custom middleware in `middleware/`
5. **Errors**: Create custom error classes in `errors/`

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

If you encounter any issues or have questions:

1. Check the error messages in the API responses
2. Verify your environment variables are set correctly
3. Ensure MongoDB is running and accessible
4. Check that all required fields are provided in requests
5. Verify JWT tokens are valid and not expired

## Author

**Muhammad Tehami** - Full Stack Developer & API Architecture

---

**Built with ❤️ using Node.js and Express**