# Quickstart for AI Chatbot Feature

This guide provides the essential steps to set up and run the AI Chatbot feature locally.

## Prerequisites

1.  All Phase II prerequisites are met (Python 3.11+, PostgreSQL, Poetry/pip).
2.  You have a valid **OpenAI API Key**.
3.  The Phase II backend is running and the database is accessible.

## Backend Setup

1.  **Environment Variables**: Add your OpenAI API key to the `.env` file in the `backend` directory:

    ```bash
    # .env
    DATABASE_URL="postgresql://user:password@localhost:5432/todoapp"
    SECRET_KEY="YOUR_SECRET_KEY"
    ALGORITHM="HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES=30
    
    # New for Phase III
    OPENAI_API_KEY="sk-..." 
    ```

2.  **Install Dependencies**: New dependencies for the AI agent will be added to `requirements.txt`. Install them:
    ```bash
    cd backend
    pip install -r requirements.txt
    ```

3.  **Run Migrations (if any)**: The new `ConversationMessage` table will be created automatically by SQLModel on startup if it doesn't exist, as per the existing setup.

4.  **Start the MCP Server**: The Model Context Protocol server must be running for the agent to use its tools.
    ```bash
    # (Command to start MCP server - TBD during implementation)
    # Example:
    python mcp_server/main.py &
    ```

5.  **Start the FastAPI Backend**:
    ```bash
    uvicorn app:app --reload --port 8000
    ```

## Frontend Setup

1.  **Environment Variables**: The frontend may need to know the backend URL. Ensure your `frontend/.env.local` is configured.

    ```bash
    # frontend/.env.local
    NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
    ```

2.  **Install Dependencies**:
    ```bash
    cd frontend
    npm install
    ```

3.  **Run the Frontend**:
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:3000`. Navigate to the page containing the new chat interface. You should be able to log in and start a conversation with the Todo AI Chatbot.
