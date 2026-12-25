# The Duvo code-step SDK

A code step is deterministic Python the platform invokes: case in, patch out.
There is no model at run time. The `duvo` package is how the program reaches
Duvo's tools; it is a client, not an API — which Connection, whose
credentials and what is allowed are all decided behind the relay, so no
Connection credential is ever in the sandbox. Secrets attached to the step are
the one exception, by design: they are environment variables (see Secrets
below).

```python
import duvo  # or: from duvo import duvo
```

Both forms reach the same object. The package needs no installation and no
configuration.

## Queue (Consumer) — claim a case, write to it, settle it

```python
claim = duvo.claim_case(queue_id=QUEUE_ID)
case = claim["case"]

# Only an unbound run comes back empty. Guard anyway: the same program run on a
# schedule rather than against one case is the shape that hits it.
if case is None:
    raise SystemExit(0)

total = sum(line["amount"] for line in case["data"]["lines"])

duvo.update_case(case_id=case["id"], data={**case["data"], "computed_total": total})
duvo.complete_case(case_id=case["id"], reason=f"Reconciled at {total}")
```

- `duvo.claim_case(queue_id=...)` — take a case to work on. It returns
  `{"claimed": ..., "next_action": ..., "case": ...}`; read the case from
  `["case"]`. On a case-bound run that is _that_ case, so it cannot be None; on
  an unbound run it is the next pending case, and None (with `claimed` False)
  when the queue is empty.
- `duvo.update_case(case_id=..., data={...})` — write to the claimed case.
  Also takes `title` and label arguments. `data` or `json_data` _replaces_ the
  case's whole payload.
- `duvo.consumer.set_case_fields(case_id=..., set=[{"path": ..., "value": ...}])`
  — set some fields of a structured (`json_data`) case in one atomic write,
  leaving the rest as stored. Prefer it to `update_case` whenever the step
  changes only some fields, so an edit made to another field since the case was
  read is kept. An edit to a field you set is overwritten unless `expect` checks
  it. Each `path` is a JSONPath the Case schema declares
  (`$.total`, `$.lines[0].amount`). Paths must be distinct and must not nest
  inside each other. An array index must name an existing item; to add or
  remove items, set the whole array. Optional `expect`, in the same shape,
  names values the case must still hold, and protects only those; if one
  differs, nothing is written. Pin an item's id there when you write by array
  index. The case needs a structured payload already; its first one comes from
  `update_case`. Handling a refusal is shown below.
- `duvo.complete_case(case_id=..., reason=...)` — settle as done.
- `duvo.fail_case(case_id=..., reason=...)` — settle as failed.
- `duvo.postpone_case(case_id=..., postpone_to=..., reason=...)` — defer it.

Every `set_case_fields` refusal raises `duvo.DuvoToolError` with the same
`code`: a changed `expect` value and a write that can never succeed (an
undeclared path, a missing index, an invalid value) look alike. A re-read that
matches `expect` does not prove the refusal permanent either, since a value can
change and change back. So retry a bounded number of times, re-reading the case
before each retry, and settle the case when the write still fails. A permanent
refusal fails every attempt, so the bound settles it.

Re-read with `list_cases`, never `claim_case`, which claims a released case
again. `list_cases` has no case-id filter and returns no payload by default, so
pass these arguments, page with `offset` until a row's `id` matches (a title
search can match many cases), and only then give up. A payload over 10,000
characters comes back with `data` None and cannot be re-read this way.

```python
def reread(case):
    """The case's current payload; None if it is too large or its title changed."""
    offset = 0
    while True:
        page = duvo.consumer.list_cases(
            queue_id=QUEUE_ID, title_search=case["title"], limit=100,
            offset=offset, include_data=True, data_max_length=10000,
        )
        for row in page["cases"]:
            if row["id"] == case["id"]:
                return row["data"]
        offset += page["count"]
        if page["count"] == 0 or offset >= page["total"]:
            return None

def set_line_amount(case, line_id, amount, attempts=3):
    """Set one line's amount, finding the line by id; fail the case if it can't."""
    data, reason = case["data"], "the write kept being refused"
    for _ in range(attempts):
        lines = data.get("lines") or []
        index = next(
            (i for i, line in enumerate(lines) if line.get("id") == line_id), None
        )
        if index is None:
            reason = f"line {line_id} is no longer on the case"
            break
        try:
            return duvo.consumer.set_case_fields(
                case_id=case["id"],
                set=[{"path": f"$.lines[{index}].amount", "value": amount}],
                expect=[{"path": f"$.lines[{index}].id", "value": line_id}],
            )
        except duvo.DuvoToolError as err:
            reason = str(err)
            data = reread(case)
            if data is None:
                break  # too large to re-read
    duvo.fail_case(case_id=case["id"], reason=f"Could not set the amount: {reason}")
    raise SystemExit(0)  # before a fixed next step, exit 1 instead
```

Exactly one of complete/fail/postpone settles a case. Settle every case the
program claims: a claimed case left unsettled blocks the queue.

## Queue (Producer) — file work into a queue

```python
duvo.add_cases(queue_id=EXCEPTIONS_QUEUE_ID, cases=[
    {"title": f"Unmatched {line['sku']}", "data": line},
])
```

## The four tools that exist on both queues

`list_cases`, `list_labels`, `attach_case_file` and `read_case_file` belong
to both, so they are namespaced rather than flat — say which you mean:

```python
duvo.consumer.list_cases(queue_id=QUEUE_ID)
duvo.producer.list_labels(queue_id=QUEUE_ID)
duvo.consumer.attach_case_file(case_id=case["id"], file_path="report.csv")
duvo.consumer.read_case_file(case_id=case["id"])
```

`duvo.producer.attach_case_file` attaches only to a case this run created with
`add_cases`. To attach a file while adding the case, list it under that case's
`attachments` as `{"file_path": ...}`.

## Any other Connection, reached by its name

```python
rows = duvo.connections.snowflake.query(
    statement="select po_number from ap.open_pos"
)
duvo.connections.gmail.send(to="ap@example.com", subject="Reconciled", body=summary)

duvo.connections.names       # names this run resolved, sorted
duvo.connections["gmail"]    # for a name the attribute sugar cannot carry
duvo.connection("gmail")     # the same object, for a name held in a variable
duvo.call_tool("gmail", "send", to=..., subject=...)  # any tool, by name
```

Connections live under `duvo.connections`, not on `duvo` itself —
`duvo.gmail` raises `AttributeError`.

Hyphens in a slug become underscores (`google-sheets` →
`duvo.connections.google_sheets`).
Arguments are keywords passed through unchanged. An argument whose name is not
a Python identifier (a hyphen, or a reserved word like `from`) has to go
through `duvo.call_tool(...)`.

Only Connections attached to the step resolve. Every Connection the program
calls must be in the `mcpServers` you return.

## Secrets — read from the environment

For an API no Connection covers, attach a Secret to the step and read its keys
from the environment. Each key of the Secret is one environment variable.

```python
import os

api_key = os.environ.get("ERP_API_KEY")
if not api_key:
    raise SystemExit("The ERP Secret is not attached to this step")
```

- Fail early with a message naming the Secret, so a missing attachment does
  not surface later as a confusing auth error.
- Never print or log a value. The Run timeline masks values of 8 or more
  characters, but only within one output chunk: a value split across two
  chunks (a cut every 64 KB or every second) shows in two halves.
- The platform keeps its own variables: a Secret key named `PATH`, `HOME`,
  `LANG`, `VIRTUAL_ENV`, `PWD`, `IFS`, `PPID` or `OPTIND`, or starting with
  `DUVO_`, `LD_` or `PYTHON` and a letter (`PYTHONPATH`, `PYTHONHOME`), is not
  passed to the program. `PYTHON_API_KEY` is.
- A Team Run gets only the team's shared Secrets, never a person's own.

## Calls constrained to an expected HTTPS origin

When the target account must be checked before a write, use the bound Connection's
`call_on_origin(expected_origin, tool, **arguments)` rather than treating a Policy
label or an endpoint string in a case as evidence.

```python
answer = duvo.connections.netsuite.call_on_origin(
    "https://1234567-sb1.suitetalk.api.netsuite.com",
    "ns_getRecord", recordType="vendor", recordId="42",
)
result = answer["result"]  # unchanged tool payload
verification = answer["verification"]
```

The backend resolves the actual bound endpoint fresh for this call, refuses a
different origin before dispatch, and constrains every transport request and
redirect to that HTTPS origin. The constraint does not choose a Connection.
`expected_origin` must contain only a canonical HTTPS scheme and host: no port,
credentials, path, query or fragment (a trailing slash is normalized).

The wrapper contains `result` and `verification`; verification names
`expected_origin`, `server`, `tool`, the actual timeline `tool_call_id` UUID,
the signed-token-bound `run_id`, and UTC `observed_at`. Use the guarded method
for every later read and write that must remain on this account. Normal tool
sugar and `call(...)` keep returning the bare tool payload.

The guarded method uses a distinct relay route and never falls back to the
legacy unguarded route. An old backend refuses it before dispatch. A missing
or mismatched acknowledgement after a possible write is an unknown outcome:
reconcile it read-only; never retry that write automatically.

## The dispatch input

```python
duvo.execution        # {"run_id", "code_step_id", "build_id", "attempt", "started_at", "timeout_ms"}
duvo.case_ref         # {"case_id", "queue_id"} when case-bound, else None
duvo.trigger          # {"source", "payload"?} when a dispatcher started it, else None
duvo.trigger_payload  # the structured trigger item itself, or None
duvo.policy           # the step's Policy values, resolved, or {}
duvo.files            # [{"name", "path"}] for the team files attached to the step
duvo.file_path(name)  # absolute path of one attached file, by the name it carries
duvo.input            # the whole document; duvo.input.as_dict() for it verbatim
duvo.run_id           # the agent_run this program is executing as
```

`case_ref` is identity, never case content — read the case with
`claim_case`. `trigger_payload` is the messy-to-typed boundary: validate the
item, then file typed cases with `add_cases`. Key any idempotency guard on
`duvo.execution["run_id"]`, which is stable across retries; `attempt` is
advisory and only good for logging.

Files attached to the step are already in the sandbox when the program starts
— the dispatch materialises every one of them or fails the run — so open one
by name and do not guard on it being there:
`open(duvo.file_path("vendors.csv"))`.

## Choosing the next step

A step whose author put it in options mode picks its own successor at run
time, from the set they declared:

```python
duvo.handover_options  # [{"id": "3f2a…", "name": "Approve & Pay"}, …]

if total > THRESHOLD:
    duvo.request_handover(target_agent_id=APPROVAL_STEP_ID)
else:
    duvo.complete_case(case_id=case["id"], reason="Under threshold")
```

Three rules. Do **not** also settle the case — `complete_case`,
`fail_case` and `postpone_case` move it out of claimed status and the target
step never receives it, so on a run that hands over the handover is the
outcome. The handover is recorded now and dispatched after the process exits
cleanly, so keep working normally afterwards and expect a crash to cancel it.
And a run hands over at most once: the same id twice is a no-op, a different
one raises.

A step with no declared options has a single fixed successor or none, and
calling `request_handover` on it raises. If the author marked the set
required, exiting without calling it fails the run.

Before a fixed successor, don't complete or postpone the case: save the result
with `update_case` and exit. To fail it, call `fail_case`, then exit non-zero.
After a clean exit the successor still runs and the failure is lost.

## Errors

Every failure is a subclass of `duvo.DuvoError`:
`DuvoConfigurationError`, `DuvoRelayError`, `DuvoConnectionNotConnectedError`,
`DuvoInvalidRequestError`, `DuvoRateLimitedError`, `DuvoToolError`,
`DuvoToolNotAllowedError`, `DuvoUnknownConnectionError`,
`DuvoHandoverNotAllowedError`, `DuvoHandoverAlreadyRequestedError`.

Let an unexpected failure raise: a non-zero exit is how the platform records a
failed run, and swallowing it reports success for work that did not happen.
Catch only what the program can genuinely handle, and settle the case as
failed when the case itself is the problem.

`print()` is captured on both pipes and shown on the run's timeline in order
against the tool calls, so it is a real debugging channel.

## What the SDK does not do

No retries (the relay owns that), no case caching, and no tool-name checking —
a wrong tool name is an error from the server that owns the tool, not a local
one. There is no autocomplete or type checking to lean on, so be conservative:
use the tools named above rather than inventing neighbours.
