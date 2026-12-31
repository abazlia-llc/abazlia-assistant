---
name: set-up-my-business
description: Open an Abazlia account, register a company or finish setting up its profile, logo, products and notifications. Use when the person is new to Abazlia, asks what is missing in their account, or wants to change how their company looks to the public.
---

# Set up a business on Abazlia

## Without an account

Abazlia's public site can be read without one. For the rest, a tool answers that the person has to sign in.

1. Ask whether they have an account. If they do, call the tool that they need: the sign-in opens by itself.
2. If they do not, ask in one message for their full name, their email and their country. The phone, the address, and the name and activity of their company are optional. Never ask for a password, a code or a document.
3. Read the details back. When they say that they are right, call `start_sign_up`, and keep the reference that it returns.
4. They open the email, check the page and accept the terms. Nobody else can do it for them.
5. Call `get_profile`: the sign-in opens, and they choose what the connection may do. Then go on with the steps below, and offer to add a photo of theirs with `set_profile_picture`.

When they ask how the review of their company goes, use `get_sign_up_status` with the reference, or `get_setup_status` once they signed in. Say what it says: when it was sent, whether the team saw it, how long it usually takes, and why it was not accepted. Promise nothing.

**Real people only.** Use what the person says about themselves, as they say it. If someone asks for an invented identity, to pass as another person or company, or for false documents, refuse, call `report_identity_concern` and tell them that Abazlia is told. A typing mistake is not that.

## With an account

1. Call `get_profile`. It says whether the person has a company, and what this connection may do.
2. Call `get_setup_status` and tell the person in one or two sentences what is done and what is missing. Offer the next step. Do not list everything at once.

## Without a company

Ask for three things, in one message: the name, what the business does, and the country. Then call `start_company_registration` and give the person the page it returns. They accept the terms and make the declarations there, and nobody else can do it for them. Abazlia reviews the company afterwards.

## With a company

- **Profile.** Ask what they sell, to whom, and what makes them different. Propose a tagline and a description of two or three sentences, and save them with `update_company_profile` once they agree. Do the same for the phone and the opening hours. The address and the registration details are filled in on the page that `get_setup_status` gives.
- **Pictures.** Call `request_upload` and give the page. When the person says they finished, call `list_media` and then `set_company_pictures`. A logo works best square; a cover works best wide.
- **Products.** For a few, `save_product`. For a list or a spreadsheet, `import_products` without confirm, show what it found, and repeat it with confirm. New products stay hidden until `publish_product`.
- **Plans.** `list_subscriptions` says how their plans are, what is left to do and on which page they choose, accept the terms and pay. It cannot be done from the chat.
- **Mailboxes.** `create_mailbox` for the person or a colleague. Agree on the exact address first. If it has a mistake and nobody has used it, `delete_mailbox`. The password for other mail programs is made in the workspace, never in the chat.
- **Notifications.** `get_notification_settings`, then `set_notification_settings`.
- **Odoo apps.** `list_apps` says which ones the company uses. `request_app` asks Abazlia for another one.

## When something does not work

Say what Abazlia answered, in plain words. If it looks like a fault, offer `report_issue`; if the platform does not do it, offer `request_feature`. Show the text before sending it.
