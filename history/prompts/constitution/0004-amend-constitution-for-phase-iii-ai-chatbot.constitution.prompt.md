---
id: 0004
title: Amend Constitution for Phase III AI Chatbot
stage: constitution
date: 2025-12-06
surface: agent
model: gemini-pro
feature: "Phase III AI Chatbot"
branch: "main"
user: "system"
command: "/sp.constitution"
labels: ["constitution", "architecture", "ai"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - none
---

## Prompt

/sp.constitution

Generate a complete, strict, and judge-ready constitution for 
**Phase III: Todo AI Chatbot** of my project.

Project context:
- Phase II is a complete Todo application
- Backend: FastAPI
- Database: PostgreSQL using SQLModel ORM
- Authentication and authorization already exist from Phase II
- Phase III introduces an AI-powered conversational interface

System Architecture (must be reflected in the constitution):
- Client (Chat UI) sends messages to Backend API
- Backend exposes a single chat endpoint:
  POST /api/{user_id}/chat
- Backend retrieves conversation history from the database
- Backend invokes an AI Agent (OpenAI Agents SDK)
- AI Agent does NOT access the database directly
- AI Agent communicates only via MCP tools
- MCP Server (Official MCP SDK) exposes task-specific tools
- MCP tools interact with the database through service/repository layers
- Database is the single source of truth
- Entire request lifecycle is stateless

Phase III requirements:
- Use OpenAI Agents SDK for AI reasoning
- Use MCP (Model Context Protocol) with the Official MCP SDK
- Stateless backend architecture is mandatory
- Conversation history and messages are persisted in the database
- All task-related actions must pass through MCP tools
- Direct database access by the AI agent is strictly forbidden

Required MCP tools:
- add_task
- list_tasks
- update_task
- delete_task
- complete_task

Technology Stack
Component                          Technology 
Frontend                              OpenAI ChatKit 
Backend                               Python FastAPI 
AI Framework                       OpenAI Agents SDK 
MCP Server                          Official MCP SDK 
ORM                                     SQLModel 
Database                               Neon Serverless PostgreSQL 
Authentication                       Better Auth

The constitution must clearly define:
1. Overall system architecture and data flow
2. Statelessness rules and request lifecycle
3. Responsibilities of Backend, Agent, MCP Server, and Database
4. Agent behavior, reasoning rules, and tool-calling constraints
5. MCP safety rules and isolation boundaries
6. Authentication and user-scoping enforcement
7. Frontend and backend interaction boundaries
8. Explicit forbidden behaviors
9. Enforcement priority and success criteria

Rules:
- Do NOT invent new endpoints, tools, or database fields
- Do NOT modify or duplicate existing Phase II APIs
- Do NOT allow the agent to bypass MCP tools
- Follow Spec-Kit / GEMINI-style constitution format
- Use clear, professional English
- Organize content with headings and bullet points

## Response snapshot

I have successfully updated the project constitution to version 2.0.0, incorporating the specific architectural and behavioral rules for the new AI Chatbot feature. The changes have been written to `.specify/memory/constitution.md`.

## Outcome

- ✅ Impact: Major update to project governance, defining strict architectural principles for the new AI chatbot feature. This establishes clear boundaries and rules for development, ensuring security, scalability, and maintainability.
- 🧪 Tests: No tests were run as this was a documentation change.
- 📁 Files: Modified `.specify/memory/constitution.md`.
- 🔁 Next prompts: The user can now proceed with planning or implementation based on the new constitution.
- 🧠 Reflection: The user provided a very clear and detailed prompt, which made it straightforward to generate the new constitution. The process of reading the existing file, drafting the new principles based on the user's requirements, and then writing the final file worked smoothly. Creating the PHR afterwards provides a good record of the action.

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): null
- Next experiment (smallest change to try): n/a
