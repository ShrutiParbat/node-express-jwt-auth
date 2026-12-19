# Node Express JWT Authentication

A backend authentication API built with Node.js, Express.js, MongoDB, JWT, and bcrypt.

## Features
- User registration
- Password hashing with bcrypt
- User login
- JWT token generation (1-hour expiry)
- MongoDB integration
- Duplicate email handling and basic request validation

## Requirements
- Node.js and npm
- A MongoDB database

## Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a local `.env` file using `.env.example` as a template.
3. Set `MONGODB_URI` to your MongoDB connection string.
4. Set `JWT_SECRET` to a long, random secret. Never commit `.env`.
5. Start in development:
   ```bash
   npm run dev
   ```

The API listens on `http://localhost:5000` by default.

## Endpoints

### Register
`POST /api/auth/register`

JSON body:
```json
{
  "email": "user@example.com",
  "password": "a-strong-test-password"
}
```

### Login
`POST /api/auth/login`

JSON body:
```json
{
  "email": "user@example.com",
  "password": "a-strong-test-password"
}
```

Successful login returns a JWT token. Keep it private.

## Security notes
- Passwords are hashed before storage.
- Password fields are excluded from normal user queries by default.
- Configure secrets via environment variables.
- This is a learning project. Before production use, add rate limiting, stricter email validation, HTTPS deployment, and additional operational protections.
