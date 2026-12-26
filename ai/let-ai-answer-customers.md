# Let AI answer customers

AI can answer common questions by itself, within limits you set. It's off until you make a rule for it.

<Note>
This is on the Pro and Business plans, and uses [AI credits](understand-ai-credits.md). Owners and admins can set it up.
</Note>

## Prepare what AI knows

AI answers from two things:

- the **saved replies** you share with your team
- your answers on similar tickets that are **Resolved** or **Closed**

So first write saved replies for the questions you get most. See [Save replies you use often](../working-faster/save-replies-you-use-often.md).

## Set it up

1. Go to **Automations** and select **Create rule**.
2. Choose **When a ticket is created**, or **When a ticket receives a reply** to have AI carry on the conversation.
3. Add a condition, so AI only answers some tickets. For example, **Ticket title or body** **contains** `password`.
4. Turn on **Reply with AI** and choose **Draft for review**.
5. Under **Hand off to**, choose who takes over when AI can't help.
6. Select **Save rule**.

## Check its drafts

A draft appears on the ticket as **AI draft (only your team sees this)**. It says how confident AI is, and why. Select **Send to customer** if it's good, or **Copy text** to change it first.

## Let it send by itself

When you're happy with the drafts, edit the rule and choose **Send automatically**. Set how confident AI must be. Below that, the answer waits as a draft.

Every answer AI sends says that AI wrote it, and that the customer can reply to get a person.

## When a person takes over

AI hands the ticket to your team when:

- the customer asks for a person, or is angry
- it's about refunds, a billing dispute, legal or security matters
- your saved replies and past tickets don't cover the question
- AI has already answered three times in a row

The ticket gets the tag `needs-human`. If nobody has it yet, it's assigned to the person you chose under **Hand off to**.

AI never answers tickets marked as spam, or tickets your team opened for a customer.
