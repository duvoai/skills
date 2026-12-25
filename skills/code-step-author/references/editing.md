# Edit a code step's program

You change a code step's program yourself: read it, write the new content, and
save it. The save lands on the step's draft, so nothing that runs changes. This
works the same for a single-file program (one file, `main.py`) and a
multi-file one. Do not send a code step to `generateRevision`.

The tools: `getAgent` or `listAgents`, `listAgentRevisions`, `getRevision`,
`getCodeStepFile`, `uploadCodeStepFile` and `updateRevision`, and for going
live `getAutomation` and `promoteRevision`. Most Duvo tools load on demand; find these by name with tool
search when they are not loaded yet.

A simple change takes three calls for a single-file step (the step's name,
read, save) and five for one file of a multi-file step (the step's name, read,
read the file, upload, save). Do not
look up the Automation, list the step's files, or find the draft first: the
save does that. The exception is a draft the user names (step 2).

## 1. Agree on the change

A request for advice is not a request to save. A clear request to change the
step ("make it skip invoices under 100 EUR") is the yes: the save lands in a
draft, which changes nothing that runs, so save it without asking again. When
the user gave no value for something the change needs, pick a sensible one and
say which. Ask first, the way your host confirms a revision save, only when
the change is ambiguous, would go beyond what the user asked for, or applies a
Policy answer. In Ask Duvo that is the question card the chat's editing rules
describe.

## 2. Read the step

The step is the one the user names. When the user names a step you have no
id for, find it by its name in `listAgents` (`config: "light"`), and ask only
when several match. When they name none, it is the step open on their page:
the chat gives you the page's path (a `Viewing:` line, or the page the user is
on), and a path that ends in `/agents/{id}` names it, so take that id and do
not search. Words such as "the lib" or "the helper" name a file of its
program.

Take the step's name from the Agent: `getAgent`, or the `listAgents` row you
found it by. You name and link the step by it, and an `Activate` card must
quote it. A revision's `name` is the draft's name, not the step's.

1. `listAgentRevisions` for the step with `status: "live"`, `limit: 1` and
   `config: "full"`. Without `config: "full"` chat gets `config: null` and no
   program. Keep the revision's `id`, its whole `config` and its
   `config_hash`. `config.data.source` holds
   the program:
   - `kind: "inline"`: one file, `main.py`, held in `source.code`.
   - `kind: "files"`: a manifest in `source.bundle`, with `bucket` and
     `files`, each file `{ path, sha256, sizeBytes }`, and `startCommand`, the
     command it runs (usually `python main.py`). The manifest lists every file.
2. For a multi-file step, `getCodeStepFile` on that revision for each file you
   will change, and for any file you need in order to understand the change.

Read the live revision even when the step has a draft. The save goes to the
draft and is refused when the draft holds changes your read lacks (step 4), so
you never overwrite them.

In Ask Duvo, when `duvoChat.getAutomationEditFlow` is available for a
versioned Automation, use its bound build instead of the draft discovery
procedure below. Never probe with an update. If the user names a different
draft, tell them where a save would land and ask before proceeding. Check
the whole flow before editing as described in the automation editing
instructions. Still pass the selected revision and expected config hash.

When the user names a particular draft of the step (by its name or revision
number), first check whether the step's Automation uses revisions: the step
has an `automation_id` and `getAutomation` shows `has_draft: true` or a
`live_revision_number`. Both are empty on an Automation without revisions.

- **No Automation, or one without revisions:** find the draft in
  `listAgentRevisions` with `status: "draft"` and `config: "full"`, read it,
  and save to its id. A step can hold several drafts, and a save addressed to
  live goes to the newest. If the save returns another id, or is refused with
  a `build_id` that is not their draft, do not retry: tell the user.
- **An Automation with revisions:** do not save to the named draft. When the
  Automation draft (the one selected on the page, or the open one) already
  holds a draft of the step, a save goes to that draft whichever draft it
  addresses, and without the edit flow tool you cannot tell which draft that is before a save. Tell the
  user that on this Automation changes go to the step's draft in the
  Automation draft, which may not be the one they named, and ask whether to
  make the change there. Save only on a clear yes, and then edit as for a
  request that names no draft: read the live revision and save to it. When
  the step has no live revision, read its newest draft instead, not the one
  they named.

Otherwise read the draft when the user asks to change the draft, or when the
file or code they mean is not in the live program. Do not take it from
`listAgentRevisions`: on a team with Automation revisions the listing can hold
a build left over from a discarded Automation draft, and saving to it brings
its old program back. Ask the server which draft a save lands on: send
`updateRevision` to the live revision with its `config` unchanged,
`expected_config_hash` set to its `config_hash`, and `require_draft: true`.
Never send it without `expected_config_hash`: the save would then replace the
draft with the live program instead of being refused. A 409 `revision_config_changed` names
the draft in `build_id`; read it with `getRevision` and `getCodeStepFile`. A
success means the draft holds the live program, and the response's `build` is
that draft.

When the step has no live revision (it was never made live), read its draft
from `listAgentRevisions` with `status: "draft"` and `config: "full"`: the
newest, or the one the user named when the Automation has no revisions (as
above). On a team with Automation revisions such a draft
can be left over from a discarded Automation draft, and saving it adds the step
to the Automation's open draft. Unless the user is editing the step in an
Automation draft right now, ask whether it belongs there, and save only on a
clear yes.

When the page path has a `revision` query, the user has that Automation
revision selected: pass its id as `selected_automation_revision_id` on every
`updateRevision`, retries included. Do not invent the id.

**A file too large for chat.** If chat refuses a file as over its character
limit, do not retry it. For an inline step, `main.py` is `source.code`, already
in hand. For a multi-file step there is no smaller read: tell the user that
file is too large to edit here and to change it in the builder.

**A result cut short is not the file.** A tool result over about 20 KB comes
back shortened, with its middle left out: it says the output was truncated
(`Warning: truncated output` on the harness) and names a file that holds the
whole response. Never build, upload or check a file from the shortened text.
The saved file holds the response as JSON on a single line, too long for the
read tool: either the response itself, or a list of text blocks that carry it
as a string. Take the content out with the shell and work from that:

```bash
unwrap='if type == "array" then map(.text // empty) | join("") | fromjson else . end'
jq -je "$unwrap | .file.content | strings" <saved file> > helpers.py                       # getCodeStepFile
jq -je "$unwrap | .builds[0].config.data.source.code | strings" <saved file> > main.py     # listAgentRevisions, inline step
jq -je "$unwrap | .build.config.data.source.code | strings" <saved file> > main.py         # getRevision, inline step
```

`-j` writes the text exactly, with no added newline. `-e` with `strings` makes
the command fail, instead of writing an empty file, when the field is not
there: stop if it fails. Then read the written file in parts if it is long.

## 3. Build the new config

Change only `config.data.source`. Keep every other field of the config you
read exactly as it is.

- **Change the program of an inline step:** put the new program in
  `source.code`. It must stay under 128 KB.
- **Change one file of a multi-file step:** `uploadCodeStepFile` with the
  step's `agent_id` and the file's full new content. Replace that file's entry
  with its `path` and the `sha256` and `sizeBytes` the upload returned. Leave
  the other entries as they are.
- **Add a file to a multi-file step:** upload it and add its entry.
- **Add a second file to an inline step:** write the new `main.py` (start
  from `source.code` and apply the change, such as importing a helper you move
  out and deleting it from `main.py`), upload it and the new file, then
  replace the source with
  `{ kind: "files", startCommand: "python main.py", bundle: { bucket, files } }`
  holding both entries.
- **Remove a file:** drop its entry.

Every file you upload is its complete new content. Uploading alone changes
nothing; a file is part of the program only once its entry is saved. There is
one file store, so the `bucket` an upload returns is the bundle's `bucket`. If
it is not, the files already in the bundle cannot be read or kept: stop and
tell the user, and do not save.

Keep the entry file. A program run with `python main.py` must keep `main.py`. A
program with its own `startCommand` must keep the file that command names. A
program holds at most 200 files, each up to 128 KB, 4 MB in total.

## 4. Save

Call `updateRevision` on the revision you read, with the whole new `config`,
`expected_config_hash` set to the `config_hash` you read, and
`require_draft: true`. Send no `handoverTargetIds`; a code step has none, and
leaving them out keeps the stored ones.

With `require_draft`, the save lands on the step's draft: the open one, or a
new one copied from the live revision when there is none. The response's
`build` is that draft. Keep its `id`; it is the draft you name to the user.

- **409 with code `revision_config_changed`:** the draft holds changes the
  revision you read does not, or someone saved it after your read. Nothing was
  saved. The refusal's `build_id` is the draft; when you saved to a draft the
  user named and `build_id` is another one, stop instead and tell the user.
  Otherwise read it (`getRevision` for its config and `config_hash`,
  `getCodeStepFile` for each file you change or need), apply your change to what it holds now, upload again any file whose
  content differs, and save to that `build_id` with its `config_hash`. If the
  other change touched the same lines, tell the user what it changed and check
  your change still makes sense before you save. Never retry the old config,
  and never drop `expected_config_hash` to get past the refusal.
- **409 with code `revision_generation_pending`:** a generation on the draft
  is running or waiting for review in the builder, and discarding it would
  erase your save. Tell the user to keep or discard it there first, then try
  again.
- **409 with code `revision_not_draft`:** the draft was made live during the
  save, or the save went to a revision that is not a draft without both the
  config and `expected_config_hash`. Go back to step 2, read the live revision
  again, and save with both.
- **Any other refusal:** quote it to the user. Do not work around it.

## 5. Report

The save response holds the saved config. Check that its `source` holds the
code or the file entries (with the upload's `sha256`) you sent; there is no
need to read the files back. Then tell the user, briefly:

- what changed, with only the changed lines of each file, not the whole
  program;
- that it is saved to the draft of the step, named and linked, and is not
  live yet;
- the value you picked, when the user gave none.

Do not start a Run to test the draft: `startRun` runs the live revision. If the
user wants to try the change first, they run the draft from the step's page.

## 6. Going live

Going live is the user's call: they press `Make active` on the step's page, or
ask you to. Say that in one sentence. Do not work out which kind of team it is
just to say it.

When the user asks you to make it live, first check whether the step's
Automation uses revisions, as step 2 does: the step has an `automation_id` and
`getAutomation` shows `has_draft: true` or a `live_revision_number`.
`has_draft: true` alone does not show that this step's draft is in the
Automation draft: the open Automation draft can hold another draft of the step,
or none.

Then check whether the draft is live already: `listAgentRevisions` with
`status: "live"` and `limit: 1`. If its `id` is the draft's, activating an
Automation draft made it live: say so, and stop.

- **You saved this draft in this conversation, on an Automation with
  revisions:** the save put it in the Automation draft, since every save there
  lands in it. Do not call `promoteRevision`. It would make only this step
  live and leave the Automation's draft on an outdated base, which refuses the
  next edit until the user discards it. The user makes the draft active with
  `Make active` on the step's or the Automation's page, and that makes
  everything in the draft live with it. Say so, and ask them to check the
  change is still in the step there before they press it: someone can
  replace the Automation draft after your save. If `getAutomation` now shows
  `has_draft: false`, or the user says they discarded that Automation draft,
  that draft is gone but the step's draft is not: say so. If `getAutomation`
  shows `has_draft: true`, another Automation draft is open: do not call
  `promoteRevision`, and offer to make the change again so it lands there.
  Only when it shows `has_draft: false`, offer either to make the step's draft
  live on its own (the `Activate` card and `promoteRevision`, as under
  **Otherwise**) or to make the change again; after the user picks
  `Activate`, check `getAutomation` once more and promote only if it still
  shows `has_draft: false`.
- **A draft you did not save, on an Automation with revisions and
  `has_draft: true`:** you cannot tell whether the open Automation draft holds
  it. Do not call `promoteRevision` either: it would leave that Automation
  draft on an outdated base. Tell the user to open the step in the Automation
  draft and check the change is there before they press `Make active`, and
  offer to make the change again so it lands there.
- **Otherwise** (no Automation, one without revisions, or one with revisions
  and no open draft): confirm it the way your host's rules for an activation say,
  then call `promoteRevision` on the draft. In Ask Duvo that is the `Activate`
  question card, which the platform requires even when the user has already
  asked: show it at once, with no prose question before it. It quotes the
  step's name and the draft's name exactly as they are named, offers
  `Activate` and `Keep as draft`, and carries `activate:<draft id>` where the
  chat's rules put it (the card's `metadata.source` in the classic chat, the
  question's `id` with `askUserQuestions`). The step's name is the Agent's
  `name` (`getAgent`); a revision's `name` is the draft's, not the step's. The
  draft's name is its `revision_name`, or its `name` when it has none. A card
  that names either wrongly is refused. Promote only after the user picks
  `Activate`.
