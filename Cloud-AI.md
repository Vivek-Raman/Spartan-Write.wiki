LangGraph agent defined in the cloud server. Authenticated chat requests are initiated from the frontend directly to the cloud server.

```mermaid
sequenceDiagram
    participant R as React (Tauri)
    participant S as Sidecar (Local FastAPI)
    participant C as Cloud (LangGraph + CopilotKit)
    participant OR as OpenRouter (LLM)

    R->>C: POST /copilotkit (User Prompt + JWT)
    C->>C: Verify JWT & Domain
    C->>OR: Call LLM with Tool Definitions
    OR-->>C: Returns Tool Call (e.g., "write_contents_to_file")
    C-->>R: Stream Tool Execution Request
    
    R->>S: POST /tools/search (Local execution)
    S->>S: Run Python Tool logic
    S-->>R: Returns Tool Results
    
    R->>C: POST /copilotkit (Send Tool Results back)
    C->>OR: Pass Results to LLM
    OR-->>C: Returns Final Answer (text)
    C-->>R: Stream Final Answer to User
```
