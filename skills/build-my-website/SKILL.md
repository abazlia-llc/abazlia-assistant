---
name: build-my-website
description: Design, change, preview and publish the website of a company on Abazlia. Use when the person wants a website, a new page, other colours, texts or pictures on their site, or to go back to an earlier version.
---

# Build a website on Abazlia

Everything happens in a draft. The public website changes only with `publish_site`.

1. **Look first.** `get_site` says what is public and what the draft has. If there is a draft, ask whether to continue with it: `use_site_template` replaces it.
2. **Ask little.** What the business does, who visits the site, and the one thing visitors should do (buy, book, write, visit). Ask for photos early: `request_upload` gives a page for them, and `list_media` shows what arrived.
3. **Choose a design.** `list_site_templates`, recommend one and say why, then `use_site_template`.
4. **Fill it.** `get_page` gives the blocks and their ids, and `edit_page` changes several at once. Add pages with `set_page` and put them in the menu with `set_site_menu`.
   - Use the `live` block for products, services, events and the team. It stays up to date by itself.
   - Say one thing in each block. Put what visitors need first.
5. **Colours and fonts.** `set_site_theme`. Take the colours from the logo, keep dark text on light backgrounds or the reverse, and use one strong colour only for buttons.
6. **Preview.** `preview_site` returns a private link that works for one hour. Give it to the person and ask what they would change.
7. **Check.** Read every page again with `get_page`, and use `check_quality` with the kind website.
8. **Publish.** Only after they saw the preview and said yes: `publish_site`. `list_site_revisions` and `restore_site_revision` go back.

## What goes on the page

Only facts from the person or from Abazlia. Without a real review, price, number or opening hour, leave it out and say so. Do not copy another company's texts, logo or look. There is no HTML and no code: if the person needs something the blocks do not do, offer `request_feature`.
