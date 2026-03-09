# Backend README

This repository contains the Express.js backend for the Stock Trading App. It exposes a RESTful API for managing users, stocks, orders, and transactions.

## Prerequisites

- Node.js (v14 or later)
- npm (v6 or later)
- MongoDB (local or cloud instance)

## Setup

> **Important:** install all Node modules before attempting to run the server.

1. **Install dependencies**
   ```bash
   cd backend
   npm install
   ```

2. **Environment variables**
   Create a `.env` file in `backend/` with the following entries:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/stockapp
   JWT_SECRET=your_jwt_secret
   ```
   Adjust values as needed for your environment.

3. **Run the server**
   ```bash
   npm run dev
   ```
   The server will start on the port specified in `.env` (default 5000).

## Available Scripts

- `npm run dev` – start the backend in development mode using nodemon.


## Directory Structure

```
backend/
├─ config/             # configuration and database connection
├─ controllers/        # request handlers
├─ middlewares/        # custom middleware (auth, error handling)
├─ models/             # Mongoose schemas
├─ routes/             # Express route definitions
└─ index.js            # application entry point
```

## API Endpoints

The API has routes for users, stocks, orders, and transactions. Example:

- `POST /api/users/register` – register a new user
- `POST /api/users/login` – authenticate and receive a JWT
- `GET /api/stocks` – list available stocks
- `POST /api/orders` – place a new order (auth required)

For a full list, refer to the source files under `routes/`.

## Contributing

Feel free to open issues or submit pull requests. Ensure code is linted and tested before submitting.

## License

Specify license here if applicable (e.g., MIT).