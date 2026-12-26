# Get told when something happens

ReavTicket can send a message to your server when a ticket arrives, changes or gets a reply. This is called a webhook.

## Two ways to set it up

- **In the app, on the Business plan.** Choose what to send under **Settings → Integrations → Custom**. These are signed, and you can send a test. See [Connect a tool of your own](../connections/connect-a-tool-of-your-own.md).
- **With the API, on the Pro and Business plans.** Add a webhook for each event with your API key.

## What you can hear about

| Event | When | What's in `data` |
| --- | --- | --- |
| `ticket.created` | A new ticket | The ticket |
| `ticket.updated` | The status, priority, assignee, subject or tags changed | The ticket |
| `ticket.status_changed` | The status changed | The ticket, with `previous_status` |
| `ticket.assigned` | Someone was assigned | The ticket |
| `ticket.resolved` | It was resolved | The ticket |
| `ticket.closed` | It was closed | The ticket |
| `ticket.customer_replied` | The customer replied | The message, with its `ticket` |
| `ticket.replied` | Your team or AI replied | The message, with its `ticket` |
| `contact.created` | A new contact | The contact |

One change can send more than one event. Resolving a ticket sends `ticket.updated`, `ticket.status_changed` and `ticket.resolved`.

## What you get

Each event is a POST with JSON. The `X-ReavTicket-Event` header names the event too.

```json
{
  "event": "ticket.created",
  "data": {
    "id": "01jf3k8c2q9x7v5n4m3b2a1z0y",
    "subject": "Order missing",
    "status": "open"
  },
  "timestamp": "2026-12-17T09:30:01+00:00"
}
```

This example is shortened. `data` has everything the API gives for that ticket, message or contact, as it is when we send it. A test from the app also has `"test": true` and made-up data.

Answer with a 2xx status within 10 seconds. If your server answers with a 5xx error, we try twice more.

<Tip>
To stop a webhook made with the API, answer `410` or delete it.
</Tip>

## Check that it came from ReavTicket

Webhooks set up in the app have an `X-ReavTicket-Signature` header. Make the same signature from the body, exactly as it arrived, and your **Signing key**. Then compare the two.

```js
import { createHmac, timingSafeEqual } from 'node:crypto';

export function isFromReavTicket(rawBody, header, signingKey) {
  const expected = 'sha256=' + createHmac('sha256', signingKey).update(rawBody).digest('hex');
  const a = Buffer.from(expected);
  const b = Buffer.from(header ?? '');
  return a.length === b.length && timingSafeEqual(a, b);
}
```

Webhooks made with the API aren't signed.
