# Open tickets from your own tool

Turn a form, an order system or a script into a source of tickets, without an API key.

<Note>
This is on the Business plan. An owner or admin makes the address and key first: see [Connect a tool of your own](../connections/connect-a-tool-of-your-own.md).
</Note>

## Send a ticket

Send a POST with JSON to your **Address**, with your **Key** in the `X-Webhook-Token` header:

```bash
curl https://api.reavticket.com/api/hooks/YOUR_ID \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Token: YOUR_KEY" \
  -d '{"subject": "Broken lamp", "message": "It arrived cracked.", "email": "pat@example.com"}'
```

| Field | | |
| --- | --- | --- |
| `subject` | Required | Up to 255 characters |
| `message` | Required | Plain text |
| `email` | Required | The customer's email address |
| `name` | Optional | The customer's name |
| `priority` | Optional | `low`, `medium`, `high` or `urgent` |
| `tags` | Optional | Up to 10 |

The answer has the new ticket's id:

```json
{ "success": true, "ticketId": "01jf3k8c2q9x7v5n4m3b2a1z0y" }
```

You can send 60 a minute.

<Warning>
Send it from your server, not from the web page itself. Anyone can read a key that's in a web page.
</Warning>

## When something goes wrong

| Status | What it means |
| --- | --- |
| 401 | The key is missing or wrong. |
| 404 | The address is wrong, the integration is off or deleted, or your plan no longer includes it. |
| 422 | A field is missing or isn't valid. |
| 429 | Too many at once. Wait a little and try again. |

To read or change tickets as well, [use the API](start-with-the-api.md).
