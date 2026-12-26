# Connect a tool of your own

Tell another tool when something happens in ReavTicket, or let it open tickets for you. You may need help from whoever looks after that tool.

<Note>
Custom integrations are on the Business plan. Owners and admins can set them up.
</Note>

## Send updates out

1. Go to **Settings → Integrations** and open **Custom**.
2. Select **New integration**, then **Send updates out**.
3. Give it a name, and paste the **Web address** where your tool receives updates. It has to start with `https://`.
4. Under **What to send**, choose what your tool should hear about, such as new tickets or replies from customers.
5. Select **Create**, then **Send a test** to check that it arrives.

The **Signing key** lets your tool check that an update really came from ReavTicket. Using it is optional, but safer.

## Let a tool open tickets

1. Select **New integration**, then **Let a tool open tickets**.
2. Give it a name and select **Create**.
3. Copy the **Address** and the **Key** into your tool.

Each ticket needs a subject, a message and the customer's email address. It then works like any other new ticket: your automations run, and the customer is added to your contacts.

<Warning>
Keep the key as safe as a password. Anyone who has it can open tickets in your workspace. If it gets out, delete the integration and make a new one.
</Warning>

## Pause or stop

Use the switch beside an integration to turn it off for a while. To remove it, select **Edit**, then **Delete**. Tickets it opened stay.

## For developers

- [What we send, and how to check it's from us](../for-developers/get-told-when-something-happens.md)
- [How to send a ticket](../for-developers/open-tickets-from-your-own-tool.md)
