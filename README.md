# AI Bridge API

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-CA4245?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white)
![REST API](https://img.shields.io/badge/REST-API-success?style=flat-square)
![License](https://img.shields.io/badge/License-Pet%20Project-lightgrey?style=flat-square)


A FastAPI-based backend service that provides a bridge to Google's Gemini AI model with request history tracking and PostgreSQL storage.

## Overview

AI Bridge is a RESTful API that allows users to interact with Google's Gemini 2.5 Flash Lite model while automatically storing conversation history in a PostgreSQL database. Each request is tracked by IP address, enabling users to retrieve their past interactions.

## Features

- **AI Integration**: Seamless integration with Google Gemini 2.5 Flash Lite
- **Request History**: Automatic storage of all prompts and responses
- **IP-based Tracking**: Request history organized by user IP address
- **CORS Support**: Pre-configured for local development
- **Docker Ready**: Containerized deployment with Docker
- **Database Management**: SQLAlchemy ORM with PostgreSQL backend

## Tech Stack

- **Framework**: FastAPI
- **Database**: PostgreSQL with SQLAlchemy ORM
- **AI Model**: Google Gemini 2.5 Flash Lite
- **Containerization**: Docker
- **Language**: Python 3.10

## Prerequisites

- Python 3.10+
- PostgreSQL database
- Google Gemini API key
- Docker (optional, for containerized deployment)

## Installation

### Local Setup

1. **Clone the repository**
```bash
git clone https://github.com/JGRex-Joy/ai_bridge.git
cd ai-bridge
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Set up environment variables**
```bash
export DATABASE_URL="postgresql://user:password@localhost:5432/dbname"
```

4. **Configure API key**
   
   Update the `gemini_api_key` in `config.py` with your Google Gemini API key.

5. **Run the application**
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Docker Setup

1. **Build the image**
```
docker build -t ai-bridge .
```

2. **Run the container**
```
docker run -d -p 8000:8000 \
  -e DATABASE_URL="postgresql://user:password@host:5432/dbname" \
  ai-bridge
```

## API Endpoints

### `GET /requests`

Retrieve all previous requests made by your IP address.

**Response**
```json
[
  {
    "id": 1,
    "ip_address": "192.168.1.1",
    "prompt": "What is AI?",
    "response": "AI stands for Artificial Intelligence..."
  }
]
```

### `POST /requests`

Send a prompt to the AI model and receive a response.

**Request Body**
```json
{
  "prompt": "Explain quantum computing"
}
```

**Response**
```json
{
  "answer": "Quantum computing is a type of computation..."
}
```

## Project Structure

```
.
├── config.py          # Configuration and API keys
├── db.py             # Database models and operations
├── llm_client.py     # Gemini AI client wrapper
├── main.py           # FastAPI application and routes
├── Dockerfile        # Docker configuration
└── requirements.txt  # Python dependencies
```

## Database Schema

### `chat_requests` Table

| Column      | Type    | Description                    |
|-------------|---------|--------------------------------|
| id          | Integer | Primary key                    |
| ip_address  | String  | User's IP address (indexed)    |
| prompt      | String  | User's input prompt            |
| response    | String  | AI-generated response          |

## Configuration

### CORS Settings

The API is configured to accept requests from:
- `http://localhost:5500`
- `http://127.0.0.1:5500`

To add more origins, modify the `allow_origins` list in `main.py`.

### Database URL

Set the `DATABASE_URL` environment variable in the format:
```
postgresql://username:password@host:port/database_name
```

## Security Notes

⚠️ **Important**: This code contains a hardcoded API key. For production use:
- Store API keys in environment variables
- Use secrets management services
- Never commit sensitive credentials to version control

## Development

The application automatically creates database tables on startup using SQLAlchemy's `create_all()` method.

## License

This is a pet project. Feel free to use and modify as needed.

## 👨‍💻 Author
JGRex-Joy - Junior AI Engineer

Built with ❤️ as a legal-tech & LLM/AI engineering project.

**Note**: This is a personal learning project and may not follow all production best practices.