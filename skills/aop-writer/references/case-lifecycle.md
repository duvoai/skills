# Case Lifecycle in AOPs

Read this reference when the Agent is queue-driven — it has a `case-queue-producer` Connection, a `case-queue-consumer` Connection, or both. Standalone Agents (no queue role) ignore this file.

The case lifecycle tools are platform primitives whose **names matter to the runtime**. Reference them by name in the step where they apply — they are the one exception to the "describe what, not how" rule.

## Producer tools

Used by Agents with the `case-queue-producer` Connection.

- **`add_cases`** — enqueue one or more cases (1–100 per call). Each case has a `title` (required). On a queue with a Case schema, every case also needs a `json_data` payload that matches the schema, or the whole batch is refused; on a queue without one, free-text `data` is optional, except on a queue that requires structured cases but has no schema yet, which refuses every case until `declare_case_schema` declares one. `labels` and `attachments` (source files from the sandbox) are optional. Always batch when producing multiple cases in one Run; the platform expects up to 100 per call.
- **`attach_case_file`** — attach a sandbox file to a case this Run created, right after `add_cases`: to retry an attachment `add_cases` could not store, or for a document that only exists once the case does. Prefer `attachments` on `add_cases`, which uploads each file right after creating its case. That is not atomic: a failed upload leaves the case without its file and is counted in `attachment_failure_count`, so the AOP should retry it with `attach_case_file`, after listing the case's files with `read_case_file`: a reported failure can still have stored the file, and a retry would add a second copy. It refuses a case another Run created.
- **`list_cases`** — read-only search of the queue. Use it as a dedup check before `add_cases` when the producer runs often enough to risk duplicates. See "Reading the queue with `list_cases`" below for the filters.

A producer AOP ends with the `add_cases` call and any `attach_case_file` retry of a file it could not attach (or with a no-op if there is nothing to enqueue this Run). Producers do not call `claim_case` / `complete_case`. A producer cannot change a case's data, labels or status after it is created: `update_case` and `set_case_fields` are consumer tools. Put everything the case needs, source files included, into the `add_cases` call; `attach_case_file` is only for a file that call could not attach.

## Consumer tools

Used by Agents with the `case-queue-consumer` Connection. A consumer AOP processes one claimed case from start to finish.

- **`claim_case`** — fetch the case for this Run (and atomically claim it, if not already bound at Run start). **MUST be step 1** of a consumer AOP on the initial run, because case data is not injected into the prompt automatically. On a follow-up message in the same Run, skip this step — the case is already bound. A Run can only claim one case in its lifetime.
- **`update_case`** — write `title`, `data`, `json_data`, or `labels` back to the in-flight case. Add an update step only where the process needs to record progress, intermediate findings, or state that must survive a `postpone_case`. A new `data` or `json_data` **replaces the whole payload**: anything left out is lost, including an edit someone else made since the case was read. Labels are added to the existing ones.
- **`set_case_fields`** — change individual fields of the case's `json_data` on a queue with a Case schema, leaving every other field as stored. Prefer it over `update_case` whenever the step changes a few fields, such as an outcome or a flag. See "Changing fields with `set_case_fields`" below.
- **`list_cases`** — read-only search of the queue, for context such as "has this customer had another case this week". It never claims a case, so never use it to pick the case to work on.
- **`postpone_case`** — release the case and schedule a re-claim. The `postpone_to` parameter accepts a relative duration (`"2h"`, `"1d"`, `"1w"`) or an ISO timestamp. Use only for cases that _can_ complete later (waiting on a response, an SLA, a rate limit). Do NOT postpone for permanent or environment issues — use `fail_case` instead.
- **`complete_case`** — terminal success. Mark the case done after the AOP's work is finished.
- **`fail_case`** — terminal failure for permanent issues (missing data, broken credentials, unavailable tools).
- **`request_handover`** — pass the claimed case to a different Agent. This tool exists at run time only when the AOP configures a handover target by @-mentioning that Agent — see "Configuring the handover target" below.

## The postpone-then-retry idiom

This is the canonical pattern for any AOP step that says "wait N days then act" — SLAs, follow-up reminders, scheduled second touches.

Add a flag on the case the first time the AOP runs. On the next pickup, the flag is `true` and the AOP does the real work.

```markdown
2. If `initial_postpone_done` is not `true` in the case data (missing or `false`: this is the first pickup):
   - Call `set_case_fields` to set `$.initial_postpone_done` to `true`.
   - Call `postpone_case` with `postpone_to: "1d"` (or whatever the wait is).
   - Exit — do not continue to the steps below.

3. (Second pickup — `initial_postpone_done` is true.) Search the Slack thread for a PO reference. …
```

Use a different flag name (`reminder_sent`, `escalation_sent`) for each waiting phase if the AOP has more than one wait.

This snippet is for a queue with a Case schema: the schema must declare the flag field, or the write is refused. On a queue without a Case schema, `update_case` replaces the whole `data`, so the step must write the existing data back together with the flag ("call `update_case` with the case data plus `initial_postpone_done: true`"). A label works as the flag too: `update_case` with `labels_to_assign` (and the `queue_id`) adds a label and keeps the data as it is; the step then checks whether the case carries that label instead of looking in the case data. Whichever form the flag takes, postpone only after its write succeeds, or every pickup takes the first-pickup branch again.

## Changing fields with `set_case_fields`

Consumer only, and only on the case this Run has claimed. Each call is one atomic write:

- **`set`** — 1 to 100 entries of `{ path, value }`. `path` is a JSONPath the queue's Case schema declares, such as `$.outcome` or `$.lines[0].status`; `get_case_schema` lists the fields. Paths must be distinct, and one path must not sit inside another in the same call (`$.lines` beside `$.lines[0]`).
- **`expect`** — optional, up to 100 entries of `{ path, value }` the case must hold right now. If one differs, nothing is written and the call fails with a conflict; the Agent re-reads the case with `list_cases` (`title_search` on its title, `limit: 5`, `include_data: true`, `data_max_length: 10000`), reads the entry whose `id` is this case's id (raising `offset` page by page until it finds that id or passes `total`), and decides again. Never retry from another case's payload. If the payload still comes back with `data_truncated: true`, the fields it needs may be cut off: fail the case rather than retry from a guess. Never re-read it with `claim_case`, which claims a released case again. Use `expect` whenever a step writes by array index, pinning that item's id.
- **Arrays.** An index must name an item that already exists. To add, remove or reorder items, set the whole array field. Setting an object or array replaces that whole value.
- **Validation.** The resulting payload is checked against the queue's current Case schema. If any entry is refused, nothing is written.
- **First payload.** The case must already have `json_data`, normally from the producer's `add_cases`. A case without it gets its first payload from `update_case` with `json_data`.

In an AOP, name the fields the step sets: "call `set_case_fields` to set `$.outcome` to `refunded` and `$.refund_amount` to the amount refunded."

## Reading the queue with `list_cases`

Producers and consumers both have `list_cases`. It is read-only. Name the filters the step needs, so the Agent does not page through the whole queue:

- **`status`** — one bucket or a list: `pending`, `processing`, `needs_input`, `postponed`, `needs_review` (finished with issues or failed), `resolved`, `canceled`. Use these names in new AOPs; the older `claimed`, `completed` and `failed` still work as aliases for `processing`, `resolved` and `needs_review`.
- **`json_data`** — on a queue with a Case schema, filter on declared scalar fields: `[{ path: "$.message_id", operator: "equals", value: "<id>" }]`. Operators are `equals`, `notEquals`, `gt`, `gte`, `lt`, `lte`, `contains`, `in`, `notIn`, `isSet` and `isNotSet`; all entries must match (up to 12). A path the schema does not declare is refused with an error, not ignored. This is the precise dedup check: an exact key such as a message or invoice id, rather than `title_search`, which matches a substring.
- **`labels`** — `{ "<label key>": ["<value>", …] }`: a case must match every key and any one value under it. A simple tag has the empty key, `{ "": ["urgent"] }`. `list_labels` shows the queue's labels.
- **`issue_severity`** (`critical`, `medium`) narrows to cases whose evaluation found issues of that severity. **`failure_source`** (`system`, `manual`) narrows to failed cases by who failed them.
- **`count_only: true`** — returns only `total`, the number of matching cases. Use it when the step needs a number or a yes/no ("if a case for this invoice already exists, stop") rather than the cases themselves.
- **`fields`** — return only the named keys (`title`, `status`, `display_status`, `priority`, `labels`, `created_at`, `updated_at`, `completed_at`; `id` is always returned) for a lighter response.
- **`include_data: true`** — adds each case's payload, cut at `data_max_length` (default 500 characters, up to 10,000).

Example dedup step: "Call `list_cases` with `json_data` `$.message_id` equals the email's message id and `count_only: true`. If `total` is above 0, stop: the email is already queued."

## Terminal closure rule

Every branch of a consumer AOP must end in **exactly one** of:

- `complete_case` — success.
- `fail_case` — permanent failure.
- `postpone_case` — temporary wait; the case returns to the queue.
- `request_handover` — pass the claimed case to a different Agent.

If a branch does not end in one of these calls, Duvo settles the case for the Agent — and the AOP no longer controls the result:

- The Run finished its work cleanly → the case is auto-completed (the activity feed marks it as such, with no explanation of the work) and its real outcome is left to Duvo's case evaluation. A branch that should have failed or postponed is now indistinguishable from a success until evaluation catches it.
- The Run ended with an error, was cut off mid-work, or requested a handover the platform rejected → the case is failed with no reason at all. (A Run a human stops is neither: its case is canceled.)

Neither is an acceptable ending to design for: both throw away the reason, and a missing terminal call is still the most common defect in queue-driven AOPs. Every branch must reach a terminal call.

## Handover vs. terminality

Handover and case terminality are **mutually exclusive**.

- If the AOP plans to call `request_handover` in a branch, do **not** also call `complete_case`, `fail_case`, or `postpone_case` in the same branch. The platform passes the claimed case to the target Agent automatically.
- Conversely, every consumer AOP that does **not** request a handover must end every branch with `complete_case`, `fail_case`, or `postpone_case`.

The `handover` Connection itself is added automatically at run time — do not list it in the Setup. But naming `request_handover` in prose does **not**, on its own, configure a handover: the tool only exists at run time once the AOP @-mentions the target Agent (see below).

## Configuring the handover target

A handoff to another Agent is configured by **@-mentioning that Agent at the handoff step** — not by describing `request_handover` in prose. The @-mention is what registers the target Agent as an allowed handover target and makes the `request_handover` tool available at run time. Without a matching mention, `request_handover` is never injected and the branch cannot hand over.

So an AOP branch that hands off must:

1. **@-mention the target Agent** in the step where the handoff happens — e.g. "If the request is a billing question, hand over to **@Billing Specialist**." This skill has no access to the user's Agents, so write the mention as a readable placeholder — `@Target Agent` — for the caller to resolve to the real Agent.
2. **Call `request_handover`** to that Agent as the branch's terminal action, and nothing else (see "Handover vs. terminality" above).

The set of `@Agent` mentions in the AOP is the source of truth for the handover targets: a `request_handover` branch with no mention is a defect.

## When to use which terminal

| Situation                                                                                           | Terminal call      |
| --------------------------------------------------------------------------------------------------- | ------------------ |
| The AOP's work is finished and the case is resolved.                                                | `complete_case`    |
| The case can't be resolved now but can be retried later (SLA, rate limit, awaiting external reply). | `postpone_case`    |
| The case can't be resolved at all (missing data, broken Connection, unsupported case type).         | `fail_case`        |
| A different Agent is better placed to continue (different domain, different specialist).            | `request_handover` |

## Case-lifecycle anti-patterns

- **Forgetting `claim_case` as step 1.** Without it, the AOP has no case data to read.
- **Using `postpone_case` for permanent issues.** Permanent issues bury the queue under cases that will never resolve — use `fail_case`.
- **Calling `complete_case` and `request_handover` in the same branch.** Pick one.
- **Updating the case only at the end.** Update as you go — `update_case` and `set_case_fields` writes survive a postpone or handover, so they are how the next Agent gets context.
- **Replacing the whole `json_data` to change one field.** `update_case` with `json_data` overwrites the payload. Use `set_case_fields` for the fields that changed.
- **Fetching cases only to count them.** Use `list_cases` with `count_only: true`.
- **Giving a producer case-editing steps.** A producer has no `update_case` or `set_case_fields`; the case is complete when `add_cases` creates it. Its `attach_case_file` adds a file to a case it just created, and changes nothing else.
- **Looping inside the AOP** ("for each pending invoice in the queue"). One Run, one case. The platform iterates.

## See also

- `references/aop-structure.md` — where these tool calls appear in the GOAL / STEPS / NOTES shape.
- `references/aop-examples.md` — worked examples that use the postpone-then-retry idiom and the handover pattern.
