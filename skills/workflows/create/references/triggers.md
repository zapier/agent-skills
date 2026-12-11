# Trigger configuration

For a triggered workflow, discover the trigger, its configuration fields, and its field choices with your surface's trigger-discovery tools. Build the trigger configuration from discovered values:

```json
{
  "selected_api": "ExampleCLIAPI@1.2.0",
  "action": "new_row",
  "authentication_id": "connection-id-or-null",
  "params": {}
}
```

`selected_api` is the implementation identifier from the discovered trigger result, never a display name. Send it bare, `@latest`-suffixed, or version-pinned (`<app_key>@<app_version>`); publish resolves it, and the version the publish call returns — and any later version read-back — carries the pinned value. Reuse that pinned value on republishes, so a later publish does not move to a newer app version unnoticed.

Match each trigger parameter's discovered type: array fields must be JSON arrays (`"dow": ["1"]`), string fields plain strings (`"hod": "9:00 AM"`) — a scalar where an array is expected is rejected at publish time with an explicit error. Use `null` or omit `authentication_id` for no-auth triggers; otherwise use the selected trigger connection ID.

Webhooks by Zapier and other catch-hook apps are real triggers. Discover and configure them like any other trigger. Confirm their action key, authentication, and parameters instead of assuming every catch hook is unauthenticated — apps whose claim registers a subscription with the provider commonly require a connection. Webhooks by Zapier itself is no-auth (`authentication_id: null`) with empty `params` and exposes `hook_v2` (parsed payload, the common default) and `hook_raw` (raw body and headers, 2MB max); confirm the key via discovery — that pair is specific to it, not a shared pattern. A catch hook has no record to sample: type the fields the request says the sender will post.
