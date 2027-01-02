# Bring your tickets from another system

Move your customers and old tickets to ReavTicket. Your customers don't notice: nobody gets an email about it. Every plan has this, and owners and admins can do it.

## Connect Freshdesk or Crisp

This brings the whole conversation: every message, note and file.

1. Go to **Settings → Import**.
2. Under **Where are they now?**, select **Freshdesk** or **Crisp**.
3. Enter what it asks for. Select **How to find it** if you don't know where that is.
4. Select **Connect Freshdesk** or **Connect Crisp**.

We only read from the other system, and never change anything there. Your key is encrypted, and deleted here when the import is done.

<Note>
On Freshdesk, use the key of someone who sees every ticket. Keys don't work on Freshdesk's Free plan. On Crisp, the owner of the workspace makes the key.
</Note>

## Use CSV files

This works for any system that can save your data as CSV.

1. Go to **Settings → Import** and select the system you're coming from.
2. Drop your files on the page, or select **Choose files**. You can add customers, tickets and messages together, or only some of them.
3. Check that we understood each file. Select **See columns** to change what a column means.
4. Select **Check the files**.

<Warning>
Most systems leave the messages out of their CSV files. Then you get your customers and the list of tickets, but not what was said. CSV files don't bring attachments either.
</Warning>

## Check what we found

Before anything is added, you see how many tickets, customers and companies there are, and what needs a look. For example:

- **An agent isn't in ReavTicket.** Their tickets come in assigned to nobody. To keep them theirs, [invite them](invite-your-team.md) with the same email address first, and then start the import again.
- **Tickets have no customer email.** They come in with the name only.

Then select **Import**. You can close the page. We email you when it's done. Thousands of tickets can take hours, because other systems only let us read so much at a time.

## What to expect afterwards

- Dates, authors, tags, status and priority are kept. Each old ticket shows its number from the other system, and you can search for that number.
- Old tickets aren't counted in **Reports**, don't show up as late, and don't start automations or surveys.
- AI doesn't use them, unless you turn on **Let AI use these old tickets** before you start.
- Customers can see their own old tickets on your portal.

## Bring what's new

Still using the other system for a while? Run the import again later. It adds what's new and nothing twice. A ticket your team has answered in ReavTicket stays as it is.

## Undo an import

1. Go to **Settings → Import**.
2. Under **Earlier imports**, select **Undo**.

You can do this for 30 days. A ticket that you or the customer has written in since stays, and so do customers you've used.
