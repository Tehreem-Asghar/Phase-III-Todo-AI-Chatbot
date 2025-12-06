<!--
    SYNC IMPACT REPORT
    - Version change: 2.0.0 -> 3.0.0
    - Modified principles:
        - Principle 1: General -> System Architecture: Single Source of Truth
        - Principle 2: Code Quality -> Stateless Backend: Request Lifecycle
        - Principle 3: Testing -> Data Flow: Unidirectional & Explicit
        - Principle 4: Performance -> Agent Isolation: MCP-Only Communication
        - Principle 5: Security -> MCP Tooling: Defined & Immutable
        - Principle 6: Architecture -> Authentication & Authorization: User-Scoped
    - Added sections:
        - Principle 7: API Consistency: No Duplication or Modification
        - Principle 8: Frontend Interaction: Standardized Contracts
        - Principle 9: Enforcement and Success Criteria
    - Removed sections: None
    - Templates requiring updates:
        - ✅ .specify/templates/plan-template.md
        - ✅ .specify/templates/spec-template.md
        - ✅ .specify/templates/tasks-template.md
    - Follow-up TODOs: None
-->
# Constitution for Phase III: Todo AI Chatbot

## 1. Governance

-   **Constitution Version**: `3.0.0`
-   **Ratification Date**: `2025-12-06`
-   **Last Amended Date**: `2025-12-06`
-   **Amendment Process**: Changes MUST be proposed via a pull request, reviewed by the project lead, and merged to be considered ratified.
-   **Compliance**: All code, infrastructure, and architectural decisions MUST adhere to this constitution. Non-compliant changes will be rejected.

## 2. Principles

### Principle 1: System Architecture: Single Source of Truth

-   **Name**: System Architecture: Single Source of Truth
-   **Rule**: The **Neon Serverless PostgreSQL** database is the one and only source of truth for all application data, including users, tasks, and conversation history. All data mutations and retrievals MUST go through the designated **SQLModel ORM** service/repository layer. There are no exceptions.
-   **Rationale**: Centralizing data access prevents inconsistencies, race conditions, and unauthorized data manipulation. It ensures data integrity and simplifies auditing and maintenance.

### Principle 2: Stateless Backend: Request Lifecycle

-   **Name**: Stateless Backend: Request Lifecycle
-   **Rule**: The **Python FastAPI** backend MUST be entirely stateless. Each API request must be treated as an atomic, independent transaction containing all necessary information for its processing. No session state, application-level caches, or in-memory data persistence are permitted between requests.
-   **Rationale**: Statelessness is mandatory for scalability, reliability, and simplified deployments in a serverless or containerized environment. It ensures that any instance of the backend can handle any user request at any time.

### Principle 3: Data Flow: Unidirectional & Explicit

-   **Name**: Data Flow: Unidirectional & Explicit
-   **Rule**: The request and data flow is fixed and MUST follow this exact sequence:
    1.  **Client (OpenAI ChatKit)** sends a user message to the Backend API.
    2.  **Backend API (`POST /api/{user_id}/chat`)** receives the request, authenticates the user, and retrieves the relevant conversation history from the database.
    3.  **Backend** invokes the **OpenAI Agent (Agents SDK)** with the user message and history.
    4.  **AI Agent** performs reasoning and invokes one or more **MCP Tools**.
    5.  **MCP Server (Official MCP SDK)** executes the tool, which calls the underlying database service layer.
    6.  **Database** commits the transaction.
    7.  The response flows back through the same chain.
-   **Rationale**: A strict, unidirectional data flow ensures predictability, traceability, and security. It prevents circular dependencies and makes the system easier to debug and monitor.

### Principle 4: Agent Isolation: MCP-Only Communication

-   **Name**: Agent Isolation: MCP-Only Communication
-   **Rule**: The **OpenAI Agent** is strictly forbidden from accessing the database directly. It MUST NOT have any knowledge of the database schema, ORM, or any backend service layers. Its SOLE mechanism for interacting with the application's business logic is by calling the tools exposed by the **MCP Server**.
-   **Rationale**: This creates a critical security boundary. Isolating the agent prevents it from performing arbitrary or malicious operations on the database. It enforces the principle of least privilege and contains the agent's blast radius.

### Principle 5: MCP Tooling: Defined & Immutable

-   **Name**: MCP Tooling: Defined & Immutable
-   - **Rule**: The AI Agent's capabilities are strictly limited to the following MCP tools. No other tools may be created or used.
    - `add_task`
    - `list_tasks`
    - `update_task`
    - `delete_task`
    - `complete_task`
-   **Rationale**: Limiting the agent's toolset ensures its behavior is predictable and constrained to the intended functionality. It prevents scope creep and unintended interactions with the system.

### Principle 6: Authentication & Authorization: User-Scoped

-   **Name**: Authentication & Authorization: User-Scoped
-   - **Rule**: All API requests MUST be authenticated using the existing **Better Auth** JWT mechanism from Phase II. The backend API (`/api/{user_id}/chat`) MUST enforce that all subsequent operations (history retrieval, agent invocation, MCP tool execution) are strictly scoped to the authenticated `user_id`. The agent or MCP tools must not be responsible for verifying user identity.
-   **Rationale**: Security must be enforced at the perimeter. Centralizing authentication and authorization at the API gateway ensures that no unauthenticated or unauthorized actions can be performed deeper in the system.

### Principle 7: API Consistency: No Duplication or Modification

-   **Name**: API Consistency: No Duplication or Modification
-   **Rule**: The existing Phase II APIs MUST NOT be modified or duplicated. The new chat functionality will be exposed exclusively through the `POST /api/{user_id}/chat` endpoint. Do not create new RESTful endpoints for tasks if they can be accomplished via the chat interface.
-   **Rationale**: This maintains a clean and consistent API surface. It avoids creating redundant data access patterns and ensures that the conversational interface is the primary method for AI-driven interactions.

### Principle 8: Frontend Interaction: Standardized Contracts

-   **Name**: Frontend Interaction: Standardized Contracts
-   **Rule**: The **OpenAI ChatKit** client will interact with the backend through the single `POST /api/{user_id}/chat` endpoint. The request and response payloads MUST adhere to a strict, documented contract. The client is responsible for managing UI state and rendering the conversation.
-   **Rationale**: A clear contract between the frontend and backend decouples their development and allows them to evolve independently.

### Principle 9: Enforcement and Success Criteria

-   **Name**: Enforcement and Success Criteria
-   **Rule**: A change is considered successful if and only if it fully adheres to every principle in this constitution. Automated checks, code reviews, and architectural reviews MUST explicitly validate against these rules. Any deviation is considered a build-breaking failure.
-   **Rationale**: Strict enforcement ensures the architectural integrity, security, and scalability of the system are never compromised.

## 3. Technology Stack

| Component         | Technology                 |
| ----------------- | -------------------------- |
| Frontend          | OpenAI ChatKit             |
| Backend           | Python FastAPI             |
| AI Framework      | OpenAI Agents SDK          |
| MCP Server        | Official MCP SDK           |
| ORM               | SQLModel                   |
| Database          | Neon Serverless PostgreSQL |
| Authentication    | Better Auth                |