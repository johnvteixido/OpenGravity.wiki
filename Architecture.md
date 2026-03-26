# 🏗️ OpenGravity Architecture

OpenGravity utilizes a multi-process architecture to decouple the user interface from the heavy-lifting agent orchestrator and local LLM execution. 

---

## High-Level Component Diagram

```text
┌─────────────────────────────────────────────────────┐
│                  OpenGravity App                     │
│  ┌─────────────┐    ┌───────────────────────────┐   │
│  │  Electron   │◄──►│  React UI (Renderer)       │   │
│  │  Main Proc  │    │  Chat · Tasks · Artifacts  │   │
│  └──────┬──────┘    └───────────────────────────┘   │
│         │ IPC / WebSocket                            │
│  ┌──────▼──────────────────────────────────────┐    │
│  │         Python Agent Server (FastAPI)         │    │
│  │  ┌──────────┐  ┌────────┐  ┌─────────────┐  │    │
│  │  │Orchestrat│  │ Planner│  │  Executor   │  │    │
│  │  └──────────┘  └────────┘  └──────┬──────┘  │    │
│  │                                    │ Tools   │    │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌───────┐ │    │
│  │  │  File  │ │ Shell  │ │Browser │ │Search │ │    │
│  │  └────────┘ └────────┘ └────────┘ └───────┘ │    │
│  └──────────────────────┬──────────────────────┘    │
│                          │ HTTP                      │
│  ┌───────────────────────▼───────────────────────┐  │
│  │              Ollama (Local LLM)                │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

## Component Breakdown

1. **React Renderer:** Handles the dynamic user interface, visualizing the chat timeline, tasks, implementation plans, and artifacts.
2. **Electron Main Process:** Manages application lifecycle, window state, and establishes IPC bridges to the renderer. Crucially, it bootstraps the Python Agent Server upon launch.
3. **Python Agent Server:** A FastAPI-backed orchestrator responsible for managing agent state, planning tool executions, handling memory context, and securely communicating with the Ollama backend.
4. **Tool Sandbox:** An isolated boundary where specific agent actions (Browser Automation, terminal access, file system reading/writing) are physically constrained.

The React renderer communicates with the stateful Python agent server primarily over WebSocket, allowing low-latency, real-time streaming of tokens to the interface.
