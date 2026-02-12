# Passport Login System

A secure user authentication system built with Node.js, Express, and Passport.js using local strategy authentication.

## Project Structure

```
passport login system/
├── server.js              # Main Express server file
├── passport-config.js     # Passport authentication configuration
├── package.json           # Node.js dependencies
└── views/
    ├── index.ejs          # Dashboard page (authenticated users only)
    ├── login.ejs          # Login page
    └── register.ejs       # User registration page
```

## File Descriptions

### `server.js`

The main Express application file that:

- Initializes the Express server on port 3000
- Configures middleware (sessions, passport, flash messages)
- Defines routes for authentication (login, register, logout)
- Implements route protection with `checkAuthenticated` and `checkNotAuthenticated` middleware
- Manages user registration with password hashing using bcrypt

### `passport-config.js`

Passport authentication configuration that:

- Sets up the LocalStrategy for email/password authentication
- Implements `authenticateUser` function to verify credentials against stored users
- Hashes password comparisons using bcrypt
- Handles user serialization (storing user in session)
- Handles user deserialization (retrieving user from session)

### `views/index.ejs`

Dashboard page that:

- Displays a welcome message with the user's name
- Provides a logout button that sends a DELETE request
- Only accessible to authenticated users

### `views/login.ejs`

Login page with a form for:

- Email input
- Password input
- Submit button to authenticate

### `views/register.ejs`

Registration page with a form for:

- Name input
- Email input
- Password input
- Submit button to create a new account

### `package.json`

Contains project metadata and dependencies:

- express
- passport, passport-local
- bcrypt (for password hashing)
- express-session (for session management)
- express-flash (for flash messages)
- method-override (for HTTP method override)
- dotenv (for environment variables)
- ejs (templating engine)

## Setup Instructions

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Create a `.env` file** with:

   ```
   SESSION_SECRET=your_secret_key_here
   NODE_ENV=development
   ```

3. **Run the server:**

   ```bash
   node server.js
   ```

4. **Access the application:**
   - Open `http://localhost:3000` in your browser
   - Register a new account at `/register`
   - Login at `/login`
   - Access the dashboard at `/` (requires authentication)

## Authentication Flow

1. User registers → Password is hashed and stored
2. User logs in → Email and password are verified
3. Session is created → User is serialized into the session
4. User can access protected routes → Verified by `checkAuthenticated` middleware
5. User logs out → Session is destroyed, redirected to login page

## Middleware

- `checkAuthenticated`: Protects routes that require authentication
- `checkNotAuthenticated`: Protects routes that should only be accessible to non-authenticated users (login, register)

## Security Features

- Passwords are hashed using bcrypt with 10 salt rounds
- Sessions are managed securely with express-session
- User authentication is handled through Passport.js LocalStrategy
- Environment variables protect sensitive data like session secrets
