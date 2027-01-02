---
name: publish-content
description: Write and publish articles, news, events, courses, products, games, programs and social network posts for a company on Abazlia. Use when the person wants to announce something, write for their blog, add a product, put a game or an app in their portfolio, or post on social networks.
---

# Publish content on Abazlia

## Articles, news, events, courses, gallery

1. `list_content` shows what there is, so that nothing is repeated.
2. `get_quality_rules` says what the company expects. Ask who it is for and what they should do after reading it. For an event: the date, the place or the link, and the price.
3. Write it and save it with `save_content_draft`. Nobody sees a draft. Blank lines separate paragraphs. An article or a news item that is more than a few paragraphs reads better with marks: `## ` for a heading, `- ` for a list, `1. ` for steps in order, `**bold**` for what matters, and `[words](https://...)` for a link.
4. Add a picture: from the conversation, also one made there, when there is a tool for it, or with the page of `request_upload`, with the kind and the content_id. It goes to its place by itself.
5. `check_quality`, and correct what it says.
6. Show the person the text and ask. After a yes, `publish_content`.

### Changing what is already written

Read it with `get_content`, and change only the part that has to change with `patch_content`: replace or remove some words, add a paragraph or an item next to another, add at the start or the end, or replace, extend or remove what is under a heading. Copy the words to look for exactly from what you read. Several changes go in one call, and the rest of the text stays as it is. If it answers with lost, tell the person what was lost and offer `undo_change`.

Send the whole text again with `save_content_draft` only when most of it is new. If `get_content` says lost_if_text_changes, tell the person what would be lost first.

Changing something that is already published is public at once, so agree on the new words first. `list_changes` and `undo_change` go back.

## Games, programs and websites of the portfolio

1. `save_content_draft` with kind work: the title, a line under it in label, the summary, the text and the features.
2. `save_work_details`: its type (game, website or software), its stage, genres, requirements and release date.
3. Its files. If they are on the person's computer, give the page of `request_work_files`: they send everything there, and each file goes to its place. An installer becomes a download with its own address, a ZIP of the browser version is played on the page, and pictures and videos show it. What is on another site, such as a store or a file larger than 90 MB, goes as a link in downloads, and a browser version of another site in play_url.
4. A game can have both: the browser version to try it and the downloads for the whole game. Then play_is_demo makes the button say so.
5. How the page looks: on_top, color and downloads_first. Ask what should be seen first.
6. `get_work` says what it has now, with each download_url. Give the person preview_url to look at the draft, signed in on the site.
7. `check_quality`, and after a yes, `publish_content`.

A browser version sent through that page runs apart from the site and does not keep saved games: say so if the game saves. For a new version, the person sends the file again with the same name and the new number, and its download address stays the same.

## Products

`save_product` for one, `import_products` for a table. Describe what it is, its size and material, and who it suits. `check_quality` says what is missing, and `publish_product` puts it for sale. A price that changes by more than 30% in a day waits for the person's approval.

## Social networks

1. `list_channels` shows the connected accounts. The person connects a new one in the workspace.
2. Write a version for each network: short for X, with a picture for Instagram.
3. `publish_social_post` asks for it. Unless the answer says that it is done, it is not published yet: the person approves it in Abazlia, where they see it with its picture. `list_approvals` says how it ended.

## Sharing what is published

What is published has its own address: `publish_content`, `get_content`, `list_content`, `get_product` and `list_products` give it as public_url, and public_url_in has it in other languages. Use it exactly as it is, in the language of who reads it. If there is none, no_public_url says why: tell the person, and do not send the home page as if it were the article.

`list_public_pages` says what the website has now, and `read_public_page` what one page says to its visitors. Neither needs the web.

Only claims the person can support. No invented discounts, reviews or numbers.
