# 🎮 Sentimora

<p align="center">
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="status" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="license" />
  <img src="https://img.shields.io/badge/node-%3E%3D18.0.0-339933?logo=node.js&logoColor=white" alt="node" />
  <img src="https://img.shields.io/badge/powered%20by-Groq-orange" alt="groq" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="prs" />
</p>

<p align="center">
  <b>An Intelligent AI Sentiment Customer Support Co-pilot</b><br/>
  Real-time emotional intelligence meets blazing-fast LLM inference.
</p>

---

## 🌟 Overview

**Sentimora** is an intelligent customer support chatbot that blends real-time sentiment analysis with adaptive, emotionally-aware conversation. It detects the tone of every user message, adjusts its responses in real time, and delivers a genuinely helpful, human-feeling support experience — powered by Groq AI.

Instead of treating every support ticket the same way, Sentimora reads the emotional undertone of a message — frustration, confusion, satisfaction, urgency — and shapes its reply accordingly. A frustrated customer gets a calmer, more empathetic tone and faster escalation paths. A neutral, informational question gets a concise, efficient answer. The goal is support that feels like it's actually paying attention.

---

## 💡 Why Sentimora

Traditional support bots are tone-deaf — literally. They apply the same canned response regardless of whether the customer is mildly curious or furious about a billing error. Sentimora was built to close that gap by:

- Scoring the emotional tone of incoming messages before generating a reply
- Feeding that score into the prompt sent to the LLM, so the model's response style adapts automatically
- Logging sentiment trends over time so support teams can spot recurring pain points
- Keeping the whole pipeline fast enough for real-time chat by using Groq's low-latency inference

---

## ✨ Features

| | |
|---|---|
| 🤖 **AI-Powered Responses** | Uses the Groq SDK (LLM) to generate context-aware, helpful replies |
| 💬 **Sentiment Analysis** | Analyses user message tone (positive, negative, neutral) using the `sentiment` and `natural` NLP libraries |
| 🧠 **Transformer-Backed Understanding** | Optional `@xenova/transformers` models for deeper semantic scoring beyond lexicon-based sentiment |
| 🎨 **Adaptive, Themed UI** | Clean, expressive frontend that mirrors the emotional tone of the conversation |
| 🔒 **Rate Limiting & Security** | Built-in protection via `express-rate-limit` and `helmet` |
| 📊 **CSV Data Support** | Loads and parses structured support data from CSV files |
| 🧱 **Full-Stack** | Express.js backend with an HTML/CSS/JS frontend |
| 📈 **Sentiment Trend Logging** | Tracks tone over the lifetime of a conversation, not just per-message |
| 🧩 **Modular Pipeline** | Sentiment scoring, prompt construction, and LLM calls are decoupled for easy customization |
| 🌐 **Environment-Based Config** | Behavior tunable entirely through `.env`, no code changes required |

---


## 🏗 Architecture

At a high level, a message flows through Sentimora like this:

```
┌─────────────┐      ┌──────────────────┐      ┌────────────────────┐      ┌─────────────┐
│   Frontend   │ ───▶ │  Express Router   │ ───▶ │  Sentiment Engine   │ ───▶ │  Prompt      │
│ (chat widget)│      │  /api/chat        │      │ (sentiment+natural) │      │  Builder     │
└─────────────┘      └──────────────────┘      └────────────────────┘      └─────┬───────┘
                                                                                    │
                                                                                    ▼
┌─────────────┐      ┌──────────────────┐      ┌────────────────────┐      ┌─────────────┐
│   Frontend   │ ◀─── │  Response Format  │ ◀─── │   Groq LLM Call     │ ◀─── │  Context     │
│ (renders msg)│      │  & Logging        │      │   (chat completion) │      │  Assembly    │
└─────────────┘      └──────────────────┘      └────────────────────┘      └─────────────┘
```

1. **Frontend** captures the user's message and sends it to the backend.
2. **Express Router** validates the request and applies rate limiting / security middleware.
3. **Sentiment Engine** scores the message tone using lexicon-based and (optionally) transformer-based analysis.
4. **Prompt Builder** constructs a system + user prompt that includes the sentiment context, relevant CSV support data, and conversation history.
5. **Groq LLM Call** sends the assembled prompt to Groq's chat completion endpoint.
6. **Response Formatting & Logging** cleans up the model's reply, logs the interaction (including sentiment metadata) and returns it to the frontend.

---

## 🗂️ Project Structure

```
Sentimora/
├── backend/
│   ├── server.js            # Express app entry point
│   ├── routes/
│   │   ├── chat.js          # /api/chat route handler
│   │   ├── health.js        # /api/health route handler
│   │   └── feedback.js      # /api/feedback route handler
│   ├── services/
│   │   ├── sentiment.js     # Sentiment scoring logic
│   │   ├── groqClient.js    # Groq SDK wrapper
│   │   └── promptBuilder.js # Prompt construction logic
│   ├── middleware/
│   │   ├── rateLimiter.js
│   │   └── security.js
│   └── utils/
│       └── csvLoader.js     # CSV parsing helpers
├── frontend/
│   ├── index.html
│   ├── styles/
│   │   └── main.css
│   └── scripts/
│       └── chat.js
├── data/
│   ├── faq.csv
│   └── support-responses.csv
├── .env.example
├── package.json
└── training.log
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm v9+ (bundled with Node.js)
- A [Groq API key](https://console.groq.com)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/chs018/Sentimora.git
   cd Sentimora
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Then open `.env` and fill in your values:
   ```env
   PORT=3000
   NODE_ENV=development
   GROQ_API_KEY=your-groq-api-key-here
   ```

4. **Verify your setup**
   ```bash
   node -v
   npm -v
   ```

### Running the App

```bash
# Production
npm start

# Development (with hot reload via nodemon)
npm run dev
```

Then open your browser at **http://localhost:3000** 🎉

---

## ⚙️ Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `PORT` | No | `3000` | Port the server runs on |
| `NODE_ENV` | No | `development` | Environment mode (`development` / `production`) |
| `GROQ_API_KEY` | **Yes** | — | Your API key from [console.groq.com](https://console.groq.com) |
| `RATE_LIMIT_WINDOW_MS` | No | `60000` | Time window for rate limiting, in milliseconds |
| `RATE_LIMIT_MAX_REQUESTS` | No | `30` | Max requests allowed per window per IP |
| `LOG_LEVEL` | No | `info` | Logging verbosity (`error`, `warn`, `info`, `debug`) |

---

## 🔧 Configuration

Sentimora is designed to be tunable without touching core logic:

- **Sentiment thresholds** — adjust the positive/negative/neutral cutoffs in `backend/services/sentiment.js`
- **Prompt tone templates** — customize how the LLM is instructed to respond to each sentiment bucket in `backend/services/promptBuilder.js`
- **Support data** — drop new CSV files into `data/` and reference them from `backend/utils/csvLoader.js`
- **Rate limits** — controlled entirely via environment variables, no code changes needed

---

## 🧠 Sentiment Analysis Engine

Sentimora scores incoming messages using a layered approach:

1. **Lexicon-based scoring** via the `sentiment` npm package — fast, deterministic, good for short messages.
2. **Tokenization & linguistic features** via `natural` — used to detect negation, intensifiers, and message structure.
3. **Optional transformer-based scoring** via `@xenova/transformers` — a heavier but more context-aware model that can catch sarcasm and nuanced phrasing that lexicon scoring misses.

Each message is assigned:

- A **polarity score** (roughly -1 to 1)
- A **category label** (`positive`, `negative`, `neutral`)
- A **confidence value** used to decide whether to trust the transformer model's override

---

## 🤖 AI Response Pipeline

Once sentiment is scored, the **Prompt Builder** assembles a system prompt that includes:

- The detected sentiment category and score
- Relevant snippets pulled from the CSV support data (if the message matches known topics)
- Recent conversation history (for context continuity)
- Tone guidance appropriate to the sentiment (e.g., "respond with empathy and urgency" for negative sentiment)

This assembled prompt is sent to Groq's chat completion endpoint, and the returned text is cleaned up (removing any stray formatting artifacts) before being sent back to the frontend.

---

## 📡 API Reference

### `POST /api/chat`

Send a user message and receive an AI-generated, sentiment-aware reply.

**Request body:**
```json
{
  "message": "My order hasn't arrived and it's been two weeks!",
  "sessionId": "abc123"
}
```

**Response:**
```json
{
  "reply": "I'm really sorry about the delay — two weeks is way too long...",
  "sentiment": {
    "label": "negative",
    "score": -0.68
  },
  "sessionId": "abc123"
}
```

### `GET /api/health`

Simple health check endpoint for uptime monitoring.

**Response:**
```json
{ "status": "ok", "uptime": 123.45 }
```

### `GET /api/sentiment`

Returns sentiment scoring for an arbitrary piece of text without generating a chat reply — useful for testing the sentiment engine in isolation.

**Query params:** `?text=your+message+here`

**Response:**
```json
{ "label": "positive", "score": 0.42 }
```

### `POST /api/feedback`

Allows users to flag whether a response was helpful, for future tuning.

**Request body:**
```json
{ "sessionId": "abc123", "messageId": "msg-42", "helpful": true }
```

**Response:**
```json
{ "received": true }
```

### Error Responses

All endpoints return errors in a consistent shape:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests, please try again shortly."
  }
}
```

Common error codes: `MISSING_MESSAGE`, `RATE_LIMITED`, `GROQ_UNAVAILABLE`, `INTERNAL_ERROR`.

---

## 📊 Data & CSV Support

The `data/` directory holds structured support content that the prompt builder can reference:

- `faq.csv` — common questions and canned answers, used to ground LLM responses in accurate, company-specific information
- `support-responses.csv` — example tone-appropriate responses used as few-shot guidance

CSV files are parsed using `csv-parse` at server startup and cached in memory for fast lookup during chat requests.

---

## 🖥 Frontend

The frontend is a lightweight HTML/CSS/JS chat widget:

- No build step required — just static files served by Express
- `frontend/scripts/chat.js` handles sending messages to `/api/chat` and rendering replies
- `frontend/styles/main.css` controls the visual theme, including subtle tone-based accent colors (e.g., a warmer accent when sentiment is negative, to visually acknowledge the user's frustration)

---

## 🔒 Security

- **`helmet`** sets sane HTTP security headers by default
- Input is validated and sanitized before being passed to the sentiment engine or the LLM
- The Groq API key is never exposed to the frontend — all LLM calls happen server-side
- CORS is configured to only allow expected origins in production

---

## 🚦 Rate Limiting

`express-rate-limit` is applied to all `/api/*` routes to prevent abuse:

- Default: 30 requests per 60-second window per IP
- Configurable via `RATE_LIMIT_WINDOW_MS` and `RATE_LIMIT_MAX_REQUESTS`
- Exceeding the limit returns a `429` with a `RATE_LIMITED` error code

---

## 📝 Logging

- **`morgan`** logs all incoming HTTP requests in development mode
- `training.log` captures sentiment-scoring diagnostics and model behavior for later review
- Log verbosity is controlled via the `LOG_LEVEL` environment variable

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| AI / LLM | Groq SDK |
| NLP | `sentiment`, `natural` |
| Transformer Models | `@xenova/transformers` |
| Data Parsing | `csv-parse` |
| Security | `helmet`, `express-rate-limit` |
| Logging | `morgan` |
| Dev Tool | `nodemon` |
| Frontend | HTML, CSS, JavaScript |

---

## 📜 Scripts

| Command | Description |
|---|---|
| `npm start` | Start the server in production mode |
| `npm run dev` | Start the server with hot reload via `nodemon` |
| `npm test` | Run the test suite |
| `npm run lint` | Run linting checks |

---

## 🧪 Testing

```bash
npm test
```

Tests cover:

- Sentiment scoring accuracy against a labeled sample set
- API route behavior (valid requests, missing fields, rate limiting)
- CSV loading and lookup correctness

Contributions of additional test coverage are very welcome.

---

## ⚡ Performance

- Groq's inference speed keeps end-to-end response times low even with a full sentiment-analysis + prompt-assembly pipeline in front of the LLM call
- Lexicon-based sentiment scoring adds negligible latency; the optional transformer model adds more but can be toggled off for high-throughput scenarios
- CSV support data is cached in memory at startup to avoid repeated disk reads

---

## 🚢 Deployment

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

```bash
docker build -t sentimora .
docker run -p 3000:3000 --env-file .env sentimora
```

### Render / Railway

1. Push the repository to GitHub
2. Create a new web service pointing at the repo
3. Set the build command to `npm install` and the start command to `npm start`
4. Add `GROQ_API_KEY` and any other environment variables in the platform's dashboard

### Vercel (Frontend Only)

If you split the frontend from the backend, the static `frontend/` directory can be deployed independently to Vercel, with the API base URL pointed at your deployed backend.

---

## 🩺 Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| Server won't start | Missing `.env` file | Run `cp .env.example .env` and fill in values |
| `401` from Groq | Invalid or missing API key | Double-check `GROQ_API_KEY` in `.env` |
| `429` errors during normal use | Rate limit too strict | Increase `RATE_LIMIT_MAX_REQUESTS` |
| Sentiment always returns neutral | Message too short for lexicon scoring | Enable transformer-based scoring for short messages |
| CSV data not loading | File path or formatting issue | Check `data/` file paths and CSV headers |

---

## ❓ FAQ

**Does Sentimora store conversation history?**
Session-based history is kept in memory during a session for context continuity; persistence to a database is not enabled by default.

**Can I swap Groq for another LLM provider?**
Yes — the LLM call is isolated in `backend/services/groqClient.js`, making it straightforward to swap in another provider's SDK.

**Is the transformer model required?**
No, it's optional. Lexicon-based sentiment scoring works standalone if you want a lighter footprint.

**Can I use my own support data?**
Yes — add your CSV files to `data/` and update `backend/utils/csvLoader.js` to reference them.

---

## 🗺️ Roadmap

- [ ] Persistent conversation history (database-backed)
- [ ] Multi-language sentiment support
- [ ] Admin dashboard for sentiment trend visualization
- [ ] Configurable escalation rules (e.g., auto-flag highly negative conversations for human review)
- [ ] WebSocket support for real-time streaming responses

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m "Add my feature"`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

Please keep PRs focused and include tests where applicable.

---

## 📋 Code of Conduct

Be respectful, constructive, and welcoming. Harassment or discrimination of any kind will not be tolerated. Full details will be added in a `CODE_OF_CONDUCT.md`.

---

## 📜 License

This project is licensed under the **MIT License** — © 2026 Mathan Kumar.

---

## 🙏 Acknowledgements

- [Groq](https://groq.com) for fast LLM inference
- [Xenova/transformers](https://github.com/xenova/transformers.js) for browser/Node transformer models

---

## 💬 Support

If you run into issues or have questions, please open an issue on GitHub.

<p align="center"><i>Sentimora — support that actually understands how you feel.</i></p>
