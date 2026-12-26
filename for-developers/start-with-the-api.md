# Start with the API

Read and change tickets, messages and contacts from your own code.

<Note>
The API is on the Pro and Business plans. An owner or admin has to make the key.
</Note>

## Make your first request

1. [Make an API key](../connections/use-zapier-and-the-api.md).
2. Send it with every request, as a bearer token:

```bash
curl https://api.reavticket.com/api/v1/me \
  -H "Authorization: Bearer rt_your_key"
```

The answer names your workspace, so you know the key works.

<Warning>
Use the key only on your own server. Never put it in a website or an app that other people can open.
</Warning>

## What answers look like

- Requests and answers are JSON. Times are in UTC, such as `2026-12-17T09:30:00+00:00`.
- The result is in `data`.
- Long lists come in pages, with `meta` beside `data`. Ask for the next one with `?page=2` while `has_more` is `true`. A page holds 25, or up to 100 with `per_page`.

## When something goes wrong

| Status | What it means |
| --- | --- |
| 401 | The key is missing, wrong or deleted, or the person who made it is no longer an owner or admin. |
| 402 | Your plan doesn't include the API. |
| 403 | The workspace is suspended. |
| 404 | Nothing with that id is in your workspace. |
| 422 | Something in the request isn't valid. `message` says what, and `errors` lists each field. |
| 429 | Too many requests. You can make 120 a minute. Wait a little and try again. |

## Next

- Every request is described in the **ReavTicket API** reference.
- [Get told when something happens](get-told-when-something-happens.md) instead of asking again and again.
