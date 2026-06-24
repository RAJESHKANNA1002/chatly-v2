# Chatly

An AI chatbot web app with streaming responses, conversation history, and automatic task extraction.

- **Frontend**: React, deployed on Vercel
- **Backend**: Express + MongoDB (Atlas), deployed on Render
- **AI providers**: Groq (Llama 3.3) and OpenAI (GPT-3.5)

## Live deployment

- Server: https://chatly-server-744z.onrender.com

## Local setup

### 1. Server

```bash
cd server
npm install
```

Create a `server/.env` file (see `server/.env.example` for the required keys) and fill in your own values:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_own_random_secret
GROQ_API_KEY=your_groq_key
OPENAI_API_KEY=your_openai_key
```

Then:

```bash
npm start
```

### 2. Client

```bash
cd client
npm install
npm start
```

The client defaults to `http://localhost:5000` for the API URL. To point it elsewhere, set `REACT_APP_API_URL` in `client/.env`.

## Notes

- Never commit real values for `MONGO_URI`, `JWT_SECRET`, `GROQ_API_KEY`, or `OPENAI_API_KEY`. These belong only in your local `.env` files and in your deployment platform's environment variable settings (Render/Vercel dashboards).
- `.env` files are gitignored by default in this repo.