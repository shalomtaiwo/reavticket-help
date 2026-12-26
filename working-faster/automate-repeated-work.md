# Automate repeated work

Automations sort tickets for you. A rule says: when this happens, and the ticket looks like this, do that.

<Note>
Automations are on the Starter plan (1 rule), Pro (10) and Business (50). Owners and admins can change them.
</Note>

## Make a rule

Say you want every question about invoices to go to your billing team.

1. Go to **Automations** in the sidebar and select **Create rule**.
2. Give it a name, such as "Billing questions".
3. Choose when it runs: **When a ticket is created**.
4. Add a condition: **Ticket title or body** **contains** `invoice`.
5. Turn on **Route to team inbox** and choose your billing inbox.
6. Read the **Rule summary**, then select **Save rule**.

It works on tickets from now on, not on ones you already have.

## When a rule can run

- When a ticket is created
- When a ticket is updated
- When a ticket receives a reply

## What it can look for

The ticket's title or text, the customer's name or email, the priority, the channel it came from, its tags, and the request form with its answers.

Select **Add condition** for more. Choose **AND** if all of them must be true, or **OR** if one is enough. A rule with no filled-in condition does nothing.

## What it can do

- Assign the ticket to someone
- Move it to a team inbox
- Set its category, priority or status
- Add tags
- Answer with AI, on the Pro and Business plans

## Let AI answer

Turn on **Reply with AI** in a rule, then choose what it does:

- **Draft for review:** AI writes an answer that only your team sees, and someone sends it.
- **Send automatically:** AI answers the customer when it's confident enough. You choose how confident.

If AI is unsure, or the customer asks for a person, the ticket gets the tag `needs-human`, and goes to the person you choose under **Hand off to**.

<Tip>
Start with **Draft for review**. Read the drafts for a week or two before you let AI send anything by itself.
</Tip>

## Pause or delete a rule

In **Automations**, use the switch beside a rule to pause it, or select **Delete** to remove it. When several rules match a ticket, the oldest one runs first.
