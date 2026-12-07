# Stateful AI Assistant — Architecture

## Goal

Rebuild the original chatbot as a modular, testable conversational AI application. The first milestone preserves the existing core capability: streamed conversations with durable, isolated threads.

## Architectural principles

- **One graph, one persistence strategy:** the application uses a single LangGraph backend and a durable SQLite checkpointer. The old in-memory and SQLite backends will not coexist as separate application paths.
- **Clear boundaries:** UI code does not construct prompts, call models, or access checkpoint tables directly.
- **Explicit state:** graph state is typed and updated through LangGraph reducers.
- **Configuration outside code:** provider credentials and runtime settings come from environment variables.
- **Testability:** graph logic, persistence, and UI orchestration are separated so the first two can be tested without Streamlit.
- **Incremental complexity:** memory, tools, approval flows, and evaluation are added only after the baseline works.

## Target component layout

```text
src/stateful_ai/
├── config.py                 # Environment-backed settings
├── application/
│   └── chat_service.py       # Application-facing chat operations
├── graph/
│   ├── state.py              # Typed graph state
│   ├── nodes.py              # Model and future tool nodes
│   └── builder.py            # Graph construction and compilation
├── memory/
│   ├── summarizer.py         # Future conversation summarisation
│   └── long_term.py          # Future cross-thread memory
├── tools/
│   └── registry.py           # Explicitly approved tool registry
├── persistence/
│   └── checkpointer.py       # SQLite connection/checkpointer lifecycle
└── ui/
    └── streamlit_app.py      # Presentation layer

tests/
├── unit/
└── integration/
```

## Request lifecycle

1. The Streamlit UI collects a user message and the selected conversation thread ID.
2. The chat service validates the request and constructs the LangGraph config.
3. The graph receives the new human message and resumes the matching checkpoint.
4. The model node generates a response; message updates are handled by the graph state reducer.
5. LangGraph persists the updated state through the SQLite checkpointer.
6. The service streams response chunks to the UI.
7. The UI renders the result without owning conversation state beyond presentation/session details.

## State and persistence

- `messages`: ordered LangChain messages, updated using `add_messages`.
- `thread_id`: supplied through LangGraph's configurable runtime configuration; it is not duplicated as mutable graph state.
- Checkpoints: stored in SQLite and isolated by `thread_id`.
- Long-term memory: a separate future capability, not the same thing as checkpoint history.

## Planned graph evolution

**Baseline:** START → assistant → END.

**Tool-enabled:** START → assistant → (tools → assistant)* → END, with bounded execution and explicit tool registration.

**Approval flow:** sensitive actions pause through a LangGraph interrupt and resume only after an explicit user decision.

**Memory flow:** relevant long-term memories and a compact conversation summary are loaded before generation. Memory writes are explicit and independently testable.

## Non-goals for the first milestone

- No microservices or distributed message broker.
- No custom vector database infrastructure.
- No autonomous actions without user approval.
- No premature switch from Streamlit to a separate frontend/backend stack.
