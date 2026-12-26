# Show your own customer data on tickets

Bring in what you know about your customers, such as their company or plan. The right details then appear on each ticket.

<Note>
Custom Data is on the Business plan. Owners and admins can set it up.
</Note>

## Make a collection

A collection is a list of one kind of thing, such as companies.

1. Go to **Custom Data** in the sidebar and select **New Collection**.
2. Give it a name, such as "Companies".
3. Turn on **Auto-match to tickets** and choose what to match on:
   - **Customer Email** for details about one person
   - **Email Domain** for details about a company, so everyone at `acme.com` gets the same record
4. Select **Create**.

## Fill it

You can import a list, or select **Add Record** to add one at a time.

To import, choose a CSV file or paste your data. The first row must hold the column names. Then match each column to a field, or skip the ones you don't need.

Mark two fields:

- **Auto-Match:** the field with the email address or domain.
- **Display:** the name shown on the ticket, such as the company name.

## Use it on a ticket

Matching records appear in the panel on the right. You can also link one yourself by searching for it.

## Keep it up to date

A collection can follow a ClickUp list, so you don't have to import it again. Connect ClickUp first: see [Create ClickUp tasks from tickets](create-clickup-tasks.md).
