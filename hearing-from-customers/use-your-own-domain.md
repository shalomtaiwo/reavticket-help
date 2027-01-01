# Use your own domain

Let customers use your portal at an address you own, like `support.yourcompany.com`, instead of one that ends in reavticket.com. This comes with the Business plan. Owners and admins can set it up.

## Before you start

You need to be able to change the DNS records of your domain. You do that where you bought the domain, or at a service like Cloudflare. If someone else looks after it, copy the records and send them over.

Use a part in front of your domain, such as `support` or `help`. The bare domain, `yourcompany.com`, can't be used. A workspace can have one address at a time.

## Connect your domain

1. Go to **Settings → Portal** and find **Your own domain**.
2. Type the address you want and select **Connect**.
3. Add the two records you see to your domain:
   - The **CNAME** record leads customers to your portal.
   - The **TXT** record shows that the domain is yours.
4. Select **Check now**, or come back later. We keep looking by ourselves.

New records can take from a few minutes to a day to show up.

<Note>
Some providers add your domain to the name for you. There, type `support` instead of `support.yourcompany.com`, and `_reavticket.support` instead of `_reavticket.support.yourcompany.com`.
</Note>

## What the status means

| Status | What's happening |
| --- | --- |
| **Waiting** | We haven't found both records yet, or we're still connecting the address. The page says which |
| **Almost there** | We found them, and are making the address secure. This usually takes a few minutes |
| **Connected** | Customers can use your domain |
| **Problem** | Something needs a look. The page says what |

## What changes when it's connected

- New emails to customers link to your domain.
- Customers can do everything there that they can do in your portal now: send and follow requests, and see orders, Dedicated support and invoices if you use those.
- Your reavticket.com address keeps working, so old links do too. A customer who signed in there signs in once more on your domain.
- Your team still works at **app.reavticket.com**.

## If it stops working

We check your domain all the time. If it stops working, we email owners and admins, and new emails link to your reavticket.com address until it's fixed. Usually a record was changed or deleted, so compare yours with the ones in **Settings → Portal**.

If the address can't be made secure and your domain has CAA records, they need to allow Let's Encrypt and Google Trust Services.

## If you leave the Business plan

Your domain keeps working for 14 days. After that it sends customers to your reavticket.com address for another 90 days. Come back to Business in that time, and it works again without any setup. Your requests, customers and settings aren't touched.

## Remove your domain

1. Go to **Settings → Portal** and select **Remove** under your domain.
2. Delete both records where you manage your domain.

Links to your domain stop working, also those in emails you've already sent. Your portal stays at its reavticket.com address.
