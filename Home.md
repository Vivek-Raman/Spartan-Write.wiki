# Architecture

The application is built as two separate modules: the backend and the frontend.
The backend is responsible for performing all of the file changes and AI interactions.
The frontend is the interface that the user sees and manipulates.

```mermaid
sequenceDiagram
    participant User
    box Latex Doc Builder
        participant Frontend
        participant Backend
    end
    participant LLM

    User->>+Frontend: Requests a change in the document
    Frontend->>+Backend: Invokes using credentials
    Backend->>+LLM: Asks AI to make the change
    LLM->>-Backend: AI returns steps to change doc
    Backend->>-Frontend: Document updated
    Frontend->>-User: Refreshes to see updated document
```

## Backend

The backend is built using Python.
- It is a CLI tool built using the `click` library.
- It uses `platformdirs` to store user configuration.
- `pydantic-ai` is used to interact with an LLM and incorporate agentic tooling.
- It performs file reads and writes using Python's native `os` library.

The CLI tool is bundled using `pyinstaller`, which creates a standalone binary executable file.

## Frontend

The frontend is a native desktop app built using Tauri, a cross-platform native application development framework.
- The interface is built on top of Tauri using React.
- UI components are designed based on ShadCN and Tailwind CSS libraries.

Tauri has powerful packaging options, enabling easy integration of the two modules. 

## Integration

Tauri has a provision to bundle and interact with external binaries called Sidecar.
It also provides a Sidecar API for the frontend to interact with the binaries.

- The build process first creates the Python standalone executable binary.
- The binary is copied into the Tauri codebase.
- Tauri creates a package and bundles the binary along with the UI.
- The final output is an installable program that includes the backend program within itself.

# Tech stack

**Backend**
- Python
- `click` for CLI interface.
- `platformdirs` for storing config info.
- `os` for file operations.
- `pydantic-ai` for agentic AI operations.

**Frontend**
- Javascript
- `React` for frontend development.
- `Tailwind CSS` for styling.
- `ShadCN` for reusable and accessible UI components.
- `Tauri` for application packaging.
