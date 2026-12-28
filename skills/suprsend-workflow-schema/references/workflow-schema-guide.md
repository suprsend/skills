# Workflow Schema Guide

Create, understand, and modify SuprSend workflows using the JSON schema.

**Schema URL:** `https://schema.suprsend.com/workflow/v1/schema.json`

## Workflow Structure

A workflow JSON has top-level metadata and a `tree` containing an array of `nodes`. Nodes execute sequentially in the order they appear in the array.

```json
{
  "$schema": "https://schema.suprsend.com/workflow/v1/schema.json",
  "name": "payment-reminder",
  "description": "Send payment reminder with escalation",
  "category": "billing",
  "trigger_type": "event",
  "trigger_events": ["payment_due"],
  "tree": {
    "nodes": [
      { "node_type": "delay", "properties": { "delay_type": "fixed", "value": "1h" } },
      { "node_type": "send_email", "properties": { "template": "payment-reminder-email" } }
    ]
  }
}
```

## Top-Level Properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| $schema | string | No |  |
| name | string | Yes | Workflow name |
| description | string \| null | No | Workflow description |
| category | string | Yes | Preference category slug |
| trigger_type | string | Yes | trigger type |
| trigger_events | array \| null | No | Array of event names that can trigger this workflow. $GEOFENCE_ENTERED and $GEOFENCE_EXITED each must be the only event, and geofence_match is then required. No other name may start with $GEOFENCE_. |
| geofence_match | any | No |  |
| tags | array \| null | No | optional tags for workflow |
| ratelimit | object \| null | No | ratelimit for a workflow/recipient. [count=2 in window=30d] |
| conditions | array \| null | No | trigger workflow only if these conditions satisfy |
| override_recipients_type | string \| null | No | override recipients using trigger payload. (applicable only if trigger_type=event) |
| override_recipients_user_expr | string \| null | No | a jq-expression to evaluate new recipients of type user (if override_recipients_type=user) |
| override_recipients_single_object_fields_expr | object \| null | No | overrides original recipient with an object. object-type and id are evaluated using jq-expr (if override_recipients_type=single_object_fields) |
| override_actor_user_expr | string \| null | No | a jq-expression to evaluate actor. (applicable only if trigger_type=event) |
| override_tenant_expr | string \| null | No | a jq-expression to evaluate tenant. (applicable only if trigger_type=event) |
| cancellation_key | string \| null | No | JSONNET expression evaluated at trigger time to set a cancellation key for this workflow run |
| tree | object | Yes |  |

### Required fields

- `name`, `category`, `trigger_type`, `tree`
- When `trigger_type` is `"event"`, `trigger_events` is also required
- `category` must be the slug of a **published** notification category in the workspace; otherwise the save fails with `{"category": "'<slug>' not found"}`. The slugs in this guide (`billing`, `collaboration`, …) are placeholders — use an existing one.
- `ratelimit` (optional): `count` is an integer 1–100; `sliding_window` follows the [Duration Format](#duration-format) rules.

### Trigger type values

- `event`
- `api`

### Recipient overrides

For `trigger_type=event` workflows, the workflow's recipient, actor, and tenant can be re-derived from the event payload at trigger time. This is the standard pattern when the user who initiates the event is not the one who should receive the notification (for example: `comment_added` events where the actor commented and the recipient is the resource owner). See the [Override Recipient docs page](https://docs.suprsend.com/docs/override-recipient-list) for the full reference.

| Field | When to use |
| --- | --- |
| `override_recipients_type: "user"` + `override_recipients_user_expr` | Re-point recipient to a user identified by a jq-expression against the event payload (e.g., `.recipient` or `.resource.owner_id`). |
| `override_recipients_type: "single_object_fields"` + `override_recipients_single_object_fields_expr` | Re-point recipient to an object (object_type + id) identified by jq-expressions. |
| `override_actor_user_expr` | Re-derive the actor from event payload. |
| `override_tenant_expr` | Re-derive the tenant from event payload. |

**Constraint:** All `override_*` fields apply only when `trigger_type=event`. They are ignored on API-triggered workflows.

**Scope:** These fields re-point the *entire* workflow run. They cannot send some nodes to recipient A and others to recipient B in the same run — for that, use [`invokeworkflow`](node-invoke-workflow.md).

#### Example: notify the resource owner, not the commenter

```json
{
  "$schema": "https://schema.suprsend.com/workflow/v1/schema.json",
  "name": "comment-added-owner-notice",
  "category": "collaboration",
  "trigger_type": "event",
  "trigger_events": ["comment_added"],
  "override_recipients_type": "user",
  "override_recipients_user_expr": ".resource.owner_id",
  "override_actor_user_expr": ".commenter_id",
  "tree": {
    "nodes": [
      { "node_type": "send_email", "properties": { "template": "comment-added-owner" } }
    ]
  }
}
```

## Node Types

Every node in the `tree.nodes` array has a `node_type` field. Valid types:

- `delay`
- `timewindow`
- `batch`
- `digest`
- `httpapi_webhook`
- `httpapi_fetch`
- `send_multi_channel`
- `send_smart_channel_routing`
- `send_mobile_push`
- `send_email`
- `send_sms`
- `send_whatsapp`
- `send_inbox`
- `send_webpush`
- `send_slack`
- `send_ms_teams`
- `transform`
- `invokeworkflow`
- `cancelworkflow`
- `userupdate`
- `subscriberlistoperation_adduser`
- `subscriberlistoperation_removeuser`
- `objectoperation_addsubscription`
- `objectoperation_removesubscription`
- `branch`
- `branch_waituntil`

### Common node fields

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| node_type | string | Yes | The type of the Node |
| name | string \| null | No | The name of the Node |
| description | string \| null | No | Node Description |
| ref | string \| null | No | ref of the Node. Must be unique within a workflow across all nodes and branches |
| properties | object \| null | Yes |  |
| branches | array | No |  |

## How Nodes Connect

- Nodes in the `tree.nodes` array execute **sequentially** from first to last.
- **Branch nodes** (`branch`, `branch_waituntil`) contain a `branches` array. Each branch has its own `nodes` array for the sub-workflow within that branch.
- Only **one** branch runs: the first whose conditions match (in order), else the default branch. After its nodes finish, execution continues with the next node in the parent array — for every branch. To stop a path, put the follow-on nodes inside the branches that should continue instead of after the branch node.
- Every workflow must include at least one action node: delivery (`send_*`), HTTP API, list operation, object operation, `userupdate`, `invokeworkflow`, or `cancelworkflow`.

## Common Workflow Patterns

### Simple: delay then send

```json
{
  "tree": {
    "nodes": [
      { "node_type": "delay", "properties": { "delay_type": "fixed", "value": "1h" } },
      { "node_type": "send_email", "properties": { "template": "reminder-email" } }
    ]
  }
}
```

### Batch + transform + send (aggregate notifications)

```json
{
  "tree": {
    "nodes": [
      { "node_type": "batch", "properties": { "mode": "accumulate_all", "window_type": "fixed", "fixed_window": "1h" } },
      { "node_type": "transform", "properties": { "variables": [{ "key": "summary", "value_lang": "handlebars", "value": "You have {{$batched_events_count}} new updates" }] } },
      { "node_type": "send_multi_channel", "properties": { "template": "activity-digest", "channels": ["email", "inbox"] } }
    ]
  }
}
```

### Conditional branching (route by user segment)

```json
{
  "tree": {
    "nodes": [
      {
        "node_type": "branch",
        "properties": {},
        "branches": [
          {
            "name": "VIP users", "is_default": false,
            "conditions": [{ "type": "expression_v1", "expression_v1": { "op": "AND", "args": [{ "variable_ns": "$recipient", "variable": "plan", "op": "==", "value": "\"enterprise\"" }] } }],
            "nodes": [{ "node_type": "send_smart_channel_routing", "properties": { "template": "vip-alert", "success": "seen" } }]
          },
          {
            "name": "Default", "is_default": true,
            "conditions": [],
            "nodes": [{ "node_type": "send_email", "properties": { "template": "standard-alert" } }]
          }
        ]
      }
    ]
  }
}
```

### Wait-until reminder loop (send if user hasn't acted)

```json
{
  "tree": {
    "nodes": [
      { "node_type": "send_email", "properties": { "template": "payment-due" } },
      {
        "node_type": "branch_waituntil",
        "properties": {},
        "branches": [
          {
            "name": "Payment received", "is_default": false,
            "conditions": [{ "type": "future_event", "event_name": "payment_completed", "event_conditions": [] }],
            "nodes": []
          },
          {
            "name": "Timeout", "is_default": true,
            "conditions": [{ "type": "delay", "delay_properties": { "delay_type": "fixed", "value": "2d" } }],
            "nodes": [{ "node_type": "send_email", "properties": { "template": "payment-overdue" } }]
          }
        ]
      }
    ]
  }
}
```

## Duration Format

Used by fixed delay `value`, fixed `relative_to.offset_value`, the wait-until timeout's fixed delay, batch `fixed_window`, the send node's `ttl_value`, and the workflow `ratelimit.sliding_window`.

Pattern: `^(\d+[dhms])+$` — but the pattern alone is not enough. On save the value is also rejected unless:

- **hours are 0–23, minutes 0–59, seconds 0–59** — roll over into the next unit: write `2d`, not `48h`; `1h30m`, not `90m`; `2d12h`, not `1d36h`;
- the total is **greater than 0** (`0s` is rejected) and **at most 90 days** (`90d`);
- there are **no spaces** between units (`1h 30m` is rejected).

Valid: `30s`, `5m`, `1h30m`, `2d`, `1d12h30m`, `90d`. Rejected: `48h`, `90m`, `36h`, `1d36h`, `0s`, `91d`.

Dynamic values (jq-expressions resolved at run time) are not checked on save.

## Condition Expressions

Conditions use the `expression_v1` format. `expression_v1.op` is always `"AND"` — all `args` must match. For OR, add multiple objects to the `conditions` array (each is OR'd). Limits (rejected on save): 10 `args` per `expression_v1`, 10 conditions per branch, `variable` and `value` at most 512 characters each.

```json
{
  "type": "expression_v1",
  "expression_v1": {
    "op": "AND",
    "args": [
      { "variable": "amount", "op": ">=", "value": "100" },
      { "variable_ns": "$recipient", "variable": "plan", "op": "==", "value": "\"premium\"" }
    ]
  }
}
```

`value` is parsed as an expression: wrap string literals in escaped quotes (`"\"premium\""`). Numbers (`"100"`), `true` / `false`, `null`, and arrays (`"[\"a\", \"b\"]"`) can be bare; a bare word such as `"premium"` is read as a **variable path** in the trigger payload, not a string.

- **`EMPTY` / `NON_EMPTY`** (no `value` needed): `EMPTY` is true when the key is missing or is `null`, `""`, `false`, `0`, `[]` or `{}`. So `NON_EMPTY` is **false** for `0` and `false` — use `==` / `!=` to test numbers and booleans.
- **`ARRAY_INTERSECTS` / `NOT_ARRAY_INTERSECTS`**: write `value` as an array literal, e.g. `"[\"admin\", \"owner\"]"` (or a variable holding an array). A comma-separated string like `"\"admin,owner\""` is not split.
- **Tenant custom properties**: on the left use `"variable_ns": "$tenant"`, `"variable": "properties.<key>"`; inside `value` write `$tenant.properties.<key>`. A bare `properties.<key>` in `value` reads the **trigger payload**, not the tenant.

### Variable namespaces

| Namespace | Data Source |
|---|---|
| *(empty string)* | Trigger payload plus outputs of earlier nodes (transform variables, fetch `output_key`); after a batch/digest also `$batched_events`, `$batched_events_count`, `$batch_key` |
| `$actor` | Properties of the user who performed the action |
| `$recipient` | Properties of the user receiving the notification |
| `$tenant` | Properties of the tenant (`$brand` is the legacy alias — don't emit it). Custom properties: `variable: "properties.<key>"` |
| `$organization` | Organization-level properties |
| `$category` | The workflow category's `properties.<key>` or `digest_schedule.<key>` (branch node only) |
| `$ref` | Output of an earlier send node, set via `ref` — e.g. `message_status` with `IS` / `IS_NOT` and `$message.delivered` / `seen` / `clicked` / `delivery_failed` (branch node only) |
| `$future_event` | Properties of the awaited event (wait-until `event_conditions` only) |

### Comparison operators

- `==`
- `!=`
- `>`
- `>=`
- `<`
- `<=`
- `EMPTY`
- `NON_EMPTY`
- `CONTAINS`
- `NOT_CONTAINS`
- `ARRAY_INTERSECTS`
- `NOT_ARRAY_INTERSECTS`
- `DATETIME_EQUALS`
- `DATETIME_LT`
- `DATETIME_GT`

## Validation Rules

- Every workflow must have `name`, `category`, `trigger_type`, and `tree`
- The tree must contain at least one action node: delivery (`send_*`), HTTP API, list operation, object operation, `userupdate`, `invokeworkflow`, or `cancelworkflow`. There is no rule about which node comes last.
- `tree.nodes` holds at most 25 top-level nodes in the published JSON schema (nested branch nodes aren't counted, and the API doesn't enforce it on save)
- Every branch node has exactly one default branch (`is_default: true`) as the last item. For `branch` its conditions are empty (`"conditions": []`); for `branch_waituntil` it holds **exactly one** `type: "delay"` condition (the timeout)
- Branch names must be unique within a branch node
- `branch_waituntil` must have exactly 2 branches: one condition branch and one timeout (default) branch
- `trigger_events` must not include any wait-until event or delivery success event used in the same workflow (checked at publish, not on save; the success-event check is currently skipped when the workflow also has a wait-until event, so don't rely on it)
- Node `ref` values must be unique across the entire workflow (nodes and branches), match `^[a-zA-Z_][a-zA-Z0-9_]*$` and be at most 64 characters — like a variable name: `welcome_email`, not `welcome-email`
- `category` must be an existing published category slug; durations must follow the [Duration Format](#duration-format) rules

## Schema References

| Schema | URL |
|---|---|
| Main workflow | `https://schema.suprsend.com/workflow/v1/schema.json` |
| Tree / nodes | `https://schema.suprsend.com/workflow/v1/tree_schema.json` |
| Fragments | `https://schema.suprsend.com/workflow/v1/fragment_schema.json` |
| Send nodes | `https://schema.suprsend.com/workflow/v1/node_send_schema.json` |
| Branch nodes | `https://schema.suprsend.com/workflow/v1/node_branch_schema.json` |
| Batch node | `https://schema.suprsend.com/workflow/v1/node_batch_schema.json` |
| Digest node | `https://schema.suprsend.com/workflow/v1/node_digest_schema.json` |
| Time window | `https://schema.suprsend.com/workflow/v1/node_timewindow_schema.json` |
| HTTP API nodes | `https://schema.suprsend.com/workflow/v1/node_httpapi_schema.json` |
| Other functions | `https://schema.suprsend.com/workflow/v1/node_other_funcs_schema.json` |
| List operations | `https://schema.suprsend.com/workflow/v1/node_subscriberlistoperation_schema.json` |
| Object operations | `https://schema.suprsend.com/workflow/v1/node_objectoperation_schema.json` |
