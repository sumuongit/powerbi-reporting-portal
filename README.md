# Power BI Reporting Portal

A web-based Business Intelligence (BI) reporting portal built with Node.js, Express.js, MongoDB and Vue.js. The application provides user authentication and management, password recovery, and access to Power BI reports through a protected backend API.

## Features

### User Authentication and Management
- User registration and sign-in.
- Password hashing using bcrypt.
- JWT-based authentication.
- Access token and refresh token handling.
- Role and account status management.
- User listing, updating and deletion.

### Password Recovery
- Forgot-password functionality through email.
- Secure password reset tokens.
- Token validation and expiration.
- Password updates with bcrypt hashing.

### Power BI Integration
- Integration with Microsoft Power BI reports.
- Protected report access through an authenticated API endpoint.
- Generation of time-limited signed tokens for report access.

### Backend Structure
- Express.js routes and controllers.
- Separate service and data access layers for user operations.
- MongoDB integration using Mongoose.
- Middleware for JWT verification.
- Environment-based application configuration.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | Vue.js, Vuetify |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Reporting | Microsoft Power BI |
| Email | Nodemailer |
| HTTP Client | Axios |
| Development Tools | Nodemon, ESLint, Prettier, VitePress |

## Project Structure

```text
nodejs-reportweb/
│
├── root/                         # Frontend application
│
├── server/
│   ├── controller/               # Request handling and business logic
│   ├── data/                     # Database operations
│   ├── middleware/               # JWT authentication
│   ├── model/                    # Mongoose models
│   ├── routes/                   # API routes
│   ├── service/                  # Service layer
│   ├── utils/                    # Email and token utilities
│   └── index.js                  # Express application entry point
│
├── package.json
├── package-lock.json
└── README.md
```

## API Overview

All API endpoints are prefixed with `/api`.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/registerEx` | Alternative registration endpoint |
| POST | `/auth/signin` | Authenticate a user |
| POST | `/auth/signout` | Sign out |
| POST | `/auth/refreshToken` | Generate a new access token |
| POST | `/auth/forgotPassword` | Request a password reset |
| POST | `/auth/validateResetToken` | Validate a reset token |
| POST | `/auth/resetPassword` | Reset the password |

### User Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/user/getUsers` | Retrieve users |
| PATCH | `/user/update/:id` | Update user information |
| DELETE | `/user/delete/:id` | Delete a user |

### Reporting

| Method | Endpoint | Description |
|---|---|---|
| GET | `/report/read` | Retrieve a signed report-access token |

Protected endpoints require a valid JWT in the Authorization header.

## Prerequisites

- Node.js and npm
- MongoDB instance
- SMTP email account for registration and password recovery
- Power BI report configuration

## Installation

Clone the repository:

```bash
git clone https://github.com/sumuongit/powerbi-reporting-portal.git

cd powerbi-reporting-portal
```

Install dependencies:

```bash
npm install
```

## Environment Configuration

Create a `.env` file in the project root and configure the required environment variables.

```env
PORT=5004
NODE_ENV=development

DATABASE_CONN=your_mongodb_connection_string
SECRET_KEY=your_jwt_secret

DEV_ORIGIN=http://localhost:4202
PRO_ORIGIN=your_production_url

SMTP_HOST=your_smtp_host
SMTP_PORT=your_smtp_port
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
```

Use your own database, email and application configuration. Never commit actual credentials or secret keys to the repository.

## Running the Application

Start the frontend and backend development processes:

```bash
npm run dev
```

Start only the backend:

```bash
npm run dev-server
```

Run the frontend development server:

```bash
npm run root:dev
```

Build the frontend:

```bash
npm run root:build
```

Run code linting:

```bash
npm run lint
```

## Security Notes

- Keep database credentials, SMTP credentials and JWT secrets in environment variables.
- Use HTTPS in production.
- Protect report access with appropriate authentication and authorization.
- Configure CORS to allow only trusted application origins.
- Use secure password reset and token-handling practices.

## License

This project is available for learning and demonstration purposes. Add an appropriate license before allowing reuse or distribution.
