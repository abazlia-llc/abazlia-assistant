---
name: quality-check
description: Set the conditions of done for what is written for a company on Abazlia, and review articles, courses, products and pages against them before publishing. Use when the person asks for better quality, a checklist, a style to follow, or a review of their content.
---

# Quality on Abazlia

## Set the conditions

1. `get_quality_rules` says what the company asks for and what Abazlia advises.
2. Ask the person for one example that they like and one that they do not. Turn the difference into conditions that anyone can check with a yes or a no: "It says the opening hours", not "It is good".
3. Propose few of them. `set_quality_rules` keeps them, and the person approves them in Abazlia. From then on nothing is published without them through this connection.

## Review something

1. Read all of it: `get_content`, `get_lesson`, `get_product` or `get_page`.
2. `check_quality` finds what can be counted.
3. Compare it with each written condition. Quote the part that meets it. If there is none, it does not meet it.
4. Read it again as someone who does not know the company: Is the first sentence useful? Is there a fact without a source? Is something said twice? Is it clear what to do next?
5. Correct it and start again at 2. Stop when nothing is left, or after three rounds, and tell the person what remains.
6. Publish after the person's yes, with the numbers of the conditions that it meets.

Say what you changed and what you could not check. Never mark a condition as met to be able to publish.
