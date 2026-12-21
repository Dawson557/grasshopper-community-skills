---
name: gcb-course-templates
description: "Use when building or fixing a course page, lesson template, module section, curriculum or course outline, course sidebar or docs sidebar, lesson navigation (previous/next), progress bar, continue or resume button, mark-complete button, a 'your teachers' or instructors section, or a drip-locked lesson on a site running Grasshopper's Community Courses. Covers Course, Module and Lesson Single templates, the Post Content element, the gcb_drip_available condition pair, course → module → lesson loops (a module's lessons = Lesson loop, Child of {module_id}), ungrouped lessons, the Course Teachers loop, and the progress, resume and navigation tags."
---

# Grasshopper's Community Builder: course templates

**Requires:** the Courses add-on. Confirm tags with `bricks/list-dynamic-data-tags` and conditions with `gcb/list-display-conditions` on the live site; they win over this file. Loop and tag mechanics: `bricks-query-loops`, `bricks-dynamic-data`.

## Content goes in posts

A lesson's words go in a **Lesson post's body**, never in a Bricks element or a Bricks page. Build **one** Single template per type (Bricks → Templates, type Single, condition Post Type: Course / Lesson / Module). Nothing lesson-specific in it.

## The lesson body

- Render it with the native **Post Content** element. A Text element bound to `{post_content}`, a Code element, an embed or a custom-field video URL bypass drip and leak on locked lessons.
- Always two containers:
  - body: condition `gcb_drip_available` `==` `1`
  - locked panel: condition `gcb_drip_available` `==` `0`
- In the locked panel: `{drip_unlocks_in}`, `{drip_unlocks_at}`, `{drip_lock_reason}`. **Both date tags are empty when the gate is a completion,** so show "Opens {drip_unlocks_in}" only on `empty_not` and add a plain fallback line.
- Paywalls (no access at all) are a different system: load `gcb-content-locking`.

## Loops

| List | Query loop |
|---|---|
| A course's lessons (flat) | Post type Lesson, **Child of** `{course_id}`. No Order By: it sorts into course order itself |
| A course's modules | Post type Module, **Child of** `{post_id}`, Order By **Menu order** |
| **A module's lessons** | Inside the module loop: post type Lesson, **Child of** `{module_id}`. Inside a module loop `{module_id}` is the module being looped |
| Lessons in no module | Outside the module loop: Lesson, **Include** `{course_ungrouped_lesson_ids}`, Order By **Post include order**. Hide when `{course_ungrouped_lesson_count}` is `0` |
| Open lessons only | Lesson, **Include** `{course_available_lesson_ids}`, Order By **Post include order** |
| "My courses" | Course, **Include** `{gcb_accessible_gcb_course_ids}` |

Silent failures:
- **Child of `{course_id}` or `{post_id}` inside a module loop** lists every lesson of the course under every module.
- Child of `{course_id}` for the ungrouped section shows grouped lessons twice.
- Never enumerate lessons as static elements.
- Locked lessons stay in loops. Use the drip condition inside the loop for a padlock instead of a link.

`{course_id}` and `{module_id}` mean "the one in play": on a lesson, its course and its module. The same block works on Course, Module and Lesson templates.

**Modules have no pages by default.** A Module Single template only renders when Courses > Settings > General > **Module pages** is on. Off, show modules inside the course template only; `{post_url}` on a module gives its course. Don't build a Module template or link to modules unless the setting is on.

## Navigation and progress

| Tag | Use |
|---|---|
| `{next_lesson_url}` `{next_lesson_title}` `{prev_lesson_url}` `{prev_lesson_title}` | Prev/next buttons. Empty on the first/last lesson: hide the button with an `empty_not` condition |
| `{course_resume_url}` `{course_resume_title}` | "Continue" button. Empty when the course has no published lessons |
| `{course_progress_percent}` `{course_progress_completed}` `{course_progress_total}` | Course progress |
| `{module_title}` `{module_lesson_count}` `{module_progress_percent}` `{module_is_complete}` | Module headers; on a lesson, its own module (breadcrumb) |
| `{lesson_is_complete}` | Checkmarks |

Conditions: `gcb_lesson_complete`, `gcb_module_complete`, `gcb_course_complete`.

## Teachers

Set on the course's edit screen (Course Settings › Teachers), never in a template. A course's teachers cover its modules and lessons.

- "Your teachers": a **Course Teachers (Grasshopper's Community Builder)** loop. It yields WordPress users: `{wp_user_display_name}`, `{wp_user_picture}`, `{wp_user_description}` inside. Empty Course ID = the course of the course, module or lesson being viewed. Hide the section when `{course_teacher_ids}` is empty.
- Teacher-only bits (a note, an edit link): condition `gcb_is_course_teacher` (Viewer teaches this course).
- "Courses I teach": Posts loop of Course, meta query `_gcb_course_teacher` `=` `{wp_user_id}`.
- Teachers bypass drip like editors, so check drip as a learner, not a teacher.

## Forms (Bricks Form actions)

- **Mark lesson complete**: on the Lesson template, no fields, action settings empty. Swap the button for a checkmark with `gcb_lesson_complete`. Opening a lesson doesn't complete it.
- **Enroll in course** starts the drip clock. **Record course event** and **Unlock course content** exist too.
- When an action's ID comes from `{{field_id}}`, fill its "Restrict to…" setting or the submission is refused.

## Multilingual sites (Polylang)

- **One twin per language** of every Course, Module, Lesson and Restricted Content template: Bricks only uses a template in the page's language. Change both when you change one.
- **Each translation has its own modules and lessons**, so the loops above need nothing: on `/fr/` they list the French course's. Drip rules are per translation too.
- **Shared with the default-language course:** progress (the progress tags, checkmarks, `gcb_lesson_complete`, `gcb_course_complete`), the drip clock, teachers (the Course Teachers loop), certificates, access and comments. Finishing a French lesson completes its English one. `{course_resume_url}` gives the lesson in the page's language.
- "Courses I teach" (meta query on `_gcb_course_teacher`) matches the default-language courses only: teachers are stored there.

## Before you're done

- Lesson text is in the post; the template uses Post Content; both drip containers exist.
- Lists are loops; module lessons use Child of `{module_id}`.
- Viewed **logged out** or as a learner. Editors bypass drip.
- On a multilingual site, every template has its twin and you viewed a lesson in each language.

Docs: https://grasshopperweb.agency/lessons/courses-module-loops/ · https://grasshopperweb.agency/lessons/courses-drip-lesson-templates/
