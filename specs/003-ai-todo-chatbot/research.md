# Research & Decisions for AI Chatbot Feature

This document records the key architectural and technology decisions for the AI Chatbot feature. As the initial specification was comprehensive and a clarification round was completed, no open research tasks were needed.

## Decision 1: AI Framework Selection

-   **Decision**: Use the **OpenAI Agents SDK** for AI reasoning and tool invocation.
-   **Rationale**: This choice is mandated by the project requirements. The OpenAI Agents SDK is specifically designed for building autonomous agents that can use tools, making it a perfect fit for our use case. It simplifies the process of managing conversation state, tool definitions, and agent invocation.
-   **Alternatives Considered**:
    -   *LangChain/LlamaIndex*: While powerful, they introduce a higher level of abstraction and more dependencies. The OpenAI SDK is a more direct and lighter-weight solution for this specific stack.
    -   *Custom Implementation*: Building a custom agent loop would be time-consuming and error-prone, reinventing the wheel that the official SDK provides.

## Decision 2: Agent-to-Application Communication Protocol

-   **Decision**: Use the **Model Context Protocol (MCP)** via the Official MCP SDK as the exclusive communication layer between the AI Agent and the application's business logic.
-   **Rationale**: This is a core architectural mandate from the project constitution (Principle #4: Agent Isolation). MCP provides a secure, standardized, and auditable way for the agent to perform actions without having any direct access to the database or internal services. This is critical for security and modularity.
-   **Alternatives Considered**:
    -   *Direct API Calls*: Allowing the agent to call the application's REST API would tightly couple the agent to the API structure and bypass the intended security layer.
    -   *Direct Database Access*: This is explicitly forbidden by the constitution as it would present a massive security risk and violate the principle of least privilege.

## Decision 3: Backend Framework and ORM

-   **Decision**: Use **FastAPI** as the backend web framework and **SQLModel** as the ORM.
-   **Rationale**: These technologies are established in the existing Phase II stack. Maintaining consistency reduces cognitive overhead, simplifies dependency management, and leverages existing expertise. FastAPI provides high performance and automatic API documentation, while SQLModel offers a modern, type-hinted approach to database interaction.
-   **Alternatives Considered**: None. Adherence to the existing stack is a primary constraint.
