# See payments from Stripe

See a customer's subscription beside their ticket, so you don't have to look it up when they ask about a bill.

<Note>
Stripe is on the Pro and Business plans. Owners and admins can connect it.
</Note>

## Connect it

1. In Stripe, find your API keys and copy a secret key.
2. In ReavTicket, go to **Settings → Integrations** and open **Stripe**.
3. Turn on **Enable Stripe** and paste the key into **Stripe Secret Key**.
4. Select **Save**, then **Test Connection**.

The key is stored securely, and your team can't read it back.

## Use it

Open a ticket. If the customer's email address matches a customer in Stripe, their subscriptions appear in the panel on the right. Open them in Stripe for more.

If nothing shows, they may pay with a different email address.
