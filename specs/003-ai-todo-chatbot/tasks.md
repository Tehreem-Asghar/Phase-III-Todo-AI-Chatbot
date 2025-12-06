# Tasks: AI-powered Natural Language Todo Chatbot

**Input**: Design documents from `specs/003-ai-todo-chatbot/`
**Prerequisites**: plan.md, spec.md, data-model.md, contracts/

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel.
- **[Story]**: Which user story this task belongs to (US1, US2, etc.).

---

## Phase 1: Foundational Backend & MCP Tools

**Purpose**: Create the core backend models, services, and the secure MCP toolset that all user stories will depend on. This corresponds to Phase 1 in the implementation plan.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T001 [P] Create the `ConversationMessage` model in `backend/models/conversation.py` based on `data-model.md`.
- [ ] T002 [P] Create a `Task` model in `backend/models/task.py` if it doesn't already exist from Phase II.
- [ ] T003 Create the `ConversationService` in `backend/services/conversation_service.py` to handle reading/writing chat history. It will depend on T001.
- [ ] T004 Create or update the `TaskService` in `backend/services/task_service.py` with CRUD functions for tasks. It will depend on T002.
- [ ] T005 [P] Setup the basic MCP server entrypoint in `mcp_server/main.py`.
- [ ] T006 Implement the `add_task` MCP tool in `mcp_server/tools.py`. This tool will use the `TaskService`. (Depends on T004).
- [ ] T007 Implement the `list_tasks` MCP tool in `mcp_server/tools.py`. (Depends on T004).
- [ ] T008 Implement the `update_task` and `complete_task` MCP tools in `mcp_server/tools.py`. (Depends on T004).
- [ ] T009 Implement the `delete_task` MCP tool in `mcp_server/tools.py`. (Depends on T004).
- [ ] T010 Write unit tests for all five MCP tools in `backend/tests/test_mcp_tools.py` to ensure they interact correctly with the service layer.

**Checkpoint**: Foundational backend is ready. The system can now programmatically manage tasks and conversations via services and MCP tools.

---

## Phase 2: User Story 1 - Create a new task (P1) 🎯 MVP

**Goal**: Enable a user to create a new task using a natural language command.
**Independent Test**: Send a POST request to the `/chat` endpoint with a message like "add a task to buy milk" and verify a new task is created in the database for the authenticated user.

- [ ] T011 [P] Create the new chat router file in `backend/routers/chat.py`.
- [ ] T012 [P] Define the basic AI Agent configuration in `backend/agents/todo_agent.py`.
- [ ] T013 Implement the `POST /api/{user_id}/chat` endpoint in `backend/routers/chat.py`. This will handle authentication and history management. (Depends on T003).
- [ ] T014 Integrate the OpenAI Agents SDK into the chat endpoint in `backend/routers/chat.py` to process the user's message. (Depends on T012, T013).
- [ ] T015 Connect the AI agent to the `add_task` MCP tool, enabling it to create tasks based on user intent. This logic resides in `backend/agents/todo_agent.py` and is called from the router. (Depends on T006, T014).
- [ ] T016 Write an integration test in `backend/tests/test_chat_endpoint.py` for the "add task" flow.

**Checkpoint**: User Story 1 is functional. Users can now create tasks via the API. This is the first deliverable piece of value (MVP).

---

## Phase 3: User Story 2 - View existing tasks (P1)

**Goal**: Enable a user to ask the chatbot to list their tasks.
**Independent Test**: After creating tasks, send a request to `/chat` with "show me my tasks" and verify the response contains the correct task list.

- [ ] T017 [US2] Extend the AI agent logic in `backend/agents/todo_agent.py` to understand requests for listing tasks.
- [ ] T018 [US2] Connect the AI agent to the `list_tasks` MCP tool. (Depends on T007, T017).
- [ ] T019 [US2] Write an integration test in `backend/tests/test_chat_endpoint.py` for the "list tasks" flow.

**Checkpoint**: Users can now create and view tasks through conversation.

---

## Phase 4: User Story 3 - Mark a task as complete (P2)

**Goal**: Enable a user to mark a task as done using natural language.
**Independent Test**: Create a task, then send a request to `/chat` like "mark 'buy milk' as done" and verify the task's status is updated in the database.

- [ ] T020 [US3] Extend the AI agent logic in `backend/agents/todo_agent.py` to understand task completion requests.
- [ ] T021 [US3] Connect the AI agent to the `complete_task` (or `update_task`) MCP tool. (Depends on T008, T020).
- [ ] T022 [US3] Write an integration test in `backend/tests/test_chat_endpoint.py` for the "complete task" flow.

**Checkpoint**: Users can now complete the full lifecycle of a task (create, view, complete).

---

## Phase 5: User Story 4 - Delete a task (P2)

**Goal**: Enable a user to delete a task using natural language.
**Independent Test**: Create a task, then send a request to `/chat` like "delete the 'buy milk' task" and verify the task is removed from the database.

- [ ] T023 [US4] Extend the AI agent logic in `backend/agents/todo_agent.py` to understand task deletion requests.
- [ ] T024 [US4] Connect the AI agent to the `delete_task` MCP tool. (Depends on T009, T023).
- [ ] T025 [US4] Write an integration test in `backend/tests/test_chat_endpoint.py` for the "delete task" flow.

**Checkpoint**: All specified backend CRUD operations are now supported through the AI agent.

---

## Phase 6: Frontend & Validation

**Purpose**: Connect the frontend UI and perform final end-to-end validation.

- [ ] T026 [P] Create a new chat component in `frontend/components/Chat.tsx` using OpenAI ChatKit .
- [ ] T027 Implement the logic in `frontend/components/Chat.tsx` to call the backend `POST /api/{user_id}/chat` endpoint.
- [ ] T028 Create a new page (e.g., `frontend/src/app/chat/page.tsx`) to render the chat component.
- [ ] T029 Write an E2E test in `e2e-tests/chat.spec.ts` that simulates a full user conversation, covering all four user stories.
- [ ] T030 Perform load testing on the chat endpoint to validate the P95 latency is < 3 seconds.
- [ ] T031 [P] Update all relevant documentation, including `README.md`, based on the final implementation.

---

## Dependencies & Execution Order

- **Phase 1 (Foundational)** must be completed before any other phase can begin.
- **Phase 2 (US1)** depends on Phase 1.
- **Phases 3, 4, and 5 (US2, US3, US4)** depend on Phase 2. They can be worked on in parallel after Phase 2 is complete.
- **Phase 6 (Frontend)** depends on all backend phases (1-5) being complete and functional.

**MVP Path**: Complete Phase 1 → Complete Phase 2. At this point, the core feature is testable via the API.
