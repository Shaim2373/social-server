# Social Server

A Node.js/Express backend for a social media application, following an MVC architecture with JWT-based authentication and file upload support via MongoDB GridFS.

## Project Structure

```
social-server/
├── controllers/       # Request handlers and business logic
├── data/              # Data-related utilities
├── middleware/        # Express middleware (auth, validation, etc.)
├── models/            # Mongoose database models
├── public/
│   └── assets/        # Static assets
├── routes/            # Express route definitions
├── .gitignore
├── index.js           # Application entry point
├── package.json
├── package-lock.json
└── vercel.json        # Vercel deployment configuration
```

## Tech Stack

- **Runtime:** Node.js (ES modules)
- **Framework:** Express.js
- **Database:** MongoDB (via Mongoose)
- **File Storage:** GridFS (via multer-gridfs-storage)
- **Authentication:** JWT (jsonwebtoken), bcrypt
- **Security:** Helmet, CORS
- **Deployment:** Vercel

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Shaim2373/social-server.git
   cd social-server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file with required environment variables (TODO: inspect `index.js` and `middleware/` for exact variable names — do not commit secrets).

4. Start the development server:
   ```bash
   npm start
   ```

## Configuration Notes

- Database connection string and JWT secret should be configured via environment variables (`.env`).
- Inspect `index.js` and the `middleware/` directory for required configuration values.
- The `vercel.json` file contains Vercel-specific deployment settings.

## Limitations / Next Steps

- No test suite is currently configured (`npm test` is a placeholder).
- No API documentation (e.g., Swagger/OpenAPI) is present.
- Inspect `controllers/` and `routes/` for available endpoints and their expected request/response formats.
- Environment variable setup is not documented in-repo — inspect source code or mark as TODO.
