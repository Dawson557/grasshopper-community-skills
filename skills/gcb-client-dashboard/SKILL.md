---
name: gcb-client-dashboard
description: "Use when a developer wants their client to add, edit, reorder or delete site content from the front end without wp-admin on a site running Grasshopper's Community Builder: a client dashboard, client portal or content manager for services, team members, testimonials, FAQ, portfolio or gallery items, locations, blog posts, courses or events. The method is one private group whose admins are the client's staff, with the editable post types made group content and Bricks pages built from the Group posts loop and the group post Form actions. Covers interviewing the developer about which content types to include, the default setup through abilities, the dashboard pages, and what to tell the developer the client can't do."
---

# Grasshopper's Community Builder: a client dashboard without wp-admin

**Requires:** core with the Groups and Group Content modules (Content Locking for Block wp-admin). Courses and Events only if the client manages courses or events. Loop keys and form mechanics: `gcb-group-surfaces`. Build each page the `gcb-frontend-build` way.

## The method

Don't write a custom dashboard, custom post handlers or REST code. The suite already does this:

1. One private group, "Site editors". The client's staff are its **admins**, with the **Subscriber** role.
2. The post types the client manages are ticked under **Group Content**, and the existing posts of those types are handed to the group.
3. Front-end pages list the group's posts with the **Group posts** loop and change them with **Create / Update / Trash / Restore group post** Form actions, and put them in order by dragging.

The public site doesn't change: the posts stay ordinary posts, so existing templates and loops keep showing them.

## 1. Interview the developer first

Don't guess the scope. Read the site, then ask.

- `gcb/group-content-settings`: `availableTypes` lists every type that could be allowed, those with no public page included. Note which already have Bricks templates or loops showing them.
- For each candidate type, read its fields: taxonomies, and custom fields (ACF, Meta Box) by meta key.

Then ask the developer, as one list of questions:

- **Which types should the client manage?** Offer the ones you found and say what each is used for on the site.
- For each type: add new ones, edit, delete, or only some of these? Does the order matter (testimonials, team, FAQ)? Which fields may the client change, and which stay the developer's?
- **Publish straight away, or wait for review?** Default publish.
- **Who are the client's staff?** Name and email for each account.
- **Does anyone on the client side need wp-admin?** Default nobody.

**Page copy stays with the developer.** This skill covers post-type content only. Recommend that the developer keeps writing the copy on primary pages (home, about, landing pages), not the client. Never turn page sections into posts to make them editable from the dashboard. If the client is a professional marketer who should own that copy, say that this method doesn't cover it and leave the decision with the developer.

## 2. Set it up

Defaults; change one only if the developer asked for something else.

| Step | How |
|---|---|
| The group | `gcb/create-group`, name `Site editors`, visibility `private` |
| Client accounts | WordPress users with the **Subscriber** role. Then `gcb/add-user-to-groups` and `gcb/set-group-member-role` `admin` for each |
| Types | `gcb/update-settings` with `group_content.post_types`: the chosen types |
| Publish | `group_content.new_post_status`: `publish` |
| Announcements | `group_content.announce_post_types`: `[]`. A site editors group has nobody to announce to |
| wp-admin | `content_locking.block_admin`: `true`. Anyone who still needs it goes in `content_locking.admin_allowed_user_ids` |
| Existing posts | `gcb/set-post-owner-group` for each post of each chosen type, with the group ID. New posts made through the forms belong to the group already |

- **Courses:** tick `gcb_course` and hand over the courses. Their lessons and modules follow the course, so there's nothing to tick or hand over for them. See `gcb-course-structure`.
- **Events:** tick `gcb_event` (Event Collection comes with it) and hand over events and collections. A collection's sessions follow it. See `gcb-event-templates`.
- Leave **Restrict to group members** off on the forms. On, it hides the client's posts from everyone outside the group.
- Block wp-admin is site-wide: everyone without `manage_options` (authors and editors too) is sent from wp-admin to the home page and loses the toolbar. Front-end forms keep working. Say so before switching it on if the site has other members or staff writers.

## 3. Build the dashboard

A page per type, each gated to the group's admins. Link them from My Account, where the client lands after logging in.

- **Gate:** a block with the condition `gcb_is_group_admin` `!=` the group's ID showing "You can't manage this", and a Groups loop (`gcbGroupsSource: admin`, `gcbGroupsInclude` the group's ID) around everything else.
- **List:** a Group posts loop, `gcbGroupPostsTypes` the type. Each row gets an Edit link (`?post={post_id}`) and a Trash form. Drafts and posts awaiting review show here too, with `{gcb_group_post_status}`.
- **Add:** Create group post, Group ID from a hidden field, Post type, Title, Content, Featured image, Taxonomy terms and Custom fields mapped to form fields. Add `gcbDraftButton: true` if the client writes drafts.
- **Edit:** when `{url_parameter:post}` isn't empty, a Group posts loop with `gcbGroupPostsInclude` `{url_parameter:post}` around an Update group post form with **Fill in current values** on.
- **Trash:** a Group posts loop with `gcbGroupPostsStatus: ["trash"]` and a Restore form on each row. On a multilingual site, trashing or restoring a post does the same to every language; tell the developer, so their client isn't surprised.
- **Order**, for types where it matters: Order by Menu order and `gcbReorder: true` (**Reorder by dragging**) on the list. The public loop orders by Menu order, Ascending.

Exact keys, drafts, image removal, ordering and photo galleries: `gcb-group-surfaces`.

- **Custom fields:** a meta key starting with `_` can't be written from a form. Check the key the field plugin really stores. Map choice fields to selects whose options match the stored values.
- **Loop-row tags in actions:** a tag that belongs to a loop row (`{attendee_id}`, `{ticket_id}`, `{gcb_member_user_id}`) goes in a hidden field, mapped as `{{field_id}}`. Typed straight into an action setting, it finds no row when the form is sent.
- **Courses:** an outline page uses Group posts loops **Child of** the course and module, with `{course_module_options}` and `{course_lesson_options}` for the module and drip-target selects.
- **Events:** the same pages, plus the Events actions for running an event (attendees, messages, cancelling, tickets). A group can sell only the store products a site admin assigned to it.

## 4. Check it as the client

Log in as one of the client's accounts and go through every form: add, edit, draft, publish, trash, restore, move. Confirm wp-admin sends them to the home page while the forms still save. Then log in as someone outside the group and confirm the pages show only the gate. Last, view the public pages logged out.

## Tell the developer

- Content fields are plain text areas. A post first written in the block editor shows its markup there.
- Group admins can't delete visitors' comments on these posts.
- Anything not ticked under Group Content stays wp-admin-only, which means the developer's.

Docs: https://grasshopperweb.agency/lessons/group-content-group-post-forms/ · https://grasshopperweb.agency/lessons/groups-group-admin-dashboard/
