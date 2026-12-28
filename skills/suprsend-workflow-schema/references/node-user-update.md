# Update User Profile Node

**Schema `node_type`:** `userupdate`

## Verified behaviour (overrides the docs below)

- **Updates users only.** If the selected actor / recipient is an object, the node fails (logged; the run continues).

## Documentation

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.suprsend.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---


# Update User Profile

> Use the update user profile node to set attributes, channels, or properties on a recipient inside a workflow based on events, conditions, or fetched data.

Use this node to update recipient or actor profile within the workflow. Common use cases include fetching data during the workflow to update the user profile or updating the profile when a user successfully completes a step. For instance, during onboarding, when a user completes a step, you can update their `%completion` in the profile and later use it in workflow condition or template content.

This functionality is especially powerful for event-based systems. If all updates, including user profile updates, are sent as events from your product or a third-party system, you can skip writing custom user update APIs in your codebase. Simply send events to SuprSend, and let the workflow handle user profile updation.


### Property JSON

User properties are passed in [JSONNET](https://jsonnet.org/ref/language.html) format. You can pass static or dynamic properties. Dynamic properties can refer to all data available at the node's input, including the ones added during workflow execution. for example, if a profile update node follows a batch, fetch, or webhook node, it can access data modified or added by those nodes. The following data types are supported:

| Data Type | Referring in JSONNET | Description |
| - | - | - |
| Input Payload | pass as `data.<property_key>` | This includes the data from your trigger payload and any data modified or added by nodes such as data transform, batch/digest, or webhook/fetch nodes before user update node. |
| Actor | pass as `data["$actor"].<property_key>` | Actor properties. In case of event trigger, `distinct_id` works both as actor and recipient and for inline workflow trigger, it is the `distinct_id` in actor object. |
| Recipient | pass as `data["$recipient"].<property_key>` | Recipient properties. It is the `distinct_id` in your event trigger or the key value defined in [override recipient](https://docs.suprsend.com/docs/override-recipient-list.md) field. For inline workflow trigger, it is the `distinct_id` in recipient object. |
| Tenant | pass as`data["$tenant"].<property_key>` | Tenant properties corresponding to the tenant_id passed in workflow trigger. |

***

## Schema Properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| user_selection | string | Yes | select which user to update |
| properties | string | Yes | JSONNET script that at runtime evaluates to a map/dictionary |

### User selection values

- `actor`
- `recipient`

## Example

```json
{
  "node_type": "userupdate",
  "properties": {
    "user_selection": "recipient",
    "properties": "{ onboarding_complete: true, last_workflow_run: data.timestamp }"
  }
}
```
