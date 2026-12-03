# The Contrarian – AI-Powered Debate Assistant

An AI-powered debate assistant that challenges your arguments with relevant evidence, logical reasoning, and structured counterarguments.

**Live Demo:** https://the-contrarian.vercel.app/

## Overview

The Contrarian is a full-stack AI application designed to encourage critical thinking by respectfully challenging user opinions and arguments.

Instead of relying solely on an LLM's generated response, the application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from a curated knowledge base before generating counterarguments.

It combines MongoDB Atlas Vector Search with Google Gemini to deliver context-aware and evidence-supported responses.

## Key Features

- **AI-Powered Counterarguments:** Generates structured and respectful responses to user arguments.
- **Semantic Search:** Retrieves relevant knowledge using MongoDB Atlas Vector Search.
- **RAG Architecture:** Combines retrieved information with an LLM for context-aware generation.
- **Curated Knowledge Base:** Uses concepts related to critical thinking, logical fallacies, cognitive biases, psychology, history, and decision-making.
- **Similarity Scores:** Displays retrieval relevance scores for retrieved knowledge.
- **Conversation Context:** Supports conversation history for more contextual responses.
- **Additional Reasoning:** Distinguishes retrieved evidence from additional AI-generated reasoning.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Tailwind CSS, Vite |
| Backend | Python, FastAPI |
| AI Model | Google Gemini 3.5 Flash |
| Embeddings | Gemini Embedding 001 |
| Database | MongoDB Atlas |
| Vector Search | MongoDB Atlas Vector Search |
| Deployment | Vercel, Render |

## System Architecture

```text
             User Argument
                   |
                   v
          React Frontend
                   |
                   v
          FastAPI Backend
                   |
                   v
          Embedding Generation
                   |
                   v
        MongoDB Atlas Vector Search
                   |
                   v
          Relevant Knowledge
                   |
                   v
       Google Gemini (LLM)
                   |
                   v
       Structured Counterargument
                   |
                   v
             User Interface
```

## How It Works

1. **User Input:** The user submits an argument through the React frontend.
2. **Backend Processing:** FastAPI receives the argument and conversation history.
3. **Embedding Generation:** Gemini Embedding 001 converts the argument into a vector representation.
4. **Semantic Retrieval:** MongoDB Atlas Vector Search retrieves relevant knowledge from the curated knowledge base.
5. **Context Construction:** Retrieved information and conversation history are incorporated into the prompt.
6. **AI Generation:** Google Gemini generates a structured counterargument using the retrieved context and additional reasoning.
7. **Response Display:** The frontend displays the generated response along with retrieval information and sources.

## Project Structure

```text
The_contrarian/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── main.py
│   ├── agent.py
│   ├── debate.py
│   ├── vector_search.py
│   ├── embedding_service.py
│   └── requirements.txt
│
├── .gitignore
├── .env.example
└── README.md
```

*Note: The structure above illustrates the main components. Refer to the actual repository for the complete file structure.*

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- MongoDB Atlas account
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Yashasgatty9/The_contrarian.git
cd The_contrarian
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

** macOS / Linux:**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the backend directory and configure:

```env
GEMINI_API_KEY=your_gemini_api_key
MONGODB_URI=your_mongodb_connection_string
```

Start the backend:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at the local Vite development URL displayed in your terminal.

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |
| `MONGODB_URI` | MongoDB Atlas connection string |

Never commit your actual `.env` file or expose API keys publicly.

## Future Improvements

- Expand the curated knowledge base.
- Improve retrieval relevance and ranking.
- Add more advanced argument analysis.
- Introduce additional evaluation metrics.
- Improve response consistency and reliability.

## Learning Outcomes

Through this project, I explored and implemented:

- Full-stack application development.
- REST API development using FastAPI.
- Semantic embeddings and vector search.
- Retrieval-Augmented Generation (RAG).
- MongoDB Atlas Vector Search.
- Integration of Google Gemini models.
- Frontend and backend deployment.

## Author

**Yashas**

- GitHub: https://github.com/Yashasgatty9

---

If you find this project interesting, feel free to explore the repository and share your feedback.
