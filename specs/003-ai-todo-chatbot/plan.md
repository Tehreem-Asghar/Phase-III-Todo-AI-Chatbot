# Implementation Plan: AI-powered Natural Language Todo Chatbot

**Branch**: `3-ai-todo-chatbot` | **Date**: 2025-12-06 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `specs/003-ai-todo-chatbot/spec.md`

## Summary

This plan outlines the implementation of an AI-powered chatbot for todo management. The system will leverage the OpenAI Agents SDK to interpret natural language commands, which are then executed via a secure MCP (Model Context Protocol) server. The backend is a stateless FastAPI application, with all state persisted in a PostgreSQL database.

## Technical Context

**Language/Version**: Python 3.11+
**Primary Dependencies**: FastAPI, SQLModel, OpenAI Agents SDK, Official MCP SDK, Better Auth
**Storage**: Neon Serverless PostgreSQL
**Testing**: Pytest
**Target Platform**: Cloud-hosted web application (backend)
**Project Type**: Full-stack monorepo (FastAPI backend, Next.js/ChatKit frontend)
**Performance Goals**: P95 latency for chat responses < 3 seconds.
**Constraints**: The architecture MUST be stateless, and the AI agent MUST only interact with the system via MCP tools.
**Scale/Scope**: Single-user sessions; scale is primarily for concurrent users, not collaborative data.

## Constitution Check

*GATE: All principles MUST be met.*

- **Principle 1: Single Source of Truth**: ✅ **Pass**. The plan exclusively uses the PostgreSQL database via a SQLModel service layer.
- **Principle 2: Stateless Backend**: ✅ **Pass**. The core `POST /api/{user_id}/chat` endpoint is designed to be stateless, fetching context from the DB on every call.
- **Principle 3: Unidirectional Data Flow**: ✅ **Pass**. The architecture strictly follows the Client -> Backend -> Agent -> MCP -> DB flow.
- **Principle 4: Agent Isolation**: ✅ **Pass**. The agent is completely isolated and can only invoke MCP tools. Direct DB or service access is forbidden.
- **Principle 5: Immutable MCP Tooling**: ✅ **Pass**. The plan implements only the five specified MCP tools.
- **Principle 6: User-Scoped Authentication**: ✅ **Pass**. The API endpoint will leverage the existing Better Auth JWT mechanism to authorize and scope all operations.
- **Principle 7: API Consistency**: ✅ **Pass**. No existing APIs are modified. The new functionality is encapsulated in the new `/chat` endpoint.
- **Principle 8: Standardized Frontend Contracts**: ✅ **Pass**. A clear contract will be defined in `contracts/openapi.yaml`.

**Result**: The plan is in full compliance with the project constitution.

## Architecture Overview

The architecture is designed to be modular and secure, with clear separation of concerns.

```mermaid
graph TD
    A[Client - OpenAI ChatKit] -- HTTPS Request --> B(Backend: FastAPI);
    B -- 1. Authenticate (Better Auth) --> B;
    B -- 2. Retrieve History --> C(Database: PostgreSQL);
    B -- 3. Invoke Agent --> D(AI Agent: OpenAI SDK);
    D -- 4. Reason & Select Tool --> E(MCP Server);
    E -- 5. Execute Tool --> F(DB Service Layer);
    F -- 6. Perform CRUD --> C;
    C -- Response --> F;
    F -- Response --> E;
    E -- Response --> D;
    D -- Formulate NL Response --> B;
    B -- 7. Persist New History --> C;
    B -- HTTPS Response --> A;

    style B fill:#f9f,stroke:#333,stroke-width:2px;
    style D fill:#ccf,stroke:#333,stroke-width:2px;
    style E fill:#fca,stroke:#333,stroke-width:2px;
```

## Implementation Phases

### Phase 1: Foundation & MCP Tooling

This phase focuses on building the backend foundation, including the data models and the secure MCP toolset.

**Dependencies**: None.
**Deliverables**:
- `data-model.md` defining `Task` and `ConversationMessage` schemas.
- SQLModel implementations for both tables.
- A database service layer with CRUD functions for tasks.
- A functional MCP server with the 5 required tools implemented and unit tested.

### Phase 2: API & Agent Integration

This phase wires the AI agent into the backend and exposes the functionality through the main API endpoint.

**Dependencies**: Phase 1 must be complete.
**Deliverables**:
- A `POST /api/{user_id}/chat` endpoint in FastAPI.
- Logic to handle JWT authentication and user scoping.
- Logic to fetch conversation history and pass it to the agent.
- Integration of the OpenAI Agents SDK to process user input and call MCP tools.
- Integration tests to verify the API -> Agent -> MCP flow.

### Phase 3: Frontend Integration & Validation

This phase connects the user-facing chat interface and performs end-to-end validation against the specification's success criteria.

**Dependencies**: Phase 2 must be complete.
**Deliverables**:
- A functional chat interface using OpenAI ChatKit that communicates with the backend.
- End-to-end tests simulating user conversations for creating, listing, updating, and deleting tasks.
- Validation report confirming that all success criteria from the spec (AI accuracy, latency, statelessness) are met.

## Component Breakdown

- **`backend/models/conversation.py`**: New SQLModel for `ConversationMessage`.
- **`backend/services/conversation_service.py`**: Logic to read/write conversation history.
- **`backend/services/task_service.py`**: Existing or new service with task CRUD functions.
- **`mcp_server/tools.py`**: Implementation of the 5 MCP tools (`add_task`, etc.).
- **`backend/routers/chat.py`**: The new FastAPI router for the `/chat` endpoint.
- **`backend/agents/todo_agent.py`**: Configuration and core logic for the OpenAI Agent.
- **`frontend/components/Chat.tsx`**: The new frontend component for the chat interface.

## Key Decisions (ADRs)

- **ADR-006: Stateless Conversation Management**
  - **Decision**: The system will not hold any conversation state in memory. Every request to the `/chat` endpoint will reconstruct the context by fetching the user's conversation history from the database.
  - **Rationale**: Aligns with Constitution Principle #2 (Stateless Backend), ensuring scalability and reliability.
- **ADR-007: Agent-Tool Communication Protocol**
  - **Decision**: The AI Agent is strictly prohibited from direct database or service layer access. All actions MUST be performed by invoking tools on the MCP Server.
  - **Rationale**: Enforces Constitution Principle #4 (Agent Isolation), providing a critical security boundary.
- **ADR-008: Ambiguous Command Resolution Strategy**
  - **Decision**: When the AI encounters an ambiguous command, it will present the user with a numbered list of matching items and ask for selection.
  - **Rationale**: Based on the clarification session, this provides the best user experience by being explicit and easy to use.

## Testing Strategy

- **Unit Tests**: Each MCP tool will have unit tests to verify its interaction with the database service layer in isolation.
- **Integration Tests**: The `/chat` endpoint will be tested to ensure the agent is invoked correctly and calls the appropriate MCP tool based on input.
- **E2E Tests**: Automated scripts will simulate full user conversations (e.g., "add a task", "list my tasks", "mark it as done") and assert that the database state is correct at each step.
- **Performance Tests**: Load testing will be performed on the `/chat` endpoint to ensure the P95 response time is below the 3-second success criterion.
