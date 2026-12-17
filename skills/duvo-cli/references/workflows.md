# Workflows

End-to-end recipes for the most common things people do with `duvo`.
Each workflow is written as a shell session a user can paste into a
terminal (or adapt for CI), with `jq` used to pull IDs from JSON
output. Standalone use assumes a configured profile. Managed sessions follow
the host runtime instructions: skip first-time setup and authentication probes,
read the named references first, and pass an explicit target team on commands
that use request-team scope. Ownership flags are not request scope; see
`commands.md` before assigning a landscape team.

## 1. First-time setup (manual standalone use only)

```bash
# 1. Install
npm install -g @duvoai/cli
duvo --version

# 2. Sign in via OAuth (opens browser). For headless contexts, use --api-key.
duvo login --name acme
# or, with an API key from https://app.duvo.ai/settings/api-keys:
# duvo login --name acme --api-key dv_live_...

# 3. Verify
duvo whoami
# Profile   acme
# User      Jane Doe <jane@acme.com>
# Auth type OAuth
```

## 2. Create an agent and start a run

```bash
# Create the agent non-interactively. --no-build skips creating an initial
# build (omit it to get a default starter build).
agent_id=$(
  duvo agents create --team <target-team-id> \
    --name "Customer onboarding" \
    --input "Process new customer onboarding requests from the inbox." \
    --json \
  | jq -r .agent.id
)
echo "Agent: $agent_id"
```

**Option 1 — stream inline:** start the run and block until it finishes.

```bash
duvo runs start --agent "$agent_id" --message "Process today's queue." --follow
```

**Option 2 — capture ID, stream separately:** useful when you need the run ID for a later step.

```bash
run_id=$(
  duvo runs start --agent "$agent_id" --message "Process today's queue." --json \
  | jq -r .run.id
)
duvo runs messages "$run_id" --follow
```

**Option 3 — process NDJSON programmatically:** `--follow --json` emits each message as a JSON object on its own line.

```bash
duvo runs start --agent "$agent_id" --message "Process today's queue." --follow --json \
  | while IFS= read -r line; do
      echo "$line" | jq -r '.text_content // empty'
    done
```

For event-driven workflows, pass `--webhook-url` to `runs start` and
receive events asynchronously rather than polling or following.

## 3. Respond to a human-in-the-loop request

Some agents pause for human approval mid-run. When that happens:

```bash
# `request-id` is optional — if omitted, the CLI targets the run's
# pending request automatically.
duvo runs respond "$run_id" --approve
duvo runs respond "$run_id" --deny
duvo runs respond "$run_id" --answer "approval=yes" --answer "reason=Looks fine"
```

`--answer` is repeatable for multi-question request types.

The request goes to the **Run's author**: for a scheduled run, the person
who created the schedule; for a case-triggered run, the owner of the
previous run on that case, falling back to whoever created the case. It
lands in that person's Requests inbox (and Slack or Teams, if they have it
on), so create schedules as the person who should approve.

### A decision on a case

A case has no built-in decision field or button. To have a person decide
on each case, write the consumer's AOP so it asks:

1. The consumer run works the case up to the decision point.
2. It sends a human-in-the-loop **Question** request with the options
   (for example "reply", "delegate", "archive") and the facts needed to
   choose.
3. While it waits, the run and its case show **Needs Input**. Find the
   open ones with `duvo cases list --queue <id> --status needs_input`.
4. The answer comes back to the same run, which acts on it and settles
   the case. Answer from the CLI with
   `duvo runs respond <run-id> --answer "<question>=<option>"`, or in the
   web app, Slack or Teams.

Record the decision on the case (a typed field via `set-fields`, or a
label) so it can be filtered and counted later.

## 4. Work with a queue

Create a queue, wire up the agents that produce and consume its cases,
then drop cases in and let the consumer work them.

### Queue roles: producer vs consumer

A queue connects two agent **roles**, and each role is an
_integration linked to the queue_ — not just a trigger:

- **Producer** — an agent with the `case-queue-producer` integration
  linked to the queue. It **creates** cases when it runs.
- **Consumer** — an agent with the `case-queue-consumer` integration
  linked to the queue **and** an enabled **case trigger**. New cases
  fire the consumer, which claims and resolves them.

⚠️ **The trap:** a case trigger _without_ the consumer integration
linked still fires the agent, but the run can't claim or resolve the
case — so the run fails and the case ends up `failed` (after retries),
and it keeps failing for **every** new case until you link the
integration. The trigger also gets **auto-disabled the next time you
promote a revision** whose live consumer slot doesn't consume the
queue (`"Case trigger disabled: queue no longer consumed by live
build"`), which can mask the root cause. The integration and the
trigger must go together — `duvo queues link-agent --role consumer`
does both in one step, which is exactly why it exists.

The `case-queue-producer` / `case-queue-consumer` integrations are
seeded per team (provider `default`) and appear in `duvo integrations
list`.

⚠️ **A queue with no consumer.** Cases on a queue that no agent consumes
stay **Pending** until a person closes them by hand, because nothing
claims them. An
"audit" queue that only a producer writes to fills up with Pending cases.
For a log of what happened, write a team file (`duvo files …`), or add one
digest case per run to a queue that has a consumer.

### Wire up producer and consumer agents

```bash
# 1. Create the queue. On a team that has moved to Automations, also pass
#    --automation-id <id> (the API returns 409 without it).
queue=$(duvo queues create --team <target-team-id> --name "Inbound invoices" --json | jq -r .queue.id)

# 2. Producer: attaches case-queue-producer on the agent's live revision
#    and maps the queue. The producer creates cases when it runs.
duvo queues link-agent "$queue" --agent <producer-agent-id> --role producer

# 3. Consumer: attaches case-queue-consumer, maps the queue, AND creates the
#    case trigger. --enable-trigger turns the trigger on (on a team with
#    drafts, see below). --concurrency 1 runs the queue's cases one at a
#    time. 1 is the only value accepted; leave the flag out to keep the
#    queue's current cap.
duvo queues link-agent "$queue" --agent <consumer-agent-id> \
  --role consumer --enable-trigger --concurrency 1

# 4. Verify both ends are wired (watch the PROBLEMS column on either side).
duvo queues agents "$queue"

# Tear a binding back down — removes the queue from the role's slot; for
# consumers it also removes the case trigger for that queue.
duvo queues unlink-agent "$queue" --agent <consumer-agent-id> --role consumer
```

`link-agent` operates on the agent's **live revision** by default; pass
`--revision <id>` to target a specific one. Without `--enable-trigger`
the consumer's trigger is created **disabled** and won't pick up cases
until enabled (`duvo agents case-triggers update`). On a team that saves
automation changes to a draft, the trigger stays disabled even with
`--enable-trigger`: `case_trigger.pending_change` in the `--json` output
holds the change, and it applies when someone clicks **Make active** on
the automation in the Duvo app. To inspect or
re-map a slot's linked queues directly, use `duvo revision-integrations
queues list|set`.

⚠️ **The other trap — attached but unmapped.** If you attach
`case-queue-producer`/`case-queue-consumer` with
`revision-integrations attach` but never map a queue to the slot, the
integration looks present yet points at **no queue**. The run fails at
runtime and nothing tells you the slot was empty. `link-agent` avoids
this by attaching **and** mapping in one step; if you wire slots by hand
with `attach`, always follow up with `revision-integrations queues set`.

### Confirm the wiring (self-check)

Before starting work, confirm every case-queue slot on the revision
actually points at a queue:

```bash
duvo revision-integrations case-queue-setup \
  --agent <agent-id> --revision <revision-id>
```

It returns each case-queue slot's `linked_queue_count` — **a slot
reporting `0` is attached but maps to no queue and will fail at
runtime.** Map a queue with `revision-integrations queues set` and
re-check until every slot reports a non-zero count.
`duvo queues agents "$queue"` surfaces the same problem from the queue
side in its PROBLEMS column.

`case-queue-setup` checks **queue slots only** — it says nothing about
the agent's other integrations. If the revision also uses OAuth or
user-provided integrations (HubSpot, Gong, Slack, …), verify those
separately: every such slot needs a pinned connection (see the
checklist below and workflow 7).

### Setup checklist — run before declaring the agent ready

A case-queue agent is **not** set up until every line below passes.
Don't report success on attach/create exit codes alone — the failure
modes here are all silent at setup time and only surface as failed
runs later.

```bash
agent=<agent-id>
# The live revision is the one runs actually use — verify that one,
# not whatever draft you happen to have edited last.
revision=$(
  duvo revisions list --agent "$agent" --json \
  | jq -r '.builds[] | select(.status == "live") | .id'
)

# 1. Every case-queue slot points at a queue (no linked_queue_count: 0).
duvo revision-integrations case-queue-setup --agent "$agent" --revision "$revision"

# 2. Every OAuth / user-provided slot has ≥ 1 pinned connection.
#    List the slots, then check each non-default slot's connections.
duvo revision-integrations list --agent "$agent" --revision "$revision" --json
duvo revision-integrations connections list \
  --agent "$agent" --revision "$revision" --integration <slot-id> --json
# → an empty connections array means the slot will fail at runtime: pin
#   one with `duvo revision-integrations connections pin` (workflow 7).
#   If the user has no connection of that type at all
#   (`duvo connections list --type <slug>` is empty), stop and tell them
#   to connect the account first — you cannot pin what doesn't exist.

# 3. Consumer agents: the case trigger exists and is enabled.
duvo agents case-triggers list "$agent"

# 4. Both ends look right from the queue side (PROBLEMS column empty).
duvo queues agents <queue-id>

# 5. Smoke test: drop one test case and watch the consumer pick it up.
#    Delete the test case afterwards (duvo cases delete <case-id> -y).
duvo cases create --queue <queue-id> --title "setup smoke test"
duvo runs list --team <target-team-id> --agent "$agent" --limit 1
```

### Add and inspect cases

```bash
# Add a single case.
duvo cases create --queue "$queue" \
  --title "INV-1042" \
  --data "Vendor: Acme; amount: 1240.00 USD; due: 2026-06-01"

# Add many cases from a JSON file (or stdin).
cat > cases.json <<'JSON'
[
  { "title": "INV-1043", "data": "Vendor: BetaCo; amount: 880.00 EUR" },
  { "title": "INV-1044", "data": "Vendor: GammaInc; amount: 2300.00 USD",
    "labels": [{ "key": "priority", "value": "high" }] }
]
JSON
duvo cases create --queue "$queue" --from-file cases.json

# Reading from stdin instead:
echo '[{"title":"INV-1045"}]' | duvo cases create --queue "$queue" --from-file -

# Inspect cases.
duvo cases list --queue "$queue" --status pending,processing
duvo cases get <case-id>

# Re-process a batch on a consumer agent by hand (the trigger does this
# automatically once the consumer is wired up above).
duvo cases bulk-reprocess --queue "$queue" \
  --agent <consumer-agent-id> \
  --ids "<id1>,<id2>,<id3>"

# Manage a label vocabulary on the queue.
duvo queue-labels create --queue "$queue" --key priority --value high
duvo cases labels assign <case-id> --queue "$queue" --label "priority=urgent"

# Unassign a label by key=value (symmetric with assign) or by ID.
duvo cases labels unlink <case-id> --queue "$queue" --label "priority=urgent"
```

`bulk-*` operations accept 1-100 IDs at a time, comma-separated, via
`--ids`.

### Give a queue a Case schema

A Case schema makes every new case carry typed `json_data` instead of
free text, which `cases search --field`, `cases set-fields` and
aggregations work on. The validator accepts a subset of JSON Schema
2020-12:

- The root is `"type": "object"`, and **every object schema, nested ones
  included, sets `"additionalProperties": false`**. Without it,
  `queues schema create` returns 400 "Object schemas must set
  additionalProperties to false".
- Allowed keywords: `$schema`, `$defs`, `$ref`, `type`, `properties`,
  `required`, `additionalProperties`, `items`, `enum`, `const`,
  `description`, `format`, `minimum`, `maximum`, `minLength`, `maxLength`,
  `minItems`, `maxItems`. Formats: `date`, `date-time`, `email`, `uuid`.
- Property names start with a letter or underscore and use at most 64
  letters, digits or underscores. Arrays need `items`.

```bash
cat > schema.json <<'JSON'
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": ["message_id", "sender", "category"],
  "properties": {
    "message_id": {
      "type": "string",
      "description": "Gmail message ID, used to find an existing Case"
    },
    "sender": { "type": "string", "format": "email" },
    "subject": { "type": "string", "maxLength": 500 },
    "category": { "type": "string", "enum": ["reply", "delegate", "archive"] },
    "received_at": { "type": "string", "format": "date-time" },
    "attachments": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["name"],
        "properties": {
          "name": { "type": "string" },
          "size_bytes": { "type": "integer", "minimum": 0 }
        }
      }
    }
  }
}
JSON
duvo queues schema create "$queue" --file schema.json --name "Inbox message"
duvo queues schema get "$queue"

# Typed cases send --json-data (or "json_data" per case in --from-file).
duvo cases create --queue "$queue" --title "Invoice question" \
  --json-data '{"message_id":"<message-id>","sender":"ana@example.com","category":"reply"}'

# Change the schema later: a new version, with a reason.
duvo queues schema set "$queue" --file schema.json --message "Add received_at"
```

`duvo queues schema guard on <queue-id>` rejects free-text cases on that
queue from then on; `guard off` allows them again, except on a queue inside
an automation, where `guard off` is refused.

### Avoid duplicate cases

Duvo does not deduplicate cases. A producer that runs on a schedule sees
the same item again on the next run, and creating it again makes a second
case. Give each item a stable key in the schema (above, `message_id`),
then look it up before creating:

```bash
key="<message-id>"
existing=$(jq -n --arg key "$key" '{
    filters: {
      status: ["pending", "processing", "needs_input", "postponed"],
      json_data: [{ path: "$.message_id", operator: "equals", value: $key }]
    },
    limit: 1
  }' | duvo api POST "/v2/queues/$queue/cases/search" --input - --json \
  | jq -r '.cases[0].id // empty')

if [ -n "$existing" ]; then
  # Already open: update it instead of creating a second case.
  duvo cases set-fields "$existing" --set '$.category="delegate"'
else
  duvo cases create --queue "$queue" --title "Invoice question" \
    --json-data "{\"message_id\":\"$key\",\"sender\":\"ana@example.com\",\"category\":\"reply\"}"
fi
```

The lookup goes through `duvo api` with a JSON body so the key stays a
string. `cases search --field` sends any value that looks like a number
as a number: a long all-digit key such as `9007199254740993` goes out as
`9007199254740992`, matches nothing, and the producer adds a duplicate.
Add `"resolved"` to `status` if a finished item must never come back.
Inside an agent, the producer does the same check with `list_cases`
(filters such as `title_search` and `status`) before `add_cases`, so put
the key in the case title too.

## 5. Sandboxed runs with uploaded files

When an agent needs files staged in advance (e.g. a PDF to summarize,
a CSV to transform), use a **sandbox**:

```bash
# 1. Create a sandbox. It belongs to the selected team (--team,
#    DUVO_TEAM_ID or `duvo team use`); start the run in the same team.
sandbox=$(duvo sandboxes create --json | jq -r .sandbox_id)

# 2. Upload up to 10 MB per file via the small-file path.
duvo sandboxes upload "$sandbox" ./report.pdf
duvo sandboxes upload "$sandbox" ./customers.csv

# 3. For larger files, get a presigned URL and PUT the bytes yourself.
#    Inspect the response shape with --json first; pull the upload URL
#    from whichever field your server version uses.
duvo sandboxes prepare-upload-url "$sandbox" --path big-file.bin --json

# 4. List what's staged.
duvo sandboxes files "$sandbox"

# 5. Start a run that consumes the sandbox.
duvo runs start --agent "$agent_id" --sandbox-id "$sandbox"
```

A sandbox is per-run staging — don't confuse it with `duvo files …`,
which manages persistent team-wide files visible in the Duvo Files
surface.

## 6. Authorize a custom MCP server

Duvo's own MCP endpoints (`https://api.duvo.ai/v2/mcp` and the legacy
`/v1/mcp`, including staging) cannot complete custom OAuth authorization.
Use path (a) below with an encrypted `Authorization: Bearer` header.
Do not create an OAuth Connection type or generate authorization links for
these endpoints. Never ask the user to paste their API key into chat; have
them enter it in the Connection's credential form.

A custom MCP server is registered once as a custom integration, and every
Connection to it is made through that custom integration with
`--custom-integration-id`. A Connection from a server URL alone is refused
with 400. Registering a custom integration needs the Manager role or above;
if the user's role is below Manager, ask a Manager to register it, then
connect through it.

Pick one path by how the server authenticates. Each path registers the
custom integration once, then connects through it. The Connection's
`--auth-method` must match the custom integration's. Note the id that
`integrations custom create` prints.

```bash
# Probe what tools the server exposes (no auth needed):
duvo connections probe --url https://mcp.example.com --header "X-Key=demo"

# (a) Non-OAuth server (or you already have an API key). --auth-method is
#     one of url, apikey, headers; store the credentials on the Connection.
duvo integrations custom create \
  --name "Example MCP" \
  --server-url https://mcp.example.com \
  --auth-method headers
duvo connections create \
  --name "Example MCP" \
  --auth-method headers \
  --custom-integration-id "$CUSTOM_INTEGRATION_ID" \
  --secret-header "Authorization=Bearer dv_xxx" \
  --header "X-Tenant=acme"

# (b) DCR-capable OAuth server — Duvo registers itself as a client.
duvo oauth mcp check --url https://mcp.example.com
duvo integrations custom create \
  --name "Example MCP" \
  --server-url https://mcp.example.com \
  --auth-method oauth
duvo oauth mcp authorize \
  --url https://mcp.example.com \
  --name "Example MCP" \
  --custom-integration-id "$CUSTOM_INTEGRATION_ID"
# Follow the printed authorization URL to grant access.

# (c) OAuth server without DCR — put the client you registered on the
#     authorization server on the custom integration, then authorize as in
#     (b). Omit --oauth-client-secret for a public (PKCE-only) client.
#     --oauth-client-id cannot be combined with --custom-integration-id on
#     `oauth mcp authorize`.
duvo integrations custom create \
  --name "Example MCP" \
  --server-url https://mcp.example.com \
  --auth-method oauth \
  --oauth-client-id "$CLIENT_ID" \
  --oauth-client-secret "$CLIENT_SECRET"
duvo oauth mcp authorize \
  --url https://mcp.example.com \
  --name "Example MCP" \
  --custom-integration-id "$CUSTOM_INTEGRATION_ID"
```

`--secret-header` values are encrypted at rest; `--header` values are
stored as plaintext. Both flags are repeatable. A custom integration name is
unique in the team, so reuse an existing one (`duvo integrations list`)
rather than registering the same server twice.

NetSuite is a catalog integration, not a custom MCP server. Connect it with
`--integration-type netsuite` and the account's SuiteTalk MCP URL, plus the
client from its Integration record. Omit `--oauth-client-secret` for a
public (PKCE-only) client:

```bash
duvo oauth mcp authorize \
  --url "https://$ACCOUNT_ID.suitetalk.api.netsuite.com/services/mcp/v1/all" \
  --name "NetSuite" \
  --integration-type netsuite \
  --oauth-client-id "$NETSUITE_CLIENT_ID" \
  --oauth-client-secret "$NETSUITE_CLIENT_SECRET"
```

To re-authorize an existing Connection, pass `--reconnect-instance-id` with
the same `--url` and, for a Connection made through a custom integration,
the same `--custom-integration-id`.

## 7. Promote a new revision

```bash
# 1. Create a revision from a config file (or stdin).
revision=$(
  duvo revisions create \
    --agent "$agent_id" \
    --name "v2 — added Slack notifications" \
    --config-file ./agent-config.json \
    --json \
  | jq -r .build.id
)

# 2. Attach integrations to the revision. This only creates the SLOTS —
#    OAuth and user-provided integrations are not usable yet.
duvo revision-integrations attach \
  --agent "$agent_id" --revision "$revision" \
  --integration slack --integration google_sheets

# 3. Pin one of the user's connections to every OAuth / user-provided
#    slot. First find the slot IDs on the revision…
duvo revision-integrations list \
  --agent "$agent_id" --revision "$revision" --json

#    …then find the user's connection for each integration type…
duvo connections list --team <target-team-id> --type slack --json

#    …and pin it to the slot.
duvo revision-integrations connections pin <connection-id> \
  --agent "$agent_id" --revision "$revision" --integration <slot-id>

# 4. Verify: every OAuth / user-provided slot reports ≥ 1 pinned
#    connection. An empty list here means runs will fail at runtime.
duvo revision-integrations connections list \
  --agent "$agent_id" --revision "$revision" --integration <slot-id>

# 5. Promote the revision to live.
duvo revisions promote "$revision" \
  --agent "$agent_id" \
  --description "Roll out Slack notifications"
```

⚠️ **The third trap — attached but unpinned.** Attaching an OAuth or
user-provided integration (HubSpot, Gong, Slack, custom MCP, …) makes
it _look_ configured: it shows up in `revision-integrations list` and
as a chip in the web UI. But the run resolves tools through the
**pinned connection**, and without one the slot silently resolves to
nothing — the run fails with "not connected" and no setup-time command
ever warned you. Always follow `attach` with `connections pin`, and
verify with `connections list` per slot before telling the user the
agent is ready. If `duvo connections list --type <slug>` shows the
user has no connection of that type, pinning is impossible — they must
connect the account first (`duvo oauth …` or the web UI's Connections
page). Default integrations (browser, Exa, human-in-the-loop,
`case-queue-producer`/`case-queue-consumer`) are the exception: they
need no pin, but case-queue slots need a queue mapped instead (see
workflow 4).

Promotion is a switch to the live build — existing runs continue on
the revision they started with.

## 8. Manage team files

```bash
# Get a presigned URL for a new team file. Both --file-name and
# --content-type are required.
upload=$(duvo files upload-url \
  --file-name policy.md --content-type text/markdown --json)
signed_url=$(echo "$upload" | jq -r .signedUrl)
file_path=$(echo "$upload" | jq -r .filePath)

# PUT the bytes at the signed URL.
curl -X PUT \
  -H "Content-Type: text/markdown" \
  --data-binary @./policy.md "$signed_url"

# Read it back.
duvo files list
duvo files content "$file_path"

# Edit it in place.
duvo files content-set "$file_path" --content-file ./policy.md

# Rename and finally delete.
duvo files rename --path "$file_path" --new-path policies/policy.md
duvo files delete policies/policy.md -y
```

## 9. Work with a Clarity process

Use `duvo clarity` when a user wants terminal access to Clarity
processes, including importing Miro exports or sending interview links
without opening the web UI.

```bash
# 1. Find the process and inspect its current state.
process_id=$(
  duvo clarity search "invoice approval" --json \
  | jq -r '.processes[0].id'
)
duvo clarity overview "$process_id"
duvo clarity versions "$process_id"

# 2. Import a local Miro export into the process.
duvo clarity import-artifact "$process_id" ./miro-process-map.svg

# If the import is meant to fill an open extra-capture request, bind it:
duvo clarity import-artifact "$process_id" ./exception-path.xml \
  --extra-capture-request-id <request-id>

# 3. Email interview invitations together (up to 25 unique recipients).
duvo clarity interview-invites send "$process_id" \
  --invitee alice@example.com --invitee bob@example.com --json

# 4. Regenerate documentation after new source material is available.
duvo clarity generate-current-process "$process_id"

# When a new current-process snapshot exists, anchor a transformation
# proposal to it. Pull the snapshot ID from `duvo clarity versions`.
duvo clarity generate-transformation-proposal "$process_id" \
  --current-process-id <current-snapshot-id>

# 5. Promote snapshots after review.
duvo clarity promote-current-process "$process_id" <current-snapshot-id>
duvo clarity promote-transformation-proposal "$process_id" <proposal-snapshot-id>
```

For custom upload clients, use `duvo api` against the public route
directly. Prefer `import-artifact` for normal local files because it
performs all three artifact-import steps in one command.

## 10. Use `duvo api` for endpoints without a high-level command

`duvo api` sends the path through verbatim — it does not resolve
`--team`/`DUVO_TEAM_ID`/the profile default the way the high-level commands
do, so spell out whatever the endpoint's own path is. Route shapes vary per
resource, so take the exact path from `GET /v2/documentation/json` (the raw
OpenAPI document; `/v2/documentation` serves the Swagger UI HTML):

```bash
# Any GET with query params.
duvo api GET "/v2/teams/$TEAM_ID/agents" -F limit=20 -F offset=0

# A POST with a nested object. `-F key=@file.json` inlines the file's
# parsed JSON at that key — there is no `key[sub]=` nesting syntax.
duvo api POST "/v2/teams/$TEAM_ID/agents" \
  -f name="Ops bot" \
  -F build=@build.json

# A PATCH whose booleans must arrive typed, not as the strings "true"/"false".
duvo api PATCH "/v2/agents/$AGENT_ID" \
  -F slack_enabled=true \
  -F pinned=false

# A POST with a raw JSON body from a file or stdin.
duvo api POST "/v2/teams/$TEAM_ID/agents" --input ./agent.json
cat ./agent.json | duvo api POST "/v2/teams/$TEAM_ID/agents" --input -
```

`duvo api` shares the same auth resolution, output pipeline, and exit
codes as the high-level commands — so scripts can mix `duvo agents
create` and `duvo api POST …` freely.

## 11. CI-friendly invocation

A handful of guarantees for scripts and CI pipelines:

- Always pass `--json` and parse with `jq` / `yq`. Table output is for
  humans and not a stable contract.
- Pre-set the profile non-interactively: store a profile during
  initial setup and select it via `--profile <name>` or `DUVO_PROFILE`
  in every invocation. Alternatively, set `DUVO_API_KEY` (and
  `DUVO_API_BASE_URL` if not prod) directly in the environment — no
  config file needed.
- Skip confirmation prompts on destructive commands with `-y` /
  `--yes`. Don't pipe `yes` into the CLI — it explicitly refuses
  inferred consent on a non-TTY stdin.
- Branch on exit codes when retrying makes sense: `1` is a generic
  error, `2` is an auth problem, `3` is a missing resource.
- Deprecation warnings go to **stderr**, so they don't corrupt
  `--json` output captured on stdout.

```yaml
# Example GitHub Actions step
- name: Sync Duvo cases from CRM
  env:
    DUVO_API_KEY: ${{ secrets.DUVO_API_KEY }}
  run: |
    set -euo pipefail
    queue_id="$(duvo queues list --team <target-team-id> --json | jq -r '.queues[] | select(.name=="Onboarding") | .id')"
    ./scripts/build-cases.sh > cases.json
    duvo cases create --queue "$queue_id" --from-file cases.json --json | jq .
```

## 12. Read another team's data (multi-team OAuth)

OAuth and user-scoped API-key credentials can act on accessible teams. For
commands that use request-team scope, pass `--team <target-team-id>` explicitly
in managed sessions, even when the target is the configured default. Select
the target under the host runtime's rules; do not change profile defaults.

```bash
# List accessible teams when the task needs that inventory.
duvo teams list --json | jq -r '.teams[] | "\(.id)  \(.name)"'

# Read resources in the requested team.
duvo agents list --team <target-team-id> --json | jq -r '.agents[] | "\(.id)  \(.name)"'
duvo queues list --team <target-team-id> --json | jq -r '.queues[].name'
```

In manual standalone setup, `duvo team use <team-id>` changes the profile's
default. That does not replace explicit request scope in a managed session.

**Team, resource, and organization scope differ.** `agents list`, `queues list`,
and `runs list` use the selected team. Resource-ID commands such as `agents get`,
`revisions get`, and `cases list --queue` use the requested IDs and may ignore
`--team`. A not-found response does not establish a team mismatch; check the
requested ID and documented operation instead of blindly retrying with a flag.
Raw `duvo api` requests require scope in the documented path or parameters;
`--team` does not rewrite a path. Organization commands take `--org` or a
positional organization ID as documented:

```bash
duvo teams orgs --json
duvo teams org <org-id> --json | jq -r '.teams[] | "\(.id)  \(.name)"'
```

Cross-team writes need confirmation in managed sessions. Team-scoped API keys
cannot act for another team; changing a flag does not grant access.

## 13. Read an agent's AOP and configuration

`duvo agents get <id>` returns lean metadata (name, folder, feature
flags) — **not** the agent's instructions. The **AOP** and the rest of
the build config live in the agent's **revision**, read in two steps:
list revisions to find the build id, then `revisions get`.

```bash
agent=<agent-id>

# 1. Find the live build id (the one runs actually use). Fall back to the
#    most recent build if none is marked live yet.
build=$(
  duvo revisions list --agent "$agent" --json \
  | jq -r '(.builds[] | select(.status=="live") | .id) // .builds[0].id'
)

# 2. Read the revision and extract the AOP prompt text. `content` is an
#    array of typed blocks (occasionally a plain string), so handle both.
duvo revisions get "$build" --agent "$agent" --json \
  | jq -r '[.build.config.data.input[]?
            | (.content | if type == "string" then . else [.[]?.text] | join("\n") end)]
           | join("\n")'

# The same payload carries the model, too:
duvo revisions get "$build" --agent "$agent" --json \
  | jq -r '.build.config.data.models.agent.model'
```

To see the agent's **integrations and queue wiring**, don't dig through
the revision JSON — use the dedicated commands, which report the slots
and their linked queues/connections directly:

```bash
duvo revision-integrations list --agent "$agent" --revision "$build" --json
duvo revision-integrations case-queue-setup --agent "$agent" --revision "$build"
```

⚠️ Read the **live** build, not the newest draft, when you want what
runs actually execute — filter `status == "live"` as above; the latest
revision may be an unpromoted draft. These revision commands are scoped by
the Agent and Build IDs; global `--team` does not change their resource path.
For a failed Run, use its recorded `build_id` instead of the current live Build.

## 14. Invite people to a Clarity interview

When the user asks to invite one or more people to **multiple Process Landscape
processes**, use `batchAddClarityLandscapeNodePeople` (with the organization ID
and target landscape `nodeIds`) instead of calling single-process invites in a
loop. Each invitee receives **one combined email per team** listing all newly
assigned processes, with no cap on the number of nodes or people.

When the user asks to invite several people to interview about **one process**
(or needs a custom `--message` or calendar schedule), collect the intended
recipients and send them together:

```bash
duvo clarity interview-invites send <process-id> \
  --invitee alice@example.com:Alice \
  --invitee bob@example.com:Bob \
  --json
```

Use the process ID the user selected. Resolve names to email addresses first
when needed. Deduplicate recipients and split lists larger than 25 into batches
of at most 25 unique addresses per process. The equivalent MCP tool is
`sendClarityInterviewInvites`, with recipients in its `invitees` array.

Only when the user wants everyone already listed as a person on the process,
use `--include-process-people` (MCP: `includeProcessPeople: true`). It can be
combined with explicit invitees, but the combined unique recipient count must
still be at most 25. For larger lists, use explicit batches instead. Add
`--message "Please share how this process works today."` for an optional note
of at most 500 characters.

The command sends emails immediately. Depending on the team's settings and the
recipient's account, the email contains an account-free interview link or a
sign-in invitation. It does not expose `--no-interview` or `--process-role`;
use `invite create` when the request needs those options. `invite bulk` is for
team invitations and cannot target a process.

Read every result in `.invites[]` and report sent and failed recipients. A
non-zero exit can mean partial delivery. Sending to an already invited person
emails their existing invitation again, so do not retry an entire batch after
a partial failure or an uncertain response. Check delivery before retrying
uncertain recipients, and retry only the recipients that still need an email.

```bash
duvo clarity interview-invites list <process-id> --limit 50 --offset 0 --json
```

This lists invitation and interview status; it does not prove email delivery
after a timeout. Continue with `--offset 50`, `100`, and so on to read more
pages when needed.
