# URL Shortener Project

A URL shortener built with Node.js, Express, and MongoDB. Submit a long URL to generate a short code, then visiting that short link redirects to the original address.

## Features

- Create a shortened URL from a long URL
- Redirect short codes to their original URLs
- Store URL mappings in MongoDB with Mongoose
- Server-rendered pages with EJS

## Tech Stack

- Node.js and Express
- MongoDB with Mongoose
- EJS templates
- dotenv for configuration

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and fill in `MONGO_URI` with your own MongoDB connection string. Never commit real credential values.

3. Start the server:

   ```bash
   npm start
   ```

   The app runs on `http://localhost:3000` by default.

## Author

**Hussain Dar** — [LinkedIn](https://www.linkedin.com/in/hussain-dar/)
