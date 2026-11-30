---
title: "ZeptoMail"
description: "How to connect ZeptoMail (Zoho) to AccessBay - verify a domain, copy the Send Mail token and fill in the form. Delivery events are not available."
---
ZeptoMail is Zoho's transactional email service. Zoho's current documentation calls it Zoho CPaaS, and AccessBay
shows it as **ZeptoMail (Zoho CPaaS)**.

## Before you start

In ZeptoMail, add and verify your sending domain on the mail agent you will use. The **From address** must be on that
domain. Zoho may ask you to complete a validation step before you can buy credits, and credits can expire. See
Zoho's pricing page for the free credits and the current terms.

## Get the key

1. In ZeptoMail, open the agent you will send from.
2. Open the agent's **SMTP/API** settings and choose the **API** tab. The menu names can differ a little between accounts.
3. Copy the **Send Mail token**, or generate one.

The token may start with `Zoho-enczapikey`. You can include that prefix or leave it out.

## Fill in AccessBay

Go to Settings > Email providers, select **Add provider** and pick **ZeptoMail (Zoho CPaaS)**.

| AccessBay field | Where the value comes from |
|---|---|
| Name | Any name you like. |
| From address | An address on the verified domain. |
| Send Mail token | The token from "Get the key". |
| API host | Leave empty to use `cpaas.zoho.com`. Enter `cpaas.zoho.eu` for the EU data centre. AccessBay also accepts `api.zeptomail.com` and `api.zeptomail.eu`. |

Use the API host that matches your Zoho account's region. Accounts in other data centres (for example India or
Australia) can't use this provider yet: use the [SMTP](/guide/providers/smtp/) provider with the server name from the
agent's **SMTP** tab.

ZeptoMail has no way to check a token without sending. **Test connection** sends one test email to your own admin
address.

## Delivery events (webhook)

Not available. AccessBay 1.0 has no ZeptoMail delivery events and shows no webhook URL for this provider. An email
sent through ZeptoMail stays at "Sent". For delivered and bounced emails in AccessBay, use another provider.

## Common errors

- **The test fails with an authentication error.** The token is for a different mail agent, or the API host is for
  another region.
- **ZeptoMail refuses the email.** The From address isn't on the verified domain.
- **ZeptoMail says the sending limit or credits are used up.** AccessBay pauses the provider for an hour or until it
  can send again, and records an alert. Add credits or raise the limit in ZeptoMail.
- **The API host is refused.** AccessBay accepts only the four hosts listed in the table.

## Vendor documentation

- [Zoho CPaaS (ZeptoMail) help](https://www.zoho.com/cpaas/help/)
