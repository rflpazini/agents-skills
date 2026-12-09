---
name: excalidraw-diagrams
description: Create architecture diagrams, flowcharts, sequence diagrams, entity-relationship diagrams, deployment diagrams, state machines, and other visual diagrams using the Excalidraw MCP tool. Trigger proactively whenever a conversation involves system architecture, design discussions, service interactions, data flows, state transitions, infrastructure topology, or any scenario where a visual diagram would clarify understanding. Also trigger when the user explicitly asks to draw, diagram, visualize, or sketch something.
---

# Excalidraw Diagrams

Generate Excalidraw diagrams via the `export_to_excalidraw` MCP tool on the `user-MCP_DOCKER` server and return a shareable URL.

## Workflow

1. **Identify diagram need** -- Determine the diagram type (architecture, sequence, ER, deployment, state machine, flowchart) from context.
2. **Read the JSON format reference** at `references/excalidraw-json-format.md` for element schemas and diagram-type layout patterns.
3. **Construct the Excalidraw JSON** following the structure and patterns from the reference.
4. **Export via MCP** -- Call `export_to_excalidraw` on the `user-MCP_DOCKER` server with the serialized JSON string.
5. **Present the URL** to the user with a brief description of what the diagram shows.

## MCP Tool Call

```
Server:   user-MCP_DOCKER
Tool:     export_to_excalidraw
Argument: { "json": "<serialized Excalidraw JSON string>" }
```

The `json` value must be a **string** (not an object). Serialize the full Excalidraw JSON with `JSON.stringify()` or equivalent before passing.

## Default Color Palette

Apply these colors by element role. Users may override any color -- adapt when requested.

| Role | Color | Hex |
|---|---|---|
| Primary service / main component | Deep blue | `#1E6091` |
| Secondary service | Medium blue | `#1A759F` |
| Tertiary / supporting service | Teal blue | `#168AAD` |
| API gateway / entry point | Dark teal | `#184E77` |
| Database / data store | Teal green | `#34A0A4` |
| Queue / messaging | Sea green | `#52B69A` |
| Cache / in-memory store | Green | `#76C893` |
| Success path / healthy flow | Light green | `#99D98C` |
| External system / third party | Soft green | `#B5E48C` |
| Highlight / accent / warning | Yellow-green | `#D9ED92` |

### Color Assignment Rules

- **Stroke color**: Use darker tones (`#184E77`, `#1E6091`, `#1A759F`) for strokes.
- **Background fill**: Use lighter tones (`#D9ED92`, `#B5E48C`, `#99D98C`) for fills.
- **Arrows**: Use `#1E6091` stroke, no fill.
- **Text**: Use `#184E77` for standalone labels; bound text inherits shape stroke.
- **Contrast**: Pair dark fills with `#ffffff` stroke text when needed.

## Diagram Construction Rules

- Set `roughness: 0` for clean, professional diagrams. Use `1` for a hand-drawn style if the user prefers a sketch look.
- Set `fillStyle: "solid"` as default. Use `"hachure"` for a hand-drawn aesthetic.
- Use `fontFamily: 2` (Helvetica) for clean diagrams, `1` (Virgil) for sketch style.
- Always bind labels inside shapes using `containerId` / `boundElements` pairing.
- Always bind arrows to shapes using `startBinding` / `endBinding` and register them in the shape's `boundElements`.
- Generate unique IDs (8-12 alphanumeric chars) and unique `seed` values per element.
- Space elements on a grid: ~250px horizontal gaps, ~150px vertical gaps.
- Add a title text element at the top of the diagram (fontSize 28, bold style implied by larger size).

## Proactive Triggering

Offer to generate a diagram when the conversation involves:
- System design or architecture discussions
- Service-to-service communication patterns
- Data flow or pipeline explanations
- Infrastructure or deployment topology
- State transitions or workflow descriptions
- Database schema relationships
- Any technical explanation that would benefit from a visual

Phrase the offer naturally: *"I can generate an Excalidraw diagram for this architecture -- would you like me to?"*

When the user accepts (or when creating a diagram is the explicit task), proceed with the workflow above.
