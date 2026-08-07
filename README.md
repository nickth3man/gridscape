# Gridscape

![Implementations](https://img.shields.io/badge/implementations-8-blue)

> An infinite spatial canvas for exploring interconnected concepts through AI-generated text — implemented independently in as many languages as the community wants.

Start from a single topic and grow a non-linear knowledge tree. Every response becomes a card on an infinite canvas: explanatory text, clickable concepts, and follow-up prompts that spawn child cards. Cards can be panned, zoomed, dragged, regenerated, and versioned.

This repository is the **umbrella hub**. It holds the specification and the index of implementations — it contains no runnable code of its own. Every implementation lives in its own standalone repository, one per language.

---

## How it fits together

Every implementation exposes the same HTTP/JSON contract, so any frontend can be paired with any backend, and any backend can be paired with any frontend. Backend language never leaks into the client.

```mermaid
flowchart LR
    subgraph Client["Any frontend"]
        UI["React · Vue · Svelte · native · CLI · ..."]
    end

    subgraph Backend["One Gridscape backend — any language"]
        API["HTTP/JSON API"]
        Canvas["In-memory canvas store"]
        Model["Node model & tree relationships"]
        Layout["Collision-aware spatial layout"]
        Parser["Markdown / link / prompt parser"]
    end

    Contracts["contracts/<br/>node schema · parser fixtures · frontend behavior"]
    Provider["LLM provider<br/>OpenRouter · OpenAI · ..."]

    UI <-->|"REST / JSON"| API
    API --> Canvas
    API --> Model
    API --> Layout
    API --> Parser
    Parser -->|"chat completion"| Provider
    Contracts -.->|"defines"| API
    Contracts -.->|"defines"| UI
```

Canvas state lives in memory inside the backend process — sessions are not durable across restarts, and there is no built-in authentication or user accounts.

## Implementations

| Language | Repository | Status |
|---|---|---|
| Rust | [gridscape-rust](https://github.com/nickth3man/gridscape-rust) | Created |
| TypeScript | [gridscape-ts](https://github.com/nickth3man/gridscape-ts) | Created |
| Python | [gridscape-py](https://github.com/nickth3man/gridscape-py) | Created |
| Go | [gridscape-go](https://github.com/nickth3man/gridscape-go) | Created |
| Kotlin | [gridscape-kotlin](https://github.com/nickth3man/gridscape-kotlin) | Created |
| C++ | [gridscape-cpp](https://github.com/nickth3man/gridscape-cpp) | Created |
| C | [gridscape-c](https://github.com/nickth3man/gridscape-c) | Created |
| C# | [gridscape-csharp](https://github.com/nickth3man/gridscape-csharp) | Created |

Each repository is standalone: its own source, tests, build tooling, `.env.example`, and local copy of the `contracts/` directory described below. None of them require this hub repository, another implementation, or a specific frontend to run.

Adding a new language? See [Adding a new implementation](#adding-a-new-implementation).

## Generation flow

```mermaid
sequenceDiagram
    actor U as User
    participant C as Client (any frontend)
    participant B as Backend (any language)
    participant L as LLM provider

    C->>B: POST /api/canvas
    B-->>C: { canvasId }

    U->>C: Enter a topic
    C->>B: POST /api/canvas/:id/generate { prompt }
    B->>L: chat completion (system + prompt)
    L-->>B: plain Markdown response
    B->>B: parse text, links, follow-up prompts
    B-->>C: { node } — root at (0, 0)
    C->>C: render card
    C->>B: PUT /api/canvas/:id/nodes/:nid/measure { height }

    U->>C: Click a link or follow-up prompt
    C->>B: POST /api/canvas/:id/generate { prompt, parentId }
    B->>B: place child, avoiding collisions
    B-->>C: { node } — child beside its parent

    U->>C: Drag a card
    C->>B: PUT /api/canvas/:id/nodes/:nid/position { x, y }

    U->>C: Regenerate a card
    C->>B: POST /api/canvas/:id/nodes/:nid/regenerate
    B-->>C: { node } — new version, active

    U->>C: Switch to an earlier version
    C->>B: PUT /api/canvas/:id/nodes/:nid/version { versionIndex }
    B-->>C: { node } — selected version, active

    U->>C: Delete a card
    C->>B: DELETE /api/canvas/:id/nodes/:nid
    B-->>C: { deletedIds } — node and all descendants

    Note over C,B: GET /api/canvas/:id/nodes reloads full canvas state at any time
```

## Core data model

Every backend returns complete `GridNodeData` objects:

```json
{
  "id": "node-...",
  "x": 800,
  "y": 200,
  "width": 400,
  "height": 400,
  "prompt": "event horizon",
  "text": "Markdown with [Term](Term) links...",
  "prompts": [
    "follow-up question 1",
    "follow-up question 2",
    "follow-up question 3"
  ],
  "links": [
    { "label": "Term", "target": "Term" }
  ],
  "status": "ready",
  "versionIndex": 0,
  "versions": [
    {
      "prompt": "event horizon",
      "text": "Markdown content...",
      "prompts": ["follow-up question"],
      "links": [{ "label": "Term", "target": "Term" }]
    }
  ],
  "parentId": "node-..."
}
```

The shared node schema is stored in each backend repository at `contracts/node.schema.json`.

### Domain behavior

- Generating without `parentId` creates a root node at `(0, 0)`.
- Generating with `parentId` creates a child to the right of its parent.
- Child placement avoids collisions using node width and measured height.
- Regeneration creates a new version and makes it active.
- Version selection updates the active text, links, and prompts.
- Deleting a node deletes that node and all descendants.
- Position updates persist node coordinates in the in-memory canvas session.
- Measurement updates persist rendered height for future collision avoidance.

## API

All implementations expose the same endpoints.

| Method | Endpoint | Body | Response |
|---|---|---|---|
| `POST` | `/api/canvas` | — | `{ "canvasId": "..." }` |
| `GET` | `/api/canvas/:id/nodes` | — | `{ "nodes": [...] }` |
| `POST` | `/api/canvas/:id/generate` | `{ "prompt", "parentId?" }` | `{ "node": {...} }` |
| `POST` | `/api/canvas/:id/nodes/:nid/regenerate` | — | `{ "node": {...} }` |
| `DELETE` | `/api/canvas/:id/nodes/:nid` | — | `{ "deletedIds": [...] }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/version` | `{ "versionIndex" }` | `{ "node": {...} }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/position` | `{ "x", "y" }` | `{ "node": {...} }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/measure` | `{ "height" }` | `{ "ok": true }` |
| `GET` | `/api/frontend-spec` | — | Complete frontend behavior contract |

## JSON-free LLM contract

Models are not required to produce JSON or structured output.

Each backend calls a chat-completions-compatible provider with a system message and user prompt. The model returns plain Markdown with this structure:

```markdown
Brief explanatory text containing links such as [Concept](Concept).

## Explore further

- [Follow-up question 1](Follow-up question 1)
- [Follow-up question 2](Follow-up question 2)
- [Follow-up question 3](Follow-up question 3)
```

The backend parser:

- Removes the `## Explore further` section from display text.
- Extracts up to three suggested prompts from that section.
- Extracts inline Markdown links from the explanatory text.
- Returns the extracted values as `text`, `prompts`, and `links`.

This design works with models that do not support JSON mode, structured outputs, or function calling. Parser fixtures are stored in each repository at `contracts/parser_cases.json`.

## Recreating the frontend

A frontend can be implemented independently in any UI technology. No backend serves or requires the original frontend.

Fetch:

```http
GET /api/frontend-spec
```

The response describes the current Gridscape visual and interaction contract, including:

- Canvas pan and zoom formulas.
- Zoom limits and pointer-centered zooming.
- Minimap dimensions, world bounds, edges, nodes, and viewport navigation.
- Card dimensions, colors, borders, shadows, fonts, and responsive breakpoints.
- Parent-child Bézier connection geometry.
- Typewriter timing and Markdown rendering rules.
- Loading messages, transitions, and error presentation.
- Optimistic placeholder-node behavior.
- Empty-state search UI and random-topic list.
- Reset confirmation and transform reset behavior.
- Character and node-count badges.
- Exact drag and position-persistence behavior.
- Clickable Markdown-link matching rules.
- Accessibility labels and user-facing copy.
- Motion transitions and animation timing.

The contract is stored locally in every backend repository at `contracts/frontend.behavior.json`.

## Configuration

All implementations use the same environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `AI_PROVIDER` | `openrouter` | Provider name: `openrouter` or `openai` |
| `OPENROUTER_API_KEY` | — | OpenRouter API key |
| `OPENROUTER_MODEL` | `openai/gpt-oss-20b` | OpenRouter model id |
| `OPENAI_API_KEY` | — | OpenAI API key |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI model id |
| `PORT` | `3000` | HTTP listening port |

Each repository includes an `.env.example` file. Copy it to `.env`, provide the provider API key, and start the backend using that repository's README instructions.

## Adding a new implementation

Gridscape is designed to grow. To add a backend in a new language:

1. Create a new repository named `gridscape-<language>`.
2. Implement the [API](#api) exactly: same endpoints, methods, and JSON shapes.
3. Copy `contracts/node.schema.json`, `contracts/parser_cases.json`, and `contracts/frontend.behavior.json` into the new repository and keep behavior in sync with them.
4. Follow the [JSON-free LLM contract](#json-free-llm-contract) — parse plain Markdown, don't require JSON mode or function calling.
5. Support the same [environment variables](#configuration).
6. Write a self-contained README: language, prerequisites, run/build commands, and configuration. It should not depend on this hub or on any sibling repository.
7. Add a row for the new language to the [implementations table](#implementations) above.

## Status

All listed language repositories have been created. Each is maintained independently and contains its own implementation, configuration, tests, and contracts.
