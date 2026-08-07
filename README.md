# Gridscape

Gridscape is an infinite spatial canvas for exploring interconnected concepts with AI-generated text.

A user starts with a topic. Gridscape generates a knowledge node containing explanatory Markdown, clickable key concepts, and suggested follow-up prompts. Clicking a concept or suggestion creates a child node, allowing the user to grow a non-linear knowledge tree that can be panned, zoomed, dragged, regenerated, and versioned.

This repository is the umbrella documentation repository. The implementation is split into independent backend repositories by language.

## Backend repositories

| Implementation | Repository | Status |
|---|---|---|
| Rust | [gridscape-rust](https://github.com/nickth3man/gridscape-rust) | Created |
| TypeScript | [gridscape-ts](https://github.com/nickth3man/gridscape-ts) | Created |
| Python | [gridscape-py](https://github.com/nickth3man/gridscape-py) | Created |
| Go | [gridscape-go](https://github.com/nickth3man/gridscape-go) | Created |
| Kotlin | [gridscape-kotlin](https://github.com/nickth3man/gridscape-kotlin) | Created |
| C++ | [gridscape-cpp](https://github.com/nickth3man/gridscape-cpp) | Created |
| C | [gridscape-c](https://github.com/nickth3man/gridscape-c) | Created |
| C# | [gridscape-csharp](https://github.com/nickth3man/gridscape-csharp) | Created |

Each backend repository is standalone. It contains its own source, tests, language-specific build configuration, environment template, and local `contracts/` directory. No backend requires the original frontend project to run.

## System architecture

```text
┌─────────────────────┐
│  Any Gridscape UI   │
│  React, Vue, native │
└──────────┬──────────┘
           │ REST/JSON
           ▼
┌──────────────────────────────────────┐
│  One Gridscape backend               │
│                                      │
│  Canvas sessions                      │
│  Node model and tree relationships    │
│  Collision-aware spatial placement    │
│  Versioning and regeneration          │
│  Cascade deletion                     │
│  Markdown parsing                    │
│  LLM provider integration             │
└──────────────────────────────────────┘
```

The frontend and backend are decoupled through an HTTP/JSON contract. Backend language does not leak into the client. A client only needs to understand the API responses and the frontend behavior contract.

Each backend keeps canvas state in memory. Canvas sessions are not durable across process restarts, and the backend does not provide authentication or user accounts.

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

The shared node schema is stored in each backend repository at:

```text
contracts/node.schema.json
```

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

All backend repositories expose the same endpoints.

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

### Generation flow

1. Create a canvas session.
2. Generate a root node or child node.
3. Render the returned node.
4. Send the rendered height to `/measure`.
5. Use `links` and `prompts` to create child-node actions.
6. Persist user dragging through `/position`.
7. Use `/regenerate` and `/version` for alternate node versions.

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

This design works with models that do not support JSON mode, structured outputs, or function calling.

Parser fixtures are stored in each repository at:

```text
contracts/parser_cases.json
```

## Recreating the frontend

A frontend can be implemented independently in any UI technology. The backend does not serve or require the original frontend.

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

The contract is stored locally in every backend repository at:

```text
contracts/frontend.behavior.json
```

## Configuration

All backends use the same environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `AI_PROVIDER` | `openrouter` | Provider name: `openrouter` or `openai` |
| `OPENROUTER_API_KEY` | — | OpenRouter API key |
| `OPENROUTER_MODEL` | `openai/gpt-oss-20b` | OpenRouter model id |
| `OPENAI_API_KEY` | — | OpenAI API key |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI model id |
| `PORT` | `3000` | HTTP listening port |

Each backend repository includes an `.env.example` file. Copy it to `.env`, provide the provider API key, and start the backend using that repository's README instructions.

## Choosing a backend

The implementations share the same behavior and API contract. Choose based on deployment and tooling needs:

- **Rust** — axum and reqwest; compiled binary with strong static typing.
- **TypeScript** — Express; convenient Node.js development workflow.
- **Python** — Flask; simple scripting and service integration.
- **Go** — standard-library HTTP server with no third-party runtime dependencies.
- **C++** — cpp-httplib, nlohmann/json, and libcurl.
- **C** — raw sockets and libcurl with minimal runtime abstraction.

## Status

All language repositories have been created. Each repository is maintained independently and contains its own implementation, configuration, tests, and contracts.
