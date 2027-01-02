# Sign in with a code from your phone

Two-factor sign-in asks for a code from your phone as well as your password or an emailed link. Someone who learns your password still can't get in.

You need an authenticator app, such as Google Authenticator or 1Password. Anyone can turn it on for themselves, on every plan.

## Turn it on

1. Go to **Settings → Profile** and find **Two-factor sign-in**.
2. Select **Turn on**.
3. Scan the square code with your authenticator app. On a phone, or if scanning doesn't work, add the key by hand instead.
4. Type the 6 digits your app shows.
5. Save your recovery codes with **Download** or **Copy**, then select **I've saved them**.

You're signed out on your other devices, and we email you to say it's on.

<Warning>
Keep your recovery codes somewhere safe that isn't your phone. You see them once. Each one works once.
</Warning>

## Sign in with a code

Sign in as usual, then type the 6 digits from your app. Select **Remember this device for 30 days** to skip the code on a computer that's yours.

In the iPhone and Android apps, you type a code when you sign in too. Update the app if it doesn't ask for one. To turn two-factor on or off yourself, use ReavTicket in a browser.

After 5 wrong codes, you wait up to 15 minutes before you can try again.

## Make new recovery codes, or turn it off

Both are in **Settings → Profile**, and both ask for a code first.

- **Make new ones:** the old recovery codes stop working.
- **Forget them**, beside **Remembered devices**: every device asks for a code again.
- **Turn off:** you sign in without a code again. If a workspace needs it, you're asked to set it up again there.

## Need it from your whole team

<Note>
This comes with Starter, Pro and Business. Only owners and admins can do it, and they turn it on for themselves first.
</Note>

1. Go to **Settings → Agents & Roles**. Each person's name shows **Two-factor on** or **Two-factor off**.
2. Under **Two-factor sign-in for everyone**, select **Require it**.
3. Check who doesn't have it yet, then select **Require it** again.

Nobody is locked out. The next time those people open your workspace, they set it up before they go on. New people do the same when they join. It covers your workspace only, not others they're in, and API keys keep working.

To stop, select **Stop requiring it** on the same page. If your paid plan ends, it stays required until you stop it. Changes are in the [audit log](check-the-audit-log.md).

## If you lose your phone

On the code page, select **Use a recovery code** and type one you saved. Then open **Settings → Profile**, turn two-factor off with another recovery code, and set it up on your new phone.

No recovery codes either? Write to support@reavticket.com from the email address of your account. We check that it's you, then turn two-factor off after 24 hours. We email you and the owners and admins of your workspaces first, so nobody can do this behind your back. If you sign in with a code before then, it stays on.

An owner or admin can't do this for you, because your account may also open other companies' workspaces.
