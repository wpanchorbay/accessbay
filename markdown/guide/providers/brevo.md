---
title: "Brevo"
description: "How to connect Brevo (formerly Sendinblue) to AccessBay - authenticate a domain, create an API key, fill in the form and set up delivery events."
---
Brevo was called Sendinblue before.

## Before you start

In Brevo, authenticate your sending domain. Brevo asks for these DNS records:

- a TXT record with the Brevo code,
- DKIM, as one TXT record or two CNAME records,
- a DMARC TXT record.

SPF and MX records are not required for this. The free plan allows up to 300 emails a day once Brevo has approved your
account. See [Brevo's pricing](https://www.brevo.com/pricing/).

## Get the key

1. In Brevo, go to Settings > SMTP & API > **API keys**.
2. Select **Generate a new API key**, name it, and copy it. Brevo shows it once.
3. On the permissions screen, give the key only what it needs:

   | Brevo permission | Setting | Why |
   |---|---|---|
   | Transactional email | **All** | Required. This is what sends. |
   | Webhooks | Read/write | Needed for the **Connect webhook** button, which sets up delivery events for you. Without it, use the manual steps below. |
   | Everything else (contacts, campaigns, SMS, WhatsApp, deals, conversations, ecommerce, Account and so on) | **None** | Not needed. **Test connection** works without Account. |

   Least privilege is the point: if a send-only key leaks, it can't read your contacts or change your account. One key
   can carry several permissions, but give it as few as you can.

Brevo may also limit which IP addresses can use a key. If the test fails with an "unrecognised IP" message, look at
Brevo's security settings and allow your server's address.

## Fill in AccessBay

Go to Settings > Email providers, select **Add provider** and pick **Brevo**.

| AccessBay field | Where the value comes from |
|---|---|
| Name | Any name you like. |
| From address | An address on the authenticated domain, or a verified sender. |
| API key | The key from "Get the key". |
| Webhook bearer token | Filled in for you by **Connect webhook**. For the manual steps, select **Generate** to make one, then copy it into Brevo as the webhook's bearer authentication. Leave empty if you skip webhooks. |

**Test connection** checks the key against your Brevo account. It sends no email.

## Delivery events (webhook)

Brevo sends events such as delivered, soft bounce, hard bounce, spam, blocked, invalid, deferred and error.

### Connect it from AccessBay

1. Save the provider. The key needs the Webhooks permission (Read/write) in Brevo.
2. On the Email providers page, in the **Webhooks** card, select **Connect webhook** next to Brevo.
3. AccessBay makes a bearer token, creates the webhook in Brevo and stores both. The card shows **Connected**.

If Brevo already has a webhook for this exact URL (for example one you made by hand), Connect takes it over: it updates that webhook with AccessBay's events and a new bearer token, so the old token stops verifying. Webhooks with other URLs are never changed. Connect only needs the Webhooks permission. If Brevo refuses the request for another reason, AccessBay shows Brevo's own error text. Reconnect makes a new webhook before it removes the old one; when Brevo hands back the same webhook, it is kept.

Select **Reconnect** to replace the webhook with a fresh one, or **Disconnect** to remove it. Deleting the provider
removes the webhook too. If the key lacks the Webhooks permission, AccessBay says so and changes nothing: give the key
that permission in Brevo, or use the manual steps below.

### Advanced: set it up by hand

1. In AccessBay, copy the **Webhook URL** from the **Webhooks** card.
2. Edit the provider, select **Generate** beside **Webhook bearer token**, copy the token and save.
3. Create the webhook through Brevo's API. Brevo calls AccessBay with the bearer token set on the webhook, not with
   your API key. Put your API key in `BREVO_KEY` first (`export BREVO_KEY=...`), and replace `YOUR_WEBHOOK_URL` and
   `YOUR_TOKEN`:

   ```sh
   curl -X POST https://api.brevo.com/v3/webhooks \
     -H "api-key: $BREVO_KEY" \
     -H "content-type: application/json" \
     -d '{
       "type": "transactional",
       "url": "YOUR_WEBHOOK_URL",
       "events": ["delivered", "softBounce", "hardBounce", "spam", "blocked", "invalid", "deferred", "error"],
       "auth": { "type": "bearer", "token": "YOUR_TOKEN" }
     }'
   ```

   This call needs the key's Webhooks permission (Read/write). You can use a separate key for it.
4. If your account has a Webhooks page in the Brevo dashboard, you can add the webhook there instead, with
   Authentication: Bearer and the same token.

A Brevo account allows up to 40 webhooks.

## Common errors

- **"Unrecognised IP" in the test.** The key is limited to certain IP addresses. Allow your server's address in Brevo.
- **Brevo refuses the email.** The sender or domain isn't verified, or the account isn't approved yet.
- **No delivery events arrive.** The bearer token in Brevo must be exactly the one in AccessBay.

## Vendor documentation

- [Authenticate your domain](https://help.brevo.com/hc/en-us/articles/12163873383186-Authenticate-your-domain-with-Brevo-Brevo-code-DKIM-DMARC)
- [API key authentication](https://developers.brevo.com/docs/api-key-authentication)
- [Transactional webhooks](https://developers.brevo.com/docs/transactional-webhooks)
- [Webhook authentication](https://developers.brevo.com/docs/username-and-password-authentication)
