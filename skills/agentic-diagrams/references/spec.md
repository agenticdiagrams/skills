# Agentic YAML Specification v0.1

A YAML format for describing agentic system diagrams as human-readable text.

File extension: `.agentic.yaml` or `.agentic.yml`

## Writer release

Write the full schema release targeted by the writer, for example `agentic: '0.1.11'`. Quote it as a string. A new export declares the release used for that export. It does not establish when the original diagram was created.

The 0.1 family accepts `0.1` (legacy, patch unknown) and `0.1.N` with a nonnegative decimal patch and no leading zeros. Validate content against the installed schema. The header does not select a historical validator, fetch code or guarantee support for newer fields. Readers that require exactly `0.1` need an update.

## Minimum valid document

```yaml
agentic: '0.1.11'
```

An empty diagram. Name defaults to `"Untitled"`, no nodes, no edges.

A practical minimum:

```yaml
agentic: '0.1.11'
nodes:
  my-agent:
    type: agent
```

Label defaults to the node id. Edge type defaults to `request`.

## Defaults

| Property           | Default      | Notes                               |
| ------------------ | ------------ | ----------------------------------- |
| `diagram.name`     | `"Untitled"` | Name of the diagram                 |
| Node `label`       | node id      | `my-agent` → displays as "my-agent" |
| Edge `type`        | `request`    | Most common in agent diagrams       |
| Step `type`        | `call`       | Most common in flows                |
| `layout.direction` | `TB`         | Top to bottom                       |

## Top-level structure

| Key            | Type   | Required | Description                          |
| -------------- | ------ | -------- | ------------------------------------ |
| `agentic`      | string | yes      | Writer release, or legacy `"0.1"`    |
| `diagram`      | object | no       | Diagram metadata                     |
| `nodes`        | map    | no       | Node definitions (id → node)         |
| `edges`        | array  | no       | Connections between nodes            |
| `scenarios`    | map    | no       | Flow definitions (id → scenario)     |
| `extensions`   | map    | no       | Namespaced portable data (see below) |
| `layout`       | object | no       | Visual/rendering hints               |
| `views`        | map    | no       | Named projections of the model       |
| `layers`       | map    | no       | Named presentation memberships       |
| `architecture` | map    | no       | C4 roles and drill-down targets      |
| `tags`         | map    | no       | Exact, case-sensitive tags per node  |

## Model views

The implicit All view presents the model with its base layout. Each saved view has a stable key, a display `name` and an explicit `nodes` list. Start with `nodes: []` for a tag-driven view. The reserved view key `all` refers to the implicit view in the application.

```yaml
tags:
  writer: [worker]
  planner: [worker]
views:
  engineering:
    name: Engineering
    nodes: [web-search, workers-zone]
    include_tags: [worker]
    exclude_nodes: [planner]
    exclude_edges: [search-unused]
    positions:
      writer: [320, 140]
    edge_bends:
      search: null
    collapsed:
      workers-zone: false
    visible_layers: [platform]
```

- Start with the explicit nodes and add nodes that match any value in `include_tags`. A tag filter can match future additions. Explicit `exclude_nodes` wins over both inclusion methods.
- Omit `edges` to induce connections between visible nodes. A supplied `edges` list limits connections to those IDs, and `edges: []` shows none. `exclude_edges` removes individual connections in either mode. Every visible connection needs both endpoints.
- Sparse `positions` use the same `[x, y]` coordinates as `layout.positions`. A missing override inherits the base value. `collapsed` maps node IDs to booleans, including `false` to override a collapsed default. `edge_bends` maps edge IDs to orthogonal routing overrides, with `null` restoring automatic routing.
- Each non-null bend override has `source` and `target` handles and 1–24 `guides`. A handle is `n`, `e`, `s`, `w`, `auto`, `{ side, offset }` with an offset in [0, 1], or `{ x, y }`. Each guide is `{ axis, offset }` with alternating `x` and `y` axes. Guide offsets and optional `entry` and `exit` offsets range from −1,000,000 to 1,000,000.
- Overrides may refer to model items currently hidden by the view. They apply when the item is visible. Keep personal camera position and navigation history in the client.

## Layers

Each layer has a stable key and a display `name`. Optional `nodes` and `edges` lists assign any number of layers to the same model item, including zone nodes. `locked: true` protects items with a visible membership in that layer. Node and edge memberships are independent, and unassigned items belong to the base. Deleting a layer preserves the model items.

```yaml
layers:
  platform:
    name: Platform
    nodes: [worker, workers-zone, web-search]
    edges: [search]
  security:
    name: Security
    nodes: [web-search, review]
    locked: true
```

The view's `visible_layers` saves its default layer selection. Omit it for all layers, or use an empty list for the unassigned base. A model item assigned to several layers is visible when any of its layers is enabled, subject to the view scope and, for an edge, its endpoints. Keep temporary toggles in the client until the user saves a new view default.

## Architecture

The `architecture` map adds a C4 role to an existing node, independent of the node's type or its canvas grouping. Roles are `person`, `system`, `container` and `component`. A node may reference one `parent` that also has a role, and parent chains must be acyclic. Choose at most one drill-down field per node. Use `detail_view` for an authored view or `source_url` for an absolute, credential-free HTTP(S) URI. Percent-encode literal brackets in the path, query or fragment and literal hash characters inside the fragment. Prefer source links pinned to a revision. Existing `linked_diagram` navigation has its own field.

```yaml
architecture:
  assistant:
    role: system
  worker:
    role: container
    parent: assistant
    detail_view: engineering
  writer:
    role: component
    parent: worker
    source_url: https://github.com/example/research/blob/c4da79e/writer.ts
```

### Validation and limits

The package validator checks that references resolve to model nodes, explicit edge IDs (including inline edges), saved views or layers as appropriate. References use stable IDs of at most 256 UTF-8 bytes. The names `constructor` and `prototype` are reserved in addition to the stable ID restrictions. List entries are unique within each list. Within these four model sections, an own optional field set to `undefined` is treated as omitted. Map entries and array items require actual values.

A document can define up to 64 views and 64 layers, with up to 2,000 entries in node reference lists or node-keyed maps and 4,000 in edge reference lists or edge-keyed maps. Display names are nonblank and at most 128 characters. Each tag list has at most 32 nonblank tags of up to 64 characters. Source URLs are limited to 2,048 characters. When model sections are present, the validator supports a graph of up to 10,000 nodes and 20,000 edges and checks a shared budget of 20,000 entries across the four sections. The budget counts each property or list item read by section validation, including repeated aliases.

## Portable extensions

In programmatic inputs, omit `extensions` when absent. An explicit `extensions: undefined` is invalid at every supported scope.

The optional `extensions` map may appear at the document root, on a node (including a component), on either form of edge, or on a scenario. Each key has at least two dot-separated labels in lower-case reverse-domain notation, such as `com.example.governance`. Labels use ASCII letters, digits and interior hyphens and are at most 63 characters each.

```yaml
agentic: '0.1.11'
extensions:
  com.example.governance:
    review:
      required: true
      teams: [security, platform]
  org.example.future: [draft, 3, null]
```

Values are JSON data: null, booleans, finite numbers, strings, arrays and objects. Object keys named `__proto__`, `constructor` or `prototype` are forbidden at any depth. Treat unknown namespaces as opaque data and preserve them during unrelated edits. Standard properties, scalar node metadata and edge presentation hints keep their existing meaning. Keep private source bindings outside this portable format. Omit extension data by default when generating AI context, public previews or diagnostics.

Each map permits up to 32 namespaces. Each nested array or object permits up to 64 entries, and every key is limited to 128 UTF-8 bytes. Each namespace value starts at depth zero and its descendants can reach depth eight. The compact JSON encoding of each map is limited to 16 KiB, with a combined limit of 64 KiB across all maps in one document. The package validator enforces these limits on parsed data, including repeated references to the same value.

## Diagram

```yaml
agentic: '0.1.11'
diagram:
  name: My Diagram
  description: Optional description
  type: system # system | component
  active_scenario: flow-1 # default scenario to display
  parent_diagram: parent-id # parent diagram (drill-down hierarchy)
  created: '2026-03-10T21:24:34.728Z'
  updated: '2026-04-10T12:00:00.000Z'
```

All fields are optional. `name` defaults to `"Untitled"`.

`parent_diagram` identifies the parent diagram when this file represents a drilled-down sub-system.

## Nodes

Nodes are a map of **id → definition**. The id is a stable, human-readable identifier used to reference the node in edges and scenarios. When `label` is omitted, the id is used as the display name.

```yaml
nodes:
  orchestrator:
    type: agent
    is_looping: true

  pantry-server:
    type: tool
    sub_type: mcp
```

### Common properties

| Property         | Type   | Required | Description                            |
| ---------------- | ------ | -------- | -------------------------------------- |
| `type`           | string | yes      | Node type (see list below)             |
| `label`          | string | no       | Display name (defaults to node id)     |
| `sub_title`      | string | no       | Secondary display text below label     |
| `badge`          | string | no       | Short tag shown on the node (`NEW`)    |
| `description`    | string | no       | Longer description text                |
| `sub_type`       | string | no       | Type-specific variant                  |
| `url`            | string | no       | External link                          |
| `group`          | string | no       | Parent group node id                   |
| `linked_diagram` | string | no       | Drill-down target (diagram id or path) |
| `metadata`       | object | no       | Freeform extra properties (see below)  |
| `edges`          | array  | no       | Inline edge definitions (see below)    |

### Type-specific properties

These properties are meaningful for specific node types but accepted on any node.

| Property           | Type    | Relevant types           | Description                                                            |
| ------------------ | ------- | ------------------------ | ---------------------------------------------------------------------- |
| `is_looping`       | boolean | agent                    | Runs in a loop                                                         |
| `auth`             | string  | agent, backend           | Auth mechanism (OAuth, JWT, etc)                                       |
| `auth_detail`      | string  | agent, backend           | Auth subtitle/detail                                                   |
| `provider`         | string  | model, project, usage    | Model, cloud or API provider                                           |
| `model`            | string  | agent, model             | Model identifier (e.g. `claude-sonnet-4-6`)                            |
| `content`          | string  | prompt, note, text_label | Text content                                                           |
| `example_response` | string  | agent                    | Example agent response                                                 |
| `input_schema`     | string  | tool                     | Input schema, usually JSON Schema serialised as a string               |
| `output_schema`    | string  | tool                     | Output schema, usually JSON Schema serialised as a string              |
| `ttl`              | string  | memory                   | Retention lifetime (e.g. `session`, `24h`, `permanent`, or freeform)   |
| `scope`            | string  | memory                   | Audience scope (e.g. `per-user`, `per-session`, `global`, or freeform) |

#### Memory node retention fields

`ttl` and `scope` describe data lifecycle for memory nodes, aiding security and compliance reviews.

```yaml
nodes:
  session-cache:
    type: memory
    sub_type: vector
    ttl: 24h
    scope: per-user

  shared-knowledge:
    type: memory
    sub_type: sql
    ttl: permanent
    scope: global

  temp-context:
    type: memory
    ttl: session # cleared when the session ends
    scope: per-session
```

Preset `ttl` values: `session`, `24h`, `permanent`. Any freeform string (e.g. `7d`, `30m`, `1y`) is also valid.

Preset `scope` values: `per-user`, `per-session`, `global`. Any freeform string (e.g. `per-team`, `per-org`) is also valid.

### Node metadata

`metadata` holds properties the spec does not model, such as an extra typed field or an editor hint, so a diagram can round-trip through a file without losing them. Keys are freeform; values must be strings, numbers or booleans.

```yaml
nodes:
  billing-api:
    type: tool
    sub_type: api
    metadata:
      region: eu-west-1
      rate_limit: 100
      deprecated: false
```

Prefer a first-class property when one exists (`model`, not `metadata.model`). Readers should keep metadata they don't understand rather than drop it.

### Node types

Core types for agentic systems:

| Type             | Description                    | Common sub_types                                           |
| ---------------- | ------------------------------ | ---------------------------------------------------------- |
| `agent`          | AI agent or orchestrator       | —                                                          |
| `tool`           | External tool / integration    | `mcp`, `custom`, `api`, `function`                         |
| `model`          | LLM or embedding model         | `llm`, `embedding`, `vision`, `custom`                     |
| `memory`         | Persistent memory store        | `vector`, `sql`, `file`                                    |
| `knowledge_base` | Knowledge / RAG source         | `documents`, `embeddings`, `web_search`, `structured_data` |
| `prompt`         | Prompt definition              | `system`, `user`, `few_shot`, `template`                   |
| `guardrail`      | Safety filter / policy         | `output_filter`, `input_filter`, `policy`                  |
| `human`          | Human actor / approval point   | —                                                          |
| `trigger`        | Event trigger / webhook        | —                                                          |
| `router`         | Message / request router       | —                                                          |
| `gateway`        | API gateway / message broker   | —                                                          |
| `skill`          | Agent skill / capability       | —                                                          |
| `aggregator`     | Data aggregator / collector    | —                                                          |
| `observability`  | Monitoring / logging / tracing | —                                                          |
| `channel`        | Communication channel          | `web`, `email`, `mobile`, `chat`, `app`                    |

Infrastructure types:

| Type                | Description                                       | Common sub_types               |
| ------------------- | ------------------------------------------------- | ------------------------------ |
| `cloud_project`     | Cloud resource and access boundary                | —                              |
| `api_usage_account` | Account against which API consumption is recorded | `prepaid`, `metered`, `hybrid` |

Use `provider` for the cloud or API vendor and `label` for a public-safe alias. A project can span regions and several projects can share a billing account. Use separate nodes for a service endpoint, its usage account and any recurring subscription. Link them with edges only where the relationship is known. Omit unknown fields, credentials and account numbers.

```yaml
agentic: '0.1.11'
nodes:
  sandbox:
    type: cloud_project
    label: Sandbox
    provider: Example Cloud
    metadata: { infraEnvironment: dev }
  usage:
    type: api_usage_account
    label: Team API
    provider: Example API
    sub_type: metered
edges:
  - { from: sandbox, to: usage, type: data, label: Records API usage }
```

Structural types:

| Type          | Description                 | Common sub_types                            |
| ------------- | --------------------------- | ------------------------------------------- |
| `system`      | System with drill-down      | —                                           |
| `component`   | Software component          | —                                           |
| `backend`     | Backend service / datastore | —                                           |
| `group`       | Visual grouping container   | `zone`, `team`, `vpc`, `boundary`, `custom` |
| `user`        | User / customer entity      | —                                           |
| `output`      | System output / response    | —                                           |
| `environment` | Deployment environment      | —                                           |
| `generic`     | Untyped node                | —                                           |

Visual types (typically generated by the editor, not hand-written):

| Type         | Description              |
| ------------ | ------------------------ |
| `note`       | Freeform comment         |
| `text_label` | Simple text label        |
| `block`      | Visual block / container |
| `image`      | Image display            |
| `divider`    | Visual divider line      |
| `waypoint`   | Invisible routing point  |

## Edges

Edges can be defined in two ways that are equivalent and can be mixed freely. Edge `type` defaults to `request` when omitted.

### Inline edges (on nodes)

Edges defined directly on a node infer `from` as that node. This co-locates a node's connections with its definition:

```yaml
nodes:
  orchestrator:
    type: agent
    edges:
      - to: inventory-agent
        label: Check stock
      - to: recipe-agent
      - to: streaming-service
        type: streaming
        animated: true
```

### Top-level edges

Edges in the top-level `edges` array specify both `from` and `to` explicitly. Useful for responses or when you prefer a flat structure:

```yaml
edges:
  - from: inventory-agent
    to: orchestrator
    type: response
```

Both forms produce identical results. On import, inline edges are merged with top-level edges. On export, the editor may use either form.

### Edge properties

| Property        | Type    | Required       | Default   | Description                                 |
| --------------- | ------- | -------------- | --------- | ------------------------------------------- |
| `id`            | string  | no             | —         | Stable connection ID                        |
| `from`          | string  | top-level only | —         | Source node id (inferred when inline)       |
| `to`            | string  | yes            | —         | Target node id                              |
| `type`          | string  | no             | `request` | Edge type (see below)                       |
| `label`         | string  | no             | —         | Edge label                                  |
| `animated`      | boolean | no             | `false`   | Show animated flow on connection            |
| `arrows`        | string  | no             | `end`     | Arrowheads: `none`, `start`, `end`, `both`  |
| `path`          | string  | no             | `bezier`  | Path rendering hint                         |
| `source_handle` | string  | no             | —         | Connection point on source node (see below) |
| `target_handle` | string  | no             | —         | Connection point on target node (see below) |
| `metadata`      | object  | no             | —         | Presentation hints for the edge (see below) |

### Connection identities

A connection can have an optional `id`. Connection IDs are unique across the
whole diagram, including inline and top-level edges. Preserve an ID when
editing the label, type or position of its connection. Parallel edges can have
the same endpoints and label and use different IDs.

Connection and step IDs are strings with at least one non-whitespace
character and a maximum of 256 UTF-8 bytes. They cannot contain a slash,
C0 or C1 control characters, or an unpaired UTF-16 surrogate. The values
`.`, `..`, and names enclosed in double underscores such as `__name__`
are reserved. IDs are compared as written, including case and spaces.

Documents that omit IDs remain valid. An editor can assign IDs when it
imports a document and include them in a later save or export. An older
editor may display the endpoints of a message while losing its connection
identity on export. An older, strict 0.1 validator can reject the added fields.

### Edge metadata

`metadata` carries freeform presentation hints set by the editor. Known keys are typed; unknown keys are allowed so the editor can stash additional cosmetics without a schema change.

| Key         | Type   | Description                                                                                              |
| ----------- | ------ | -------------------------------------------------------------------------------------------------------- |
| `label_pos` | number | Label position along the edge as a fraction of its length (0 = source end, 1 = target end). Default 0.5. |

```yaml
edges:
  - from: gw
    to: plan
    type: data
    label: issue
    metadata:
      label_pos: 0.72 # slide the label 72 % along the edge
```

### Edge types

| Type        | Meaning                                   |
| ----------- | ----------------------------------------- |
| `request`   | Synchronous request (default)             |
| `response`  | Response to a request                     |
| `async`     | Asynchronous message                      |
| `streaming` | Streaming data flow                       |
| `event`     | Event-driven trigger                      |
| `error`     | Error / exception path                    |
| `default`   | Generic untyped connection                |
| `data`      | Data flowing between nodes                |
| `control`   | Control / orchestration signal            |
| `stream`    | Streaming data flow (same as `streaming`) |
| `tool`      | Tool call                                 |

`data`, `control`, `stream` and `tool` are the connection kinds used by the current Agentic Diagrams editor, which writes them on export. Both sets are valid in any file.

### Path types

| Value           | Description              |
| --------------- | ------------------------ |
| `bezier`        | Curved line (default)    |
| `straight`      | Straight line            |
| `step`          | Right-angle steps        |
| `smooth_step`   | Smooth right-angle steps |
| `simple_bezier` | Simple bezier curve      |

### Handle positions

`source_handle` and `target_handle` accept two forms:

**Plain side name** — connects at the centre of that side (default behavior):

```yaml
source_handle: bottom
target_handle: top
```

**Slot form** — places the anchor at a whole-number percentage (0–100) along the side, measured from the left of a horizontal side or the top of a vertical one:

```yaml
source_handle: bottom-20 # 20 % from the left edge of the bottom side
target_handle: top-80-t # 80 % from the left edge of the top side (-t marks a target slot)
```

The `-t` suffix distinguishes target slots from source slots when both are present on the same side. It is added automatically by the editor on export and must be preserved when hand-editing. The classic editor only has anchors every 10 % (10–90) and snaps other values to the nearest one; the current editor places the anchor exactly.

When handles are omitted, the renderer chooses the connection points from the two nodes' positions, guided by `direction` (for example `bottom`/`top` for TB, `right`/`left` for LR).

## Scenarios

Scenarios define flow sequences that can be played back step-by-step. Step `type` defaults to `call` when omitted.

```yaml
scenarios:
  dinner-prep:
    name: Dinner Preparation
    steps:
      - from: chef
        to: orchestrator
        label: What can we cook?
        payload: '{"request": "dinner suggestions"}'

      - from: orchestrator
        to: inventory-agent
        label: Check ingredients
```

### Scenario properties

| Property      | Type   | Required | Description          |
| ------------- | ------ | -------- | -------------------- |
| `name`        | string | yes      | Display name         |
| `description` | string | no       | Scenario description |
| `steps`       | array  | no       | Ordered flow steps   |

### Step properties

| Property   | Type   | Required | Default | Description                                            |
| ---------- | ------ | -------- | ------- | ------------------------------------------------------ |
| `id`       | string | no       | —       | Stable step ID, unique within its scenario             |
| `edge`     | string | no       | —       | Connection ID used by this message step                |
| `from`     | string | yes\*    | —       | Source node id                                         |
| `to`       | string | yes\*    | —       | Target node id                                         |
| `nodes`    | array  | yes\*    | —       | Node ids highlighted together (see below)              |
| `type`     | string | no       | `call`  | Step type: `call`, `return`, `async`, `event`, `error` |
| `label`    | string | no       | —       | Short label shown during playback                      |
| `payload`  | string | no       | —       | Detail data shown in panel                             |
| `duration` | number | no       | —       | Custom playback duration (ms)                          |
| `fragment` | object | no       | —       | Sequence diagram fragment                              |
| `note`     | object | no       | —       | Sequence diagram note                                  |

\*A step is either a message between two nodes (`from` and `to`) or a set of nodes highlighted together (`nodes`), never both. Use `nodes` for a step that involves one node, or more than two:

```yaml
steps:
  - nodes: [chef] # one node: the chef starts the flow
    label: Plan the menu
  - from: chef
    to: orchestrator
    label: What can we cook?
  - nodes: [orchestrator, inventory-agent, recipe-agent] # a fan-out, all at once
    label: Check stock and recipes in parallel
```

`nodes` must list at least one id, with no duplicates.

A message step can use `edge` to identify a connection explicitly. The named
connection must exist and its directed endpoints must agree with the step's
`from` and `to`. A highlight step cannot carry `edge`. Multiple steps can
reference the same connection, each with its own step identity. Step order
comes from the sequence. When a legacy step has two matching connections, its
endpoints alone cannot identify which one it refers to.

```yaml
edges:
  - { id: first_request, from: orchestrator, to: inventory-agent, label: Check stock }
  - { id: retry, from: orchestrator, to: inventory-agent, label: Check stock }
scenarios:
  recovery:
    name: Retry a request
    steps:
      - { id: attempt_1, edge: first_request, from: orchestrator, to: inventory-agent }
      - { id: attempt_2, edge: retry, from: orchestrator, to: inventory-agent }
      - { id: attempt_3, edge: retry, from: orchestrator, to: inventory-agent }
```

The package validator checks ID uniqueness, reference existence and endpoint
agreement, and reports errors with JSON Pointer field paths. The standalone
JSON Schema checks the field shapes and leaves cross-reference checks and the
exact UTF-8 byte limit and lone surrogate rejection to the package validator.

### Fragment

Fragments model sequence diagram constructs (alt/opt/loop/par).

```yaml
- from: orchestrator
  to: inventory-agent
  label: Check stock
  fragment:
    type: loop
    label: 'Retry up to 3 times'
    position: start

- from: inventory-agent
  to: orchestrator
  type: return
  label: Stock levels
  fragment:
    type: loop
    position: end
```

| Property   | Type   | Required | Values                      |
| ---------- | ------ | -------- | --------------------------- |
| `type`     | string | yes      | `alt`, `opt`, `loop`, `par` |
| `label`    | string | no       | Condition or description    |
| `position` | string | yes      | `start`, `else`, `end`      |

### Note

Notes attach to steps for sequence diagram annotations.

```yaml
- from: orchestrator
  to: model
  label: Generate response
  note:
    text: 'Uses GPT-4 with temperature=0.7'
    position: right
```

| Property   | Type   | Required | Values                  |
| ---------- | ------ | -------- | ----------------------- |
| `text`     | string | yes      | Note content            |
| `position` | string | yes      | `left`, `right`, `over` |

## Layout

The layout section contains visual rendering hints. It is optional and typically generated by the editor. Hand-written files can omit it entirely — the editor will auto-layout using `direction` (default `TB`).

When `positions` are provided, they take precedence over auto-layout.

```yaml
layout:
  direction: LR
  viewport: [418.5, -19, 2]
  positions:
    orchestrator: [350, 0]
    inventory-agent: [100, 200]
  sizes:
    orchestrator: [240, 117]
    inventory-agent: [320] # width only: height follows the content
  node_styles:
    orchestrator:
      borderless: true
      icon_url: 'https://example.com/icon.png'
      icon_layout: left
```

### Layout properties

| Property      | Type   | Default | Description                                                           |
| ------------- | ------ | ------- | --------------------------------------------------------------------- |
| `direction`   | string | `TB`    | Auto-layout flow: `TB`, `LR`, `BT`, `RL`                              |
| `viewport`    | array  | —       | `[x, y, zoom]` — initial camera position                              |
| `positions`   | map    | —       | Node id → `[x, y]` coordinates                                        |
| `sizes`       | map    | —       | Node id → `[width, height]`, or `[width]` when height follows content |
| `node_styles` | map    | —       | Node id → visual style overrides (see below)                          |

### Direction values

| Value | Meaning                 |
| ----- | ----------------------- |
| `TB`  | Top to bottom (default) |
| `LR`  | Left to right           |
| `BT`  | Bottom to top           |
| `RL`  | Right to left           |

### Node style properties

| Property      | Type    | Description                                     |
| ------------- | ------- | ----------------------------------------------- |
| `borderless`  | boolean | Hide node border                                |
| `icon_url`    | string  | Custom icon URL                                 |
| `icon_layout` | string  | Icon position: `left`, `right`, `top`, `bottom` |
| `image_url`   | string  | Background image (image nodes)                  |

## Design decisions

**Smart defaults** — Edge type defaults to `request` (most common in agent diagrams), step type to `call`, label to the node id, direction to `TB`. A file with just `agentic: "0.1"` is valid.

**Node IDs as map keys** — Avoids repeating `id:` on every node. IDs must be unique, URL-safe strings. When importing, the key becomes the node's internal ID.

**`sub_type` not `tool_type`/`memory_type`/etc.** — One universal field instead of 15 type-specific fields. The node's `type` already provides context for what `sub_type` means.

**`from`/`to` not `source`/`target`** — Consistent between edges and scenario steps. More readable.

**Edges as an array** — An optional ID identifies a connection for references while the array keeps inline and top-level connections concise.

**Inline or top-level edges** — Edges can be defined on the node (`edges:` array, `from` inferred) or in the top-level `edges:` array (explicit `from`/`to`). Both forms produce identical results and can be mixed. Inline form is more terse and co-locates connections with the node; top-level form is better for responses and cross-cutting edges.

**Layout is optional** — The core spec (nodes, edges, scenarios) fully describes the diagram's meaning. Layout can be omitted when hand-writing and the editor will auto-arrange using `direction`.

## Type name mapping

Node types that differ between YAML and internal representation:

| YAML spec           | Internal (editor) |
| ------------------- | ----------------- |
| `knowledge_base`    | `knowledgeBase`   |
| `cloud_project`     | `cloudProject`    |
| `api_usage_account` | `apiUsageAccount` |
| `text_label`        | `textLabel`       |

All other types are identical in both formats.

Property name mapping:

| YAML spec          | Internal (editor)                               |
| ------------------ | ----------------------------------------------- |
| `diagram`          | (top-level metadata)                            |
| `sub_type`         | `toolType`, `memoryType`, etc. (type-dependent) |
| `sub_title`        | `subTitle`                                      |
| `is_looping`       | `isLooping`                                     |
| `auth`             | `authType`                                      |
| `auth_detail`      | `authSubTitle`                                  |
| `provider`         | `modelProvider`                                 |
| `example_response` | `exampleResponse`                               |
| `input_schema`     | `inputSchema`                                   |
| `output_schema`    | `outputSchema`                                  |
| `metadata`         | other node properties, key for key              |
| `linked_diagram`   | `linkedDiagramId`                               |
| `ttl`              | `memoryTtl`                                     |
| `scope`            | `memoryScope`                                   |
| `group`            | `parentId` (on Node)                            |
| `parent_diagram`   | `parentId` (on Diagram)                         |
| `from` / `to`      | `source` / `target` (edges)                     |
| `path`             | `data.pathType` (edges)                         |

Edge type bidirectional mapping:

| YAML        | Internal  | Notes                                                 |
| ----------- | --------- | ----------------------------------------------------- |
| _(omitted)_ | `request` | YAML omitted → imports as `request`                   |
| `default`   | `default` | Distinct style (grey/no arrow), preserved on export   |
| `request`   | `request` | Same on both sides                                    |
| `data`      | `data`    | Same on both sides (also `control`, `stream`, `tool`) |

Path type bidirectional mapping:

| YAML            | Internal                                    |
| --------------- | ------------------------------------------- |
| `smooth_step`   | `smoothStep`                                |
| `simple_bezier` | `simpleBezier`                              |
| `bezier`        | `bezier`                                    |
| `straight`      | `straight`                                  |
| `step`          | `step` (`orthogonal` in the current editor) |
