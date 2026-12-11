# FinEdge – Personal Finance & Expense Tracker API

A RESTful API built with **Node.js and Express.js** to manage personal finances, track income and expenses, and generate financial summaries.

## Tech Stack

- Node.js
- Express.js
- JavaScript
- bcrypt
- dotenv
- fs/promises
- JSON File Storage

## Features

- User registration with password hashing.
- Create, read, update, and delete transactions.
- Income and expense tracking.
- Transaction validation and error handling.
- Financial summary with income, expenses, balance, and savings rate.
- Asynchronous JSON file persistence.
- Modular MVC architecture with Service Layer.

## Project Structure

```text
src/
├── routes/
├── controllers/
├── services/
├── models/
├── middleware/
├── utils/
├── data/
└── app.js
```

## Installation

```bash
git clone YOUR_REPOSITORY_URL
cd FinEdge
npm install
```

Create a `.env` file:

```env
PORT=3000
```

Start the server:

```bash
npm run dev
```

API runs at `http://localhost:3000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/users` | Register user |
| POST | `/transactions` | Create transaction |
| GET | `/transactions?userId=ID` | Get all transactions |
| GET | `/transactions/:id?userId=ID` | Get transaction |
| PATCH | `/transactions/:id?userId=ID` | Update transaction |
| DELETE | `/transactions/:id?userId=ID` | Delete transaction |
| GET | `/summary?userId=ID` | Financial summary |

## Architecture

**Modular Monolith – MVC + Service Layer**

- Routes – API endpoints
- Controllers – Request and response handling
- Services – Business logic
- Models – Data persistence
- Middleware – Validation and error handling
- Utils – Reusable helper functions

## Future Enhancements

- JWT authentication.
- Budget management.
- Category and date-based filtering.
- Monthly financial reports.
- Request logging and rate limiting.
- Automated API tests.
- In-memory caching with TTL.

## Project Goal

To demonstrate practical knowledge of Node.js, Express.js, REST API development, MVC architecture, asynchronous programming, middleware, and file-based data persistence.