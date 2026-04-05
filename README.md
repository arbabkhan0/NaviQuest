# NaviQuest

This repository contains the full-stack NaviQuest project.

## Project Structure

- `client/` — React frontend built with Vite and Tailwind CSS
- `server/` — Express backend with MongoDB, Passport authentication, and Azure OpenAI integration hooks

## Running Locally

### Backend

1. Navigate to `server/`
2. Copy `.env.example` to `.env`
3. Set your environment values (MongoDB URI, JWT secrets, session secret, etc.)
4. Install dependencies:
   ```bash
   npm install
   ```
5. Start the server:
   ```bash
   npm run dev
   ```

The backend runs on `http://localhost:8000` by default.

### Frontend

1. Navigate to `client/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the app:
   ```bash
   npm run dev
   ```

The frontend runs on `http://localhost:5173` (or next available port).

## Notes

- Do not commit `.env` files to GitHub.
- Google OAuth, Cloudinary, and Azure OpenAI configuration are optional and require valid keys.
- Make sure MongoDB is available locally or provide a remote connection string.
