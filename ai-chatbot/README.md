# AI Chatbot

## What I Built
A minimal AI chatbot with a Node.js Express backend and a vanilla JavaScript frontend. The frontend maintains the complete conversation history and sends it to the backend on every message. The backend securely calls OpenRouter and returns the assistant response.

## API and Model
**API:** OpenRouter API  
**Model:** `openai/gpt-4o-mini`

**Why backend only:** The OpenRouter API key must not be exposed in browser JavaScript because anyone can inspect frontend source code and DevTools, copy the key, and use it to make unauthorized API requests that consume the account's credits. The backend keeps the credential server-side and only exposes the chatbot endpoint to the browser.

**Fallback provider:** Google Gemini API. Switching providers requires changing the AI API base URL and changing the model name; the frontend contract and conversation-history logic remain the same.

## Conversation Context
The frontend stores messages as:

```js
{ role: "user", content: "..." }
{ role: "assistant", content: "..." }
```

The full `messages` array is sent to `/chat` on every request, allowing the model to use earlier messages as context.

## Architecture

```text
User
  ↓
Frontend (Vanilla JS)
  ↓ POST /chat
Node.js + Express Backend
  ↓ API key from process.env.OPENROUTER_API_KEY
OpenRouter API
  ↓
AI response
  ↓
Frontend
```

## Environment Variables

Create `backend/.env` locally:

```env
OPENROUTER_API_KEY=your-actual-key-here
```

Never commit `.env`. It is ignored by Git. Commit only `.env.example` with placeholder values.

## Running Locally

```bash
cd backend
npm install
npm start
```

Then open `frontend/index.html` with a browser or VS Code Live Server.

## Deployment

**Backend:** Render  
**Frontend:** Netlify or Vercel

Before deploying the frontend, update `API_URL` in `frontend/script.js` from the local backend URL to the deployed Render `/chat` URL.

## Live Deployment

**Frontend:** Add the deployed frontend URL here.  
**Backend:** Add the deployed backend URL here.

## Testing Conversation Context

1. Ask: `What is JavaScript?`
2. Ask: `Can you give me an example of that?`
3. The second answer should understand that "that" refers to JavaScript.

## What to Submit

1. GitHub Pull Request URL
2. Live frontend URL
3. Live backend URL
4. Google Drive video URL
