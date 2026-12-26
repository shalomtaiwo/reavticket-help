# Set a ticket's status and priority

Status says whose turn it is. Priority says how soon a ticket needs an answer. You change both in the panel on the right of a ticket.

## Status

| Status | When to use it |
| --- | --- |
| **Open** | It needs a reply from your team. |
| **Waiting** | You're waiting for the customer. |
| **Snoozed** | It can wait until a set time. See [Snooze a ticket](snooze-a-ticket.md). |
| **Resolved** | You think it's solved. |
| **Closed** | It's finished. It leaves your inbox and moves to **Closed**. |

Some changes happen by themselves:

- When you reply to an **Open** ticket, it moves to **Waiting**.
- When a customer replies to a **Snoozed** or **Resolved** ticket, it goes back to **Open**.
- A **Closed** ticket also opens again when the customer replies. On your portal and in the website chat, they can do that for 24 hours. By email, they can reply at any time.
- When a customer replies to a **Waiting** ticket, it goes back to **Open**, unless an admin turned off **Auto-move on user reply** in **Settings → Ticket Settings**.

## Priority

A ticket is **Low**, **Medium**, **High** or **Urgent**. New tickets start as **Medium** unless the request form, an automation or a colleague sets something else.

## Tickets that wait too long

ReavTicket raises the priority of open tickets when a customer has waited too long for a reply:

- **High** after 12 hours
- **Urgent** after 24 hours

It never lowers a priority. You can do that yourself.

Owners and admins can change these times in **Settings → Ticket Settings**, under **High priority threshold** and **Critical priority threshold**. To stop it, turn off **Enable priorities**.
