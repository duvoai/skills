# `duvo api` — Low-level escape hatch

`duvo api <METHOD> <path>` makes an authenticated request to any
endpoint in the Duvo public API. It borrows `gh api`'s **flag roles** —
`-f` for a string field, `-F` for a typed one — but not its parsing
rules; see "Where this differs from `gh api`" below before copying a
`gh` invocation. Use it when:

- A new endpoint shipped before a dedicated `duvo` command landed.
- You need a body shape the high-level command doesn't expose.
- You're debugging — `duvo api` shows the raw API response with no
  formatting in the way.

High-level commands (`duvo agents create`, etc.) are sugar over this —
they share the same HTTP client, auth resolution, output pipeline, and
exit codes.

Use only documented public API routes. Put organization or team scope in the
documented path or parameters: global `--team` does not rewrite a raw API
path. A missing high-level command is not permission to invent an endpoint.

## Synopsis

```text
duvo api <METHOD> <path>
  [-f, --field <key=value> ...]
  [-F, --raw-field <key=value> ...]
  [--input <path|->]
  [--artifact-id <id>]
  [--json]
```

- `--artifact-id <id>` sends the request in a shared Pulse dashboard's
  context, so it uses that dashboard's data access. An automation's
  dashboard reads that automation's queues; any other team dashboard reads
  through the caller's own permissions. The backend still checks the
  caller, dashboard, source, and requested action.
- **The long aliases are the reverse of `gh api`'s.** Here `--field`
  is the string form and `--raw-field` the typed one; in `gh api` it is
  `--raw-field` for strings and `--field` for typed values. Only the
  short `-f` (string) / `-F` (typed) spellings match `gh` — prefer them,
  and don't carry a `gh` habit over to the long names. These are `duvo
api`'s own flags for building a request body; a high-level command's
  `--field` is unrelated (on `duvo cases list` it is a case filter over
  a typed queue's `json_data`).
- `METHOD` is one of `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`
  (case-insensitive — `get` works too).
- `path` is a public API path starting with `/v2/…`. Don't include the
  host; the CLI prepends `apiBaseUrl` from the active profile.
- `duvo api` sends `path` through **verbatim** — unlike the high-level
  commands, it does not resolve `--team` / `DUVO_TEAM_ID` / the profile
  default for you, so spell out whatever the endpoint's own path is.
  **Route shapes vary per resource; there is no rule to infer.** Some
  collections are team-scoped (`/v2/teams/<team_id>/agents`,
  `/v2/teams/<team_id>/sandboxes`) and others are flat (`/v2/artifacts`);
  some by-ID routes are flat
  (`/v2/agents/<id>`) and others stay team-scoped
  (`/v2/teams/<team_id>/invites/<id>`). Take the exact path from
  `GET /v2/documentation/json` — the raw OpenAPI document, since
  `/v2/documentation` itself serves the Swagger UI HTML. Do not guess paths
  from another resource or rely on files outside this skill.

## Where this differs from `gh api`

The flag roles match; the parsing does not. Don't assume a working `gh api`
command translates.

- **`@file` is parsed as JSON, not read as text.** `-F key=@path.json`
  inlines the file's **parsed JSON** at that key. `gh api` uses the file's
  contents as the field value, so `-F body=@notes.txt` works there and
  fails here with `File "notes.txt" is not valid JSON.` To send a file's
  text as a string field, read it yourself (`-f body="$(cat notes.txt)"`).
- **Decimals become numbers.** `-F` coerces anything matching
  `-?\d+(\.\d+)?`, so `-F ratio=0.5` sends the number `0.5`. `gh api`
  documents integer conversion only.
- **There is no `key[sub]=` nesting.** Only a **trailing** `key[]` is
  special-cased, and it builds an array — see "Array fields".
- **`-F` falls back to a string.** A value that is not `null`, `true`,
  `false`, a number or `@file` is sent as a plain string rather than
  rejected, so a typo in a typed value fails at the API, not at the flag.
- **`-F` wins over `-f` on a key collision, whatever the argument order.**
  The two flags are collected into separate lists, so the interleaved
  order you typed is gone by parse time. Don't set the same key twice.
- **Mixing `key=` and `key[]=` for one key is an error**, in either order,
  rather than silently overwriting.

## How fields become the request

- For **GET** and **HEAD**: every `-f` / `-F` field is appended to the
  **query string**.
- For **POST**, **PUT**, **PATCH**, **DELETE**: every `-f` / `-F`
  field is merged into the **JSON body**.
- `--input` overrides both — it sends a raw JSON body verbatim, and is
  rejected on GET/HEAD or when combined with `-f` / `-F`.

When the same key appears in both `-f` and `-F`, the typed (`-F`)
value wins regardless of argument order.

## `-f` vs `-F` — the typing distinction

`-f` always sends the value as a **string**. `-F` parses the value
into a typed JSON value. This is the single most useful disambiguation
the CLI offers; reach for it whenever the wire type matters.

| Flag                       | Input              | Resulting JSON value                  |
| -------------------------- | ------------------ | ------------------------------------- |
| `-f count=42`              | string             | `"42"`                                |
| `-F count=42`              | number             | `42`                                  |
| `-F price=3.14`            | number             | `3.14`                                |
| `-F enabled=true`          | boolean            | `true`                                |
| `-F enabled=false`         | boolean            | `false`                               |
| `-F deletedAt=null`        | null               | `null`                                |
| `-F config=@./config.json` | file (parsed JSON) | the parsed contents                   |
| `-F note=hello`            | non-matching       | `"hello"` _(falls through as string)_ |
| `-f`                       | (always)           | the literal string after the `=`      |

`-F` recognises typed values only for the **exact** tokens above. A
value like `-F status=draft` falls through as the string `"draft"` —
not an error, just a string.

The `@path` form reads the file as JSON, parses it, and inlines the
parsed value at that key. It is the right way to send a nested object
or an array as a single field value:

```bash
# Sends the file's parsed object as the `build` key of the JSON body.
duvo api POST "/v2/teams/$TEAM_ID/agents" -f name="Ops bot" -F build=@build.json
```

**There is no `key[sub]=` nesting syntax.** A key like
`build[name]` is taken literally, so `-F "build[name]=v1"` sends
`{"build[name]": "v1"}` — not `{"build": {"name": "v1"}}` — and a
schema expecting the nested object rejects it. The only bracket the
parser treats specially is a **trailing** `[]`, which builds an array
(next section). For a nested object, use `-F key=@file.json` or send
the whole body with `--input`.

## Array fields — `key[]`

A field key ending in `[]` accumulates into a JSON **array** under the
base key. Repeat the flag once per element:

```bash
# Builds {"queue_ids": ["<id-a>", "<id-b>"]}
duvo api PUT "/v2/agents/$AGENT_ID/revisions/$REVISION_ID/integrations/$INTEGRATION_ID/queues" \
  -F "queue_ids[]=<id-a>" -F "queue_ids[]=<id-b>"
```

Each element is typed by the same rules as a scalar `-F` (so
`-F "ids[]=1" -F "ids[]=2"` yields `[1, 2]`). A **single, non-`[]`**
field never becomes an array — `-F queue_ids=<id>` sends the bare
string, which a schema expecting an array will reject.

**Don't mix `key` and `key[]` for the same base key.** Combining them
(e.g. `-F tags=x -F "tags[]=y"`) is rejected with a `Conflicting field`
error rather than silently dropping a value — pick one syntax. When in
doubt, or for anything beyond a flat array of scalars, send the whole
body with `--input -`:

```bash
echo '{"queue_ids":["<id-a>","<id-b>"]}' \
  | duvo api PUT "/v2/agents/$AGENT_ID/revisions/$REVISION_ID/integrations/$INTEGRATION_ID/queues" --input -
```

## `--input` — raw JSON body

When the request body doesn't decompose cleanly into key/value fields,
hand `duvo api` the whole payload:

```bash
duvo api POST "/v2/teams/$TEAM_ID/agents" --input ./agent.json
cat ./agent.json | duvo api POST "/v2/teams/$TEAM_ID/agents" --input -
```

`-` means stdin. `--input` is only valid for `POST` / `PUT` / `PATCH`
/ `DELETE` — `GET`/`HEAD` requests with `--input` are rejected.

`--input` cannot be combined with `-f` / `-F`. If you need to mix a
fixed JSON skeleton with a few computed fields, render the full JSON
yourself (e.g. with `jq`) and pipe it via `--input -`.

## Worked examples

```bash
# 1. GET with query params.
duvo api GET "/v2/teams/$TEAM_ID/agents" -F limit=20 -F offset=0
duvo api GET "/v2/teams/$TEAM_ID/runs" -f status=running -F limit=50

# 2. POST a nested object with `-F key=@file.json` (see "Nested fields").
duvo api POST "/v2/teams/$TEAM_ID/agents" \
  -f name="Ops bot" \
  -F build=@build.json

# 2b. PATCH whose booleans must arrive typed, not as "true"/"false".
duvo api PATCH "/v2/agents/$AGENT_ID" -F slack_enabled=true -F pinned=false

# 3. Several nested objects at once.
duvo api POST "/v2/teams/$TEAM_ID/agents" \
  -f name="Ops bot" \
  -F build=@build.json \
  -F integrations=@integrations.json

# 4. POST a raw body verbatim.
duvo api POST "/v2/teams/$TEAM_ID/agents" --input body.json

# 5. PATCH from a templated body via stdin.
jq -n --arg name "New name" '{name: $name}' \
  | duvo api PATCH "/v2/agents/$AGENT_ID" --input -

# 6. DELETE with a body (rare but supported).
duvo api DELETE /v2/something -F reason=null
```

## Output

`duvo api` returns the raw API response. Without `--json` it pretty-prints
the body for terminal readability; with `--json` it emits the JSON
unmodified for scripting.

```bash
duvo api GET "/v2/teams/$TEAM_ID/agents" --json | jq '.agents | length'
```

Exit codes match the rest of the CLI:

- `0` — success (2xx response).
- `1` — generic error (network failure, malformed input, 4xx other than `401`/`404`, 5xx).
- `2` — auth error (missing or invalid credentials, `401` from the API, unknown profile).
- `3` — not found (`404` from the API).

## Common pitfalls

- **Forgetting `-F` on numeric IDs.** `duvo api POST /v2/something -f
limit=20` sends `"limit": "20"` (a string), which a strict schema
  may reject. Use `-F limit=20` for numbers.
- **Mixing fields and `--input`.** They're mutually exclusive — pick
  one. If you need both, build the body upstream and use `--input`.
- **Path prefixes.** `apiBaseUrl` is an origin (host + port, no
  path). Always start `path` with `/v2/…`; don't embed it in the base
  URL.
- **Query-string serialization of complex `-F` values.** For
  GET/HEAD, an `-F` value that parses to an object or array is
  serialized as JSON in the query string (so `-F filter=@f.json` on a
  GET produces `?filter={"…":"…"}`). That's fine for endpoints
  expecting JSON query params, but watch for endpoints expecting
  repeated keys instead.
- **`DELETE` requests with bodies.** Supported, but not all upstream
  middleware is happy about them. If a `DELETE` 400s unexpectedly, try
  moving the parameters to the query string with `-f`/`-F` instead of
  `--input`.
