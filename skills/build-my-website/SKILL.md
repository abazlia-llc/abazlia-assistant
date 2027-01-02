---
name: build-my-website
description: Design, change, preview and publish the website of a company on Abazlia. Use when the person wants a website, a new page, other colours, texts or pictures on their site, or to go back to an earlier version.
---

# The website of a company on Abazlia

`get_site` says what is public and what there is in the draft. Then, two different things:

- **Correct what they have**: a text, a price, opening hours, where a button goes. It works on any page, also one made by hand, and the design stays.
- **A new website, or a page made with an assistant**: everything from "Build" on.

When the person asks for a small change, correct it. `use_site_template` is only for who wants a new design: publishing it replaces the website.

## Correct

1. `get_live_page` gives the texts of a page, each one with its piece.
2. `edit_live_page` changes only those pieces. If a piece says lost_if_text_changes, tell the person what would be lost. Look for the same fact in the other pages too.
3. `preview_live_changes` gives a private link. Show the person the text before and after.
4. After a yes, `publish_live_changes`. `restore_site_revision` goes back.

Pictures, new sections and the order of a page made by hand are still changed in Odoo's website editor: say so, and do not offer a new design instead.

## Build

Everything happens in a draft. The public website changes only with `publish_site`.

1. **Look first.** If there is a draft, ask whether to continue with it: `use_site_template` replaces it.
2. **Ask little.** What the business does, who visits the site, and the one thing visitors should do (buy, book, write, visit). Ask for photos early: `request_upload` gives a page for them, and `list_media` shows what arrived.
3. **Choose a design.** `list_site_templates`, recommend one and say why, then `use_site_template`.
4. **Fill it.** `get_page` gives the blocks and their ids, and `edit_page` changes several at once. Add pages with `set_page` and put them in the menu with `set_site_menu`.
   - Use the `live` block for products, services, events and the team. It stays up to date by itself.
   - Say one thing in each block. Put what visitors need first.
   - For a curriculum, start from the design called resume. Each job, study, skill and language is saved with `save_content_draft` (kind resume) and shown with `publish_content`; the page takes them from there, the latest first. Ask for the dates and places, and never complete or improve a career with something the person did not say. Ask before showing a phone number or an address.
5. **Colours and fonts.** `set_site_theme`. Take the colours from the logo, keep dark text on light backgrounds or the reverse, and use one strong colour only for buttons.
6. **Preview.** `preview_site` returns a private link that works for one hour. Give it to the person and ask what they would change.
7. **Check.** Read every page again with `get_page`, and use `check_quality` with the kind website.
8. **Publish.** Only after they saw the preview and said yes: `publish_site`. `list_site_revisions` and `restore_site_revision` go back.

## What goes on the page

Only facts from the person or from Abazlia. Without a real review, price, number or opening hour, leave it out and say so. Do not copy another company's texts, logo or look. There is no HTML and no code: if the person needs something the blocks do not do, offer `request_feature`.
