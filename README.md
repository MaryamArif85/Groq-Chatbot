# Groq AI Assistant (Flask)

A lightweight, responsive web-based AI chat assistant powered by **Flask** and the **Groq API**. Includes conversation history management, Markdown rendering, input validation, and an automated `pytest` test suite.

## 🚀 Live App

👉 **[Click here to open the Live App](https://groq-chatbot-tau-one.vercel.app/)**

![Chatbot UI](image/chatbot-ui.png)

## Features

- **Fast Inference:** Uses the Groq Python SDK to interact with high-speed LLMs (e.g., Llama 3.3).
- **Conversation Context:** Tracks up to the last 20 messages in the browser session for multi-turn conversations.
- **Clean UI:** Responsive dark-mode interface with real-time Markdown and code-block formatting via `marked.js`.
- **Input Validation & Error Handling:** Server-side checks for message format, roles, and length limits.
- **Automated Testing:** Includes unit and integration tests using `pytest`.

## Project Structure

```text
ci-cd/
├── templates/
│   └── index.html        # Frontend chat interface
├── venv/                 # Python virtual environment
├── .env                  # Local environment variables (ignored by Git)
├── .env.example          # Example environment configuration
├── .gitignore            # Git ignore rules
├── app.py                # Main Flask application and API routes
├── requirements.txt      # Project dependencies
├── test_app.py           # Pytest test suite
└── README.md             # Project documentation
```

## Prerequisites

- Python 3.9+
- A valid [Groq API Key](https://console.groq.com/)

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MaryamArif85/Groq-Chatbot
   cd ci-cd
   ```

2. **Create and activate a virtual environment:**
   - **Windows (Git Bash):**
     ```bash
     python -m venv venv
     source venv/Scripts/activate
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your credentials:
   ```bash
   cp .env.example .env
   ```
   Update `.env`:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   GROQ_MODEL=llama-3.3-70b-versatile
   ```

## Running the Application

Start the Flask development server:

```bash
python app.py
```

Open your browser and navigate to `http://127.0.0.1:5000`.

## Running Tests

The project includes a test suite in `test_app.py` covering the home route, valid chat requests, and invalid payload handling. Run tests using:

```bash
pytest -v
```

## API Reference

### `GET /`
Renders the main chat UI (`templates/index.html`).

### `POST /chat`
Sends conversation history to the Groq model and returns the assistant's reply.

- **Request Body (`application/json`):**
  ```json
  {
    "messages": [
      { "role": "user", "content": "Hello, who are you?" }
    ]
  }
  ```
  *Constraints:* `messages` must be a non-empty list of up to 20 objects, each containing a valid `role` (`"user"` or `"assistant"`) and non-empty `content` string.

- **Success Response (`200 OK`):**
  ```json
  {
    "response": "Hello! I am a helpful AI assistant. How can I help you today?"
  }
  ```

- **Error Responses:**
  - `400 Bad Request`: Missing, empty, oversized (`> 20`), or malformed messages.
  - `502 Bad Gateway`: Upstream error communicating with the Groq API.
