# Data Models for AI Chatbot Feature

This document defines the database schemas for the new entities required to support the AI Chatbot feature, as well as the existing `Task` model for context. These models will be implemented using SQLModel.

## `ConversationMessage` Model (New)

Represents a single message within a user's conversation history.

**Schema Definition**:

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | `int` | Primary Key, Auto-incrementing | Unique identifier for the message. |
| `user_id` | `int` | Foreign Key (`user.id`), Not Null | The user this message belongs to. |
| `role` | `str` | Not Null | The role of the message sender. Must be either 'user' or 'assistant'. |
| `content` | `str` | Not Null | The text content of the message. Per clarification, this data MUST be encrypted at rest. |
| `created_at` | `datetime` | Not Null, Auto-generated | Timestamp of when the message was created. |

**Retention Policy**: Per clarification, `ConversationMessage` records are retained indefinitely unless the parent `User` account is deleted.

## `Task` Model (Existing)

Represents a single todo item. This is an existing model from Phase II.

**Schema Definition**:

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | `int` | Primary Key, Auto-incrementing | Unique identifier for the task. |
| `description` | `str` | Not Null | The content of the todo task. |
| `status` | `str` | Not Null, Default: 'pending' | The current status of the task (e.g., 'pending', 'completed'). |
| `user_id` | `int` | Foreign Key (`user.id`), Not Null | The user this task belongs to. |
| `created_at` | `datetime` | Not Null, Auto-generated | Timestamp of when the task was created. |

## `User` Model (Existing)

Represents a user of the application.

**Schema Definition**:

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | `int` | Primary Key, Auto-incrementing | Unique identifier for the user. |
| `username` | `str` | Not Null, Unique | The user's chosen username. |
| `hashed_password`| `str` | Not Null | The user's hashed password for authentication. |
