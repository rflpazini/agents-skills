# Excalidraw JSON Format Reference

## Top-level Structure

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [],
  "appState": {
    "viewBackgroundColor": "#ffffff"
  }
}
```

## Common Element Properties

Every element requires these fields:

```json
{
  "id": "unique-string",
  "type": "rectangle",
  "x": 100,
  "y": 200,
  "width": 200,
  "height": 100,
  "angle": 0,
  "strokeColor": "#1e6091",
  "backgroundColor": "#b5e48c",
  "fillStyle": "solid",
  "strokeWidth": 2,
  "strokeStyle": "solid",
  "roughness": 1,
  "opacity": 100,
  "groupIds": [],
  "frameId": null,
  "roundness": { "type": 3 },
  "seed": 12345,
  "version": 1,
  "versionNonce": 1,
  "isDeleted": false,
  "boundElements": null,
  "updated": 1700000000000,
  "link": null,
  "locked": false
}
```

### Field Details

| Field | Values | Notes |
|---|---|---|
| `type` | `rectangle`, `ellipse`, `diamond`, `line`, `arrow`, `text`, `freedraw`, `frame` | |
| `fillStyle` | `solid`, `hachure`, `cross-hatch` | |
| `strokeWidth` | `1` (thin), `2` (normal), `4` (thick) | |
| `strokeStyle` | `solid`, `dashed`, `dotted` | |
| `roughness` | `0` (architect), `1` (artist), `2` (cartoonist) | 0 = clean lines |
| `roundness` | `null` or `{ "type": 3 }` | type 3 = adaptive radius |
| `seed` | random integer | Generate unique per element |

## Text Elements

```json
{
  "type": "text",
  "text": "Service A",
  "fontSize": 20,
  "fontFamily": 1,
  "textAlign": "center",
  "verticalAlign": "middle",
  "containerId": null,
  "originalText": "Service A",
  "autoResize": true,
  "lineHeight": 1.25
}
```

| `fontFamily` | Font |
|---|---|
| `1` | Virgil (hand-drawn) |
| `2` | Helvetica |
| `3` | Cascadia (monospace) |

### Binding Text Inside a Shape

1. Create the shape with `boundElements` referencing the text:
   ```json
   { "id": "rect-1", "type": "rectangle", "boundElements": [{ "id": "text-1", "type": "text" }] }
   ```
2. Create the text with `containerId` referencing the shape:
   ```json
   { "id": "text-1", "type": "text", "containerId": "rect-1", "verticalAlign": "middle", "textAlign": "center", "x": <same as rect>, "y": <same as rect>, "width": <same as rect>, "height": <same as rect> }
   ```

## Arrow Elements

```json
{
  "type": "arrow",
  "points": [[0, 0], [300, 0]],
  "lastCommittedPoint": null,
  "startBinding": {
    "elementId": "source-id",
    "focus": 0,
    "gap": 5,
    "fixedPoint": null
  },
  "endBinding": {
    "elementId": "target-id",
    "focus": 0,
    "gap": 5,
    "fixedPoint": null
  },
  "startArrowhead": null,
  "endArrowhead": "arrow"
}
```

- `points`: Array of `[dx, dy]` offsets relative to the arrow's `x`, `y`.
- `startBinding`/`endBinding`: Connect arrow to shapes. The bound shapes must list the arrow in `boundElements`:
  ```json
  { "id": "source-id", "boundElements": [{ "id": "arrow-id", "type": "arrow" }] }
  ```
- `focus`: `-1` to `1`, controls which side of the element the arrow attaches to (0 = center).
- `gap`: Pixels between arrowhead and shape edge.
- Arrowhead values: `"arrow"`, `"bar"`, `"dot"`, `"triangle"`, `null`.

## Line Elements

Same as arrow but `type: "line"` and typically `startArrowhead: null`, `endArrowhead: null`.

## Grouping

Assign the same group ID string to all elements' `groupIds` array:

```json
{ "id": "el-1", "groupIds": ["group-abc"] }
{ "id": "el-2", "groupIds": ["group-abc"] }
```

Nested groups: `"groupIds": ["inner-group", "outer-group"]`.

## ID Generation

Generate unique IDs using short alphanumeric strings (8-12 chars). Example: `"aB3xK9mQ"`. Each element and group needs a unique ID. Use a different `seed` (random integer) for each element.

## Layout Tips

- Standard spacing between shapes: 150-250px gap.
- Typical shape sizes: 180x80 for service boxes, 120x60 for small components.
- Place shapes on a grid for alignment: x increments of 250, y increments of 150.
- Arrow `points` are relative offsets: `[[0,0], [250, 0]]` draws a horizontal arrow 250px wide.
- For vertical arrows: `[[0,0], [0, 150]]`.
- For L-shaped arrows: `[[0,0], [200, 0], [200, 150]]`.

## Diagram Type Patterns

### Architecture Diagram

- Services/microservices: `rectangle` with `roundness: { "type": 3 }`, filled background.
- Databases: `ellipse` (or a group of ellipse + rectangle to suggest a cylinder).
- Queues/messaging: `rectangle` with `dashed` stroke.
- External systems: `rectangle` with `dotted` stroke.
- Connections: `arrow` with label text bound or placed alongside.
- Group related services by using `frameId` or visual grouping with spacing.

### Sequence Diagram

- Participants: `rectangle` at top, with a vertical `line` (lifeline) extending below.
- Messages: horizontal `arrow` between lifelines, with text label above.
- Activation bars: narrow `rectangle` overlaid on lifeline.
- Return messages: `arrow` with `dashed` stroke style.
- Layout: participants spaced 250px apart horizontally, messages spaced 80px vertically.

### Entity-Relationship Diagram

- Entities: `rectangle` with entity name as bound text.
- Attributes: smaller `ellipse` connected to entity with `line`.
- Relationships: `diamond` with relationship label as bound text.
- Cardinality: text labels near the connection points (`1`, `N`, `*`).

### Deployment Diagram

- Servers/hosts: large `rectangle` (container) with label.
- Services: smaller `rectangle` inside the host container, use `frameId` or grouping.
- Networks/connections: `arrow` or `line` with dashed style for network boundaries.
- Cloud boundaries: large `rectangle` with `dashed` stroke, light background.

### State Machine Diagram

- States: `rectangle` with `roundness: { "type": 3 }` and state name.
- Initial state: small filled `ellipse`.
- Final state: `ellipse` inside a larger `ellipse` (nested, group together).
- Transitions: `arrow` with event/condition text label alongside.
- Guard conditions: text in `[brackets]` on transition label.

### Flowchart

- Process steps: `rectangle`.
- Decisions: `diamond`.
- Start/end: `ellipse`.
- Connectors: `arrow`.
- Layout: top-to-bottom or left-to-right, 150px vertical spacing.
