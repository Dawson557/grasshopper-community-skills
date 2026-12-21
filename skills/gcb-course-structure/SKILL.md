---
name: gcb-course-structure
description: "Use when changing a course's shape on a site running Grasshopper's Community Courses: add a lesson to a course, move or detach a lesson, reorder lessons, group lessons into modules, ungroup a lesson, reorder modules, or read and set drip rules (unlock lessons in order, open after a delay, on a date, or when an event is recorded). Also when a group's admins should add, reorder or drip lessons and modules from the front end (a group-run course). Read with gcb/get-course-structure first, then write with the gcb/set-lesson-*, gcb/set-module-order and gcb/set-drip-rules abilities, never raw parent or menu_order."
---

# Grasshopper's Community Builder: course structure and drip

**Requires:** the Courses add-on. Call abilities through `mcp-adapter-execute-ability` with the slash name. `gcb/get-drip-rules` lists the rule types this site accepts; trust it over this file.

## Never write raw post fields

Don't set `parent` or `menu_order` with a generic post ability. It skips the cache flush and actions that keep structure and progress consistent, which goes wrong within one session of several calls.

| To | Call |
|---|---|
| See the shape first (always) | `gcb/get-course-structure` |
| Put a lesson in a course / detach it | `gcb/set-lesson-course` |
| Position a lesson | `gcb/set-lesson-order` |
| Put a lesson in a module / ungroup it | `gcb/set-lesson-module` |
| Reorder modules | `gcb/set-module-order` |
| Drip rules | `gcb/get-drip-rules`, then `gcb/set-drip-rules` |

Creating a Module or Lesson post itself is an ordinary post write. Then place it with the abilities above.

## Gotchas

- **A lesson's position is relative.** With no modules it's the position in the course; with modules it's the position **within its module**, and `gcb/set-module-order` places the whole block. Read the structure first.
- A module must belong to the lesson's own course; a cross-course module is refused.
- Moving a lesson into another course needs edit rights on that course too.
- Draft or trashed modules don't count: their lessons read as ungrouped.
- Deleting a module never deletes its lessons.
- On a multilingual site, trashing or deleting a course, module or lesson does the same to its translations (every language goes together); the lessons themselves are per language, their progress is shared. To remove one language only, unlink it in Polylang's Languages box first.

## Drip

- `gcb/set-drip-rules` **replaces** the post's rules, all or nothing. It returns a plain-English description of what it stored: read it back to the user.
- Completion rules take one `targetId` (lesson, module or course). `datetime` is site-local.
- Rules stack: a lesson opens only when its own, its module's and its course's rules are all met.
- "Unlock lessons in order" needs a way to complete lessons (a Mark lesson complete form or *mark complete on view*), or nothing ever opens.
- Event keys must match exactly; a typo never errors, it just never opens.
- A wrong rule locks paying learners out. Confirm with the user before writing.

## A course its group builds from the front end

When a group owns the course and **Course** is ticked under Group Content, the group's admins change its shape with forms, not abilities. Lessons and modules belong to the group through the course.

- **Add a lesson:** Create group post, Post type `gcb_lesson`, Group ID `{gcb_owner_group_id}`, and under its courses settings **Course ID** `gcbGpcCourseId` (a hidden field set to `{post_id}` on the course page) and **Module ID** `gcbGpcModuleId` (a Select with Value:label options on and Options `{course_module_options}`; `{course_lesson_options}` does the same for a drip target). It goes at the end of its module. A module: Post type `gcb_course_module`, Course ID only, after the last module.
- **Move a lesson to another module:** Update group post, `gcbGpuModuleId` (`0` ungroups). A lesson never changes course from a form.
- **Reorder:** a Group posts loop **Child of** the course (modules) with a nested one **Child of** `{post_id}` (that module's lessons), both Order by Menu order with `gcbReorder: true` (**Reorder by dragging**). A lesson is dragged within its module, a module within the course; a lesson changes module with the form above, not by dragging.
- **Drip:** one rule per form, `gcbGpcDrip` / `gcbGpuDrip` = `none`, `delay`, `date`, `after_lesson` or `after_module`, plus `…DripAmount`, `…DripUnit`, `…DripAnchor`, `…DripDate` (a Date picker with time), `…DripTarget` (same course). An item with several rules from wp-admin is refused; change it there. On the course, `gcbGpuSequential` `1` / `0`.

Forms, loops and gating: `gcb-group-surfaces`.

Docs: https://grasshopperweb.agency/lessons/courses-drip-rules/
