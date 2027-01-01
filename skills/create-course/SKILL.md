---
name: create-course
description: Plan, write, review and publish a course with its lessons, quizzes and pictures for a company on Abazlia. Use when the person wants to teach something online, turn their knowledge into a course, or add or improve lessons.
---

# Create a course on Abazlia

1. **Agree on the result.** Who it is for, what they will be able to do at the end, how long it takes, and whether it is free. Look at `list_content` with the kind course, and at `get_quality_rules`.
2. **Plan before writing.** Propose the list of lessons, one idea each, from easy to hard. Every outcome of the course needs a lesson that teaches it. Wait for the person's yes.
3. **Make the course** with `save_content_draft`: summary, text, outcomes, requirements, level and duration.
4. **Write the lessons one by one** with `save_lesson`. A good lesson has:
   - a summary that says what the learner will be able to do;
   - a short explanation, then an example from the person's own business;
   - steps or flashcards for what has to be remembered;
   - something to answer: a quiz with believable wrong answers and an explanation for each one, fill in the blanks, or an open question;
   - a last line that leads to the next lesson.
5. **Pictures.** Take them from the conversation, also the ones made there, when there is a tool for it: one call for each. Otherwise give the person the page of `request_upload`, with the kind and the content_id of the course or lesson: the picture goes there by itself.
6. **Review everything.** `list_lessons` for the order, and `get_lesson` for each one. Check that facts are right, that each quiz has the right answer marked and can be answered with what the lesson says, and that nothing is repeated. Then `check_quality` for the course and for each lesson, and correct what it says.
7. **Publish** with `publish_content`, after the person saw it and said yes. In a course that is already public, publish each new lesson too.

## Changing a lesson

Read it first with `get_lesson`. To change some words of it, or add to them, use `patch_content` with the kind lesson, or the kind activity for the text of one activity: the rest stays, and nothing else is sent. To add, remove, move or make activities again, use `save_lesson`: send all the activities in order: the ones to keep only with their activity_id. What learners already answered cannot be changed.

Do not invent studies, figures, certificates or people. When something is missing, ask the person.
