# Delay Node

**Schema `node_type`:** `delay`

> **Use `delay` only for known time offsets.** A `delay` node is correct when the wait is a fixed duration, a dynamic value from payload, or relative to a timestamp already in the payload. It is the **wrong node** when the wait depends on a real-world event finishing — e.g., *"after completion"*, *"after the call ends"*, *"once the user submits / finishes / pays / confirms"*. In those cases use [`branch_waituntil`](node-wait-until.md) on the completion event. Anchoring a delay to a start time when the user meant *after the event ends* causes downstream sends to fire mid-action, because actions have variable durations.

## Documentation

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.suprsend.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---


# Delay

> Use the delay node in SuprSend workflows to pause execution for a fixed, dynamic, or specific time before moving to the next step for reminders and follow ups.

Delay node halts the workflow for a given time period before moving to the next step. It is best used in case of reminders and re-engagement notifications where you want to bring back user to the product after a period of their last action.

There are 3 types of delay types available: **Fixed** (fixed for all users), **Dynamic** (Passed in trigger payload), Relative (relative to a future timestamp, for example 10 minutes before task due time).

### Fixed

Fixed delay is defined in your workflow form as `xxd xxh xxm xxs` (in workflow JSON: no spaces, hours 0–23, minutes/seconds 0–59, total > 0 and ≤ 90d — e.g. `"value": "2d"`, not `"48h"`) and it delays the workflow for a fixed duration for all users.


Some examples of fixed delay are:

* Sending multiple payment or activity reminders at predetermined intervals. For instance, sending three payment reminders spaced 24 hours apart from the last due date.
* Implementing conditional sends across multiple channels. for example, sending an approval notification via Inbox and scheduling an email to be sent one hour later if the approval is not received. [Smart channel routing](https://docs.suprsend.com/docs/smart-delivery.md) is a better approach to solve this use case.

### Dynamic

In case of dynamic delay, delay duration is computed using the data from trigger payload. Dynamic delays are helpful for reminders where the schedule is dictated by the user or when reminders need to be sent before the event or task due date.


For instance, you might want to send a reminder one day before an interview date. In such scenarios, the reminder schedule can also be user-defined, resulting in variable delays per user. Consider the example of Google Calendar, where each user sets their own reminder schedule for meetings-some opt for reminders 10 minutes before, while others prefer 30 minutes before. Dynamic delays accommodate these individual preferences seamlessly.

You can add duration key as a [JQ-expression](https://jqlang.github.io/jq/manual/). Below are some examples of how to add duration key in JQ format:

* General format for duration key at parent level is `.duration_key`
* If the duration key is a nested event property key like shown below, enter it in the format `.appointment_details.time`

  ```json Trigger Payload theme={"system"}
  properties = {
    "appointment_details": {
      "time": "2024-03-02T20:34:07Z",
      "location": "1775 Stanford Ave, Menlo Park, CA 94025"
    }
  ```

Your duration key variable can be computed to either:

* An ISO-8601 timestamp (for example 2024-03-02T20:34:07Z). A timestamp already in the past gives zero delay (the workflow continues immediately, no error), or
* A relative duration unit, which can be
  * an integer like `50`, considered as duration in seconds.

  * an interval string defined as `xxdxxhxxmxxs`, where d = day, h = hour, m = minutes and s = seconds

> **Warning:**
>
> When the duration key specified is missing, or resolves to an invalid value, workflow execution will stop and corresponding error will be logged in the logs

### Relative

Relative delay is calculated based on a future timestamp. for example, sending a reminder 30 minutes before a task's due time, where `task_due_time` is a key in the trigger payload. It consists of three key components:

* **Interval**: The delay from the future timestamp, formatted as xxdxxhxxmxxs (for example 30m for 30 minutes). This can be:
  * **Fixed** (for example always 30 minutes before).
  * **Dynamic**, where the value is retrieved from the payload (for example in Google Calendar, users can set reminders for 10 or 20 minutes before an event).
* **Before/After**: Determines whether the interval is subtracted (before) or added (after) to the timestamp.
* **Timestamp**: An ISO-8601 format datetime (for example 2024-03-02T20:34:07Z). If timestamp ± interval is already in the past, the delay is zero and the workflow continues immediately (no error).

Dynamic Interval & Timestamp must be passed as a JQ expression. Examples:

* Timestamp at the parent level: `.timestamp`
* If the dynamic interval is set as recipient property: `."$recipient".interval`

> **Note:**
>
> **Disabling or deleting the workflow doesn't stop runs waiting in a delay.** Those runs are already scheduled and still send when the delay ends. This matters most for long delays of days or weeks. To stop them, cancel them with the [Cancel Workflow API](https://docs.suprsend.com/reference/cancel-workflow.md). It only finds runs started in the last 30 days, so runs in a longer delay can't be cancelled after that. See [Disabling a workflow](https://docs.suprsend.com/docs/design-workflow.md#disabling-a-workflow).

***

## Schema Properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| delay_type | string | Yes |  |
| value | string | No |  |
| relative_to | any | No |  |

### Delay type values

- `fixed`
- `dynamic`
- `relative_to`

### Relative-to properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| pivot_expr | string | Yes | jq-expression to calculate the pivot timestamp which when used with offset will give final timestamp |
| offset_type | string | Yes | represents whether offset is to be added/subtracted from pivot timestamp |
| offset_value_type | string | Yes | how to derive the offset value. Will it be fixed value OR derived at runtime using jq-expression |
| offset_value | string | Yes |  |

### Duration format

Pattern: `^(\d+[dhms])+$` — applies to `value` when `delay_type` is `fixed` and to `relative_to.offset_value` when `offset_value_type` is `fixed`. On save, hours must be 0–23, minutes and seconds 0–59, the total > 0 and ≤ 90 days, with no spaces.

Valid: `30s`, `5m`, `1h30m`, `2d12h`. Rejected: `48h` (write `2d`), `90m` (write `1h30m`), `1d36h` (write `2d12h`), `0s`, `1h 30m`. Full rules: [Workflow Schema Guide → Duration Format](workflow-schema-guide.md#duration-format).

### Timestamps in the past

For `dynamic` (ISO-8601 timestamp) and `relative_to` delays, a computed time that is already past gives a **zero delay**: the workflow continues immediately — it is not an error.

## Example

```json
{
  "node_type": "delay",
  "properties": {
    "delay_type": "fixed",
    "value": "1h"
  }
}
```
