# Abazlia

Run your company on [Abazlia](https://abazlia.com) from a conversation: set up its profile, build its website, publish articles and products, look at sales and taxes, and prepare automations and answers to customers.

## What you need

An Abazlia account. If you have no company yet, the assistant helps you register it. To work with a company you must be one of its administrators. With any other account, the assistant explains Abazlia's public pages and your courses.

The first time, Abazlia asks you to sign in, to choose what the assistant may see and do, and for how long: from an hour to until you disconnect it. When it ends, you connect again.

## Try it

- *What is missing in my Abazlia account?*
- *Build a website for my shop and show me a preview.*
- *Which tax dates are in my calendar this quarter?*
- *Write an article about our new product, as a draft.*
- *Who is waiting for an answer?*

## What it can do in your name

Abazlia's server gives the assistant tools that read your company's data, and tools that act. You choose which ones when you connect. These act:

| | What | When it happens |
|---|---|---|
| **Send** | Emails from your mailbox, WhatsApp and Telegram messages, and answers to customers. It can also ask to answer customers by itself for some hours | After you approve it in Abazlia |
| **Publish on social networks** | Posts on your company's accounts, and answers to comments on your website | After you approve it in Abazlia |
| **Publish on your website** | Your website, articles, news, events, courses, lessons and products. Products also appear in Abazlia's Marketplace. Changes to your public profile, and to what is already published, are public too | At once. It can take content off the site, hide comments, and go back to an earlier website |
| **Automate** | Turn on an automation that sends messages or posts | After you approve it. Turning it off is at once |
| **Delete** | A mailbox made by mistake that has received no email | After you approve it in Abazlia |
| | Pages of the website's draft, and emails moved to Trash, where you can get them back. Products and records are archived, not deleted | At once |
| **Change records** | Products, prices, stock, and the records of your Odoo apps, such as contacts, quotations and draft invoices | At once. Large price changes, confirming orders, posting invoices and telling a buyer that an order was sent wait for your approval |
| **Change access** | Create a mailbox for you or a colleague, and disconnect WhatsApp, Telegram or a social network | After you approve it in Abazlia. It cannot add people to your company or change their permissions |
| **Ask Abazlia** | Send Abazlia's team your registration, requests and problem reports | At once. You confirm a registration yourself, on a page |
| **Pay** | Nothing. It cannot pay, move money, buy a plan or file taxes | Never |

In **Workspace › Integrations** you can let your assistant do some of what waits for approval without asking you each time. Nothing is allowed that way until you choose it.

## Taxes: not tax advice

What it says about taxes, such as steps, dates and figures, is general information to help you prepare. **It is not tax, legal or accounting advice**, and it can be incomplete or wrong for your case. Check with a tax professional or the official source before you file or pay. Abazlia files and pays nothing for you.

## What it contains

| Part | What it does |
|---|---|
| `skills/` | Seven guides in plain text: setting up a business, building a website, publishing, creating courses, checking quality, checking taxes, and automating |
| Abazlia's server | `https://abazlia.com/api/mcp/workspace`, which Abazlia runs. It signs you in with OAuth |

It runs no code on your computer, installs nothing and has no hooks.

## Your data

- The assistant sends Abazlia what each action needs, such as the text of an article. Abazlia does not ask for your conversation.
- Abazlia sends the assistant what it asks for, of your company only and with your own permissions. It can include personal data of your customers and employees. The company behind your assistant handles it under its own terms and your settings there.
- The passwords, bank details and government numbers kept in Abazlia are not sent, and Abazlia hides the ones it recognizes in customers' messages.
- Messages, posts and large price changes, among others, wait for your approval in Abazlia. You can choose there what your assistant does without asking. It files no taxes and moves no money.
- Abazlia keeps a record of each action for 12 months. Company administrators can see it.

You can disconnect at any time in **Workspace › Integrations**.

[How it works](https://abazlia.com/assistants) · [Privacy](https://abazlia.com/privacy) · [Terms](https://abazlia.com/terms) · [Support](https://abazlia.com/contact)
