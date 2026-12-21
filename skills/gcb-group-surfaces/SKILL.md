---
name: gcb-group-surfaces
description: "Use when building a group page, group directory, member dashboard, community area, team or cohort page, group admin tools (invite, remove, promote or demote members, edit or delete a group), a join-group or leave-group button, invitations, or group-owned posts (a group newsletter, a 'post to my group' form, save as draft, a list of drafts or trash, restoring a post, reordering testimonials, a FAQ or a gallery, removing a featured image, linking posts such as volunteers to an event or a shared venue) on a site running Grasshopper's Community Builder Groups. Covers the Groups, Group members, Group invitations and Group posts loops, group tags, group-admin conditions, the group Form actions and the Group Content post forms."
---

# Grasshopper's Community Builder: groups and member dashboards

**Requires:** the Groups module (Group Content for group-owned posts). Confirm tags with `bricks/list-dynamic-data-tags` and conditions with `gcb/list-display-conditions`. Form mechanics: `bricks-forms`.

## Loops

| Query type | Returns |
|---|---|
| **Groups (Grasshopper's Community Builder)** | The viewer's groups: all, admin of, member of, or the **public groups directory** |
| **Group members (Grasshopper's Community Builder)** | One group's members. Group ID `{gcb_group_id}` when nested in a Groups loop. **Rows only for that group's admins** |
| **Group invitations (Grasshopper's Community Builder)** | No Group ID: the viewer's own invitations. With one: that group's invitees, for its admins |
| Posts loop, **Include** `{gcb_group_post_ids}` | A group's published posts (inside a Groups loop, or `{gcb_group_post_ids:12}`) |
| **Group posts (Grasshopper's Community Builder)** | A group's posts in any status, drafts, pending and trash included. **Rows only for that group's admins** |

A dashboard nests them: Groups loop → Group members + Group invitations. Bricks' own Posts loop only returns published posts; use Group posts for everything else.

**Group posts settings** (keys on the looped element, beside `query.objectType: "gcb_group_posts"`):

| Key | |
|---|---|
| `gcbGroupPostsGroupId` | e.g. `{url_parameter:group}`. Empty inside a Groups loop = that group |
| `gcbGroupPostsStatus` | e.g. `["draft"]`, `["trash"]`. Empty = every status but trash |
| `gcbGroupPostsInclude` | Only these post IDs, e.g. `{url_parameter:post}` for an edit page. Filled in but empty lists nothing |
| `gcbGroupPostsTypes` | Post type slugs, comma-separated |
| `gcbGroupPostsOrderBy` | `modified` (default), `date`, `title`, `menu_order`, or `include` (as listed in `gcbGroupPostsInclude`) |
| `gcbGroupPostsOrder` | `ASC` / `DESC`. Empty = newest first for the dates, otherwise ascending |
| `gcbGroupPostsParent` | **Child of**: a course's lessons and modules, a module's lessons (`{post_id}` in a modules loop), a collection's sessions. They belong to the group through their parent; without Child of, a Group ID lists them among the group's other posts (narrow with `gcbGroupPostsTypes`). Filled in but empty lists nothing |
| `gcbGroupPostsLimit` | Number of posts. No pagination |

## Tags

`{gcb_group_id}` `{gcb_group_name}` `{gcb_group_description}` `{gcb_group_visibility}` `{gcb_group_role}` `{gcb_group_member_count}`: the loop's group, or pass an ID (`{gcb_group_name:12}`). Viewer: `{gcb_my_group_ids}` `{gcb_admin_group_ids}` `{gcb_pending_invitation_count}`. Members loop: `{gcb_member_user_id}` `{gcb_member_display_name}` `{gcb_member_joined}` `{gcb_member_role}`. Owned post: `{gcb_owner_group_id}` `{gcb_owner_group_name}`.

For people who manage the post (empty for everyone else): `{gcb_group_post_status}` (*Draft*; `:key` gives `draft`), `{gcb_group_post_deleted_on:M j, Y}` (trash).

- There's **no member email tag**, deliberately. Don't try to add one.
- A private group's name is empty for non-members. That's privacy, not a bug.
- Nothing renders for logged-out visitors, even for public groups.

## Conditions

`gcb_is_group_admin` (empty = the loop's group) on admin tools, `gcb_has_group_invitation` for an invitations banner, `gcb_can_create_group`, `gcb_in_group`, and `gcb_can_manage_post` on Edit/Trash buttons for group posts.

## Admin actions are Form actions, not abilities

Create / Update / Delete group, **Manage group member** (invite, remove, make admin, demote, cancel invitation), **My group membership** (accept, decline, leave), **Join group**, Create / Update / Trash / Restore group post, Remove / Update gallery image, and Connect / Disconnect posts.

- Group ID: a hidden field set to `{gcb_group_id}`, and the action's Group ID `{{that_field}}`. Member target: a hidden field with `{gcb_member_user_id}`.
- When an ID comes from a field or URL, fill **Restrict to group ID(s)** where offered, or the submission is refused.
- Gate each form with its condition. The server refuses the wrong person anyway, but a form that always errors is a broken page.
- Delete group needs a text field where the admin types the group's exact name.
- Update actions leave empty settings unchanged. Exception: Update group post with **Fill in current values** on, where an emptied field clears the value.
- Group post types must be enabled under Groups & Access → Group Content first. New posts are Pending by default.
- A type with no public page (a group FAQ made with Meta Box, say) can be enabled too. List it with a Posts loop (Post type = it, Include `{gcb_group_post_ids}`), showing `{post_title}` and `{post_content}`. It has no page, so never link a row. It notifies the group only if ticked under **Announce when published**.

## Drafts, editing and trash

- **Draft or publish:** on a Create or Update group post form, `gcbDraftButton: true` adds a Save Draft button. The form's own button publishes, or sends for review. Style the second button with its own controls (Group post drafts).
- **Required only to publish:** `gcbRequiredToPublish: true` on the field, *without* `required` (which applies to drafts too).
- **Edit page:** a Group posts loop with `gcbGroupPostsInclude` `{url_parameter:post}`, around an Update form with `gcbGpuPrefill: true` and a hidden field `{post_id}` as its Post ID. List every option the post can have in a prefilled select, or saving drops the missing ones.
- **Featured image:** `gcbGpuImage` / `gcbGpcImage` is a File field's ID; nothing uploaded keeps the image. To let people remove it, add a Checkbox field with one option ("Remove the current photo") and put its ID in `gcbGpuImageRemove` (Update only). Ticked, the post loses its image, never the media file; an image uploaded in the same submission wins.
- **Lists:** one Group posts loop per status (`gcbGroupPostsStatus: ["draft"]`), each row with an Edit link and a Trash form; the trash list gets a Restore form (`gcbGprPostId`). Restored posts are drafts. Posts trashed by site staff are never listed for the group.
- **Multilingual sites:** a post and its translations are one post. The Trash form trashes every language, Restore brings every language back as drafts, and Delete group trashes the translations of the posts it trashes. The form's message says "in every language" when translations went along. To remove one language only, the site owner unlinks it in Polylang's Languages box first.

## Multilingual sites (Polylang)

- **One twin per language** of every dashboard page and template: Bricks only uses a template in the page's language, and a French dashboard page is its own page with its own forms.
- **The group owns every translation.** Its admins edit each language from the dashboard. The site owner sets the owning group on the default-language post (`gcb/set-post-owner-group` takes any translation).
- **A post made from a form is in the page's language** (a lesson or session: its course's or collection's). It isn't linked to the other language: the site owner links it in Polylang's Languages box, or an agent with `gcb/link-translations`.
- **Loops:** `{gcb_group_post_ids}` in a Posts loop follows the page's language. The **Group posts** loop doesn't: it lists every translation as its own row, so a dashboard shows the English and the French post side by side. Editing a row changes that language only; trashing or restoring it does every language.
- Group names and descriptions have a field per language (set by the site owner); group tags read the page's language.

## Putting posts in order (testimonials, FAQ)

The order is `menu_order`, so the public page needs nothing special. Reordering is dragging, never Up / Down buttons or a form.

- **Readers:** a Posts loop with Include `{gcb_group_post_ids}`, Order by **Menu order**, Order **Ascending**.
- **Admins:** a Group posts loop with `gcbGroupPostsOrderBy: "menu_order"` (not descending) and `gcbReorder: true` (**Reorder by dragging**) on the looping element. Leave **Status** empty so drafts show in their place.
- Each drop saves at once, with no reload. Mouse, touch (press and hold) and keyboard (Space or Enter to pick up, arrows, Space or Enter to drop, Escape) all work, with nothing to build.
- **Handle:** give an element in the row the attribute `data-gcb-drag-handle` (`_attributes`). Without one the whole row drags.
- Only people who manage the posts get draggable rows; nobody else gets the script. Posts are ordered among those of the same type, group and parent. Unordered posts all have menu order 0 (newest first); the first drag numbers them 10, 20, 30.

## Photo galleries on a group post

The gallery is an **ACF Gallery** field or a **Meta Box image** field (`image`, `image_advanced`, `image_upload`) on the post's type; there is no gallery field of ours. Group admins never get the media library.

- **Upload:** on Create or Update group post, a File field with Max. files above 1 and a row in `gcbGpcGalleries` / `gcbGpuGalleries`: `file` (the File field's ID), `field` (`metabox:<field id>` or `acf:<field key>`), and on Update `mode` `add` (default) or `replace`. One file that isn't an image refuses the whole submission; a maximum set on the field itself is honoured.
- **Readers:** Bricks' own Image Gallery element or image loop on the field.
- **Admins:** a **Gallery images** loop (`gcb_gallery_images`) with `gcbGalleryPostId` (empty: the current post; `{url_parameter:post}` on an edit page), `gcbGalleryField`, and `gcbReorder: true` to drag photos into order. Tags inside: `{gcb_gallery_image}` (Image element) `{gcb_gallery_image_id}` `{gcb_gallery_image_alt}` `{gcb_gallery_image_caption}` `{gcb_gallery_post_id}`. `{post_id}` is the photo there, not the post.
- **Remove:** a form per row, action **Remove gallery image**: `gcbGirPostId`, `gcbGirField`, `gcbGirImageId`. Post and image are `{{field_id}}` of hidden fields set to `{gcb_gallery_post_id}` and `{gcb_gallery_image_id}`. The page reloads.
- **Alt text and caption:** action **Update gallery image**: `gcbGiuPostId`, `gcbGiuField`, `gcbGiuImageId`, `gcbGiuAlt`, `gcbGiuCaption`, the last two `{{field_id}}` of text fields that start with `{gcb_gallery_image_alt}` / `{gcb_gallery_image_caption}`. Both optional.
- Whether a removed photo's file is deleted is the site owner's setting (Groups & Access > Group Content). On a members-only post the photos go through Protected Files when that module is on.

## Linking posts

A group admin links their group's post to other posts: volunteers to an event, a venue everyone shares. The link is an **MB Relationships** relationship, a **Meta Box Post** field or an **ACF Relationship** field; there is no link field of ours. Field keys: `mb_relationship:<relationship id>:<from|to>` (the side the group's post is on), `metabox:<field id>`, `acf:<field key>`.

- **Picker:** on Create or Update group post, a Checkbox field (Select or Radio for a field holding one post) with `valueLabelOptions: true` and options `{gcb_relationship_options:<field key>}` (the owning group's published posts) or `{gcb_relationship_options:<field key>:any}` (any published post). On a Create page outside a Groups loop, add the group ID: `{gcb_relationship_options:<field key>:12}`. Then a row in `gcbGpcRelationships` / `gcbGpuRelationships`: `field`, `value` (`{{field_id}}` of the picker), `scope` (`group` default, or `any`; match the tag).
- **Update:** with `gcbGpuPrefill: true` the picker shows current links ticked and replaces them. Without it, ticked posts are only added. Links to posts that aren't offered (a draft, one a site admin linked) are always kept. One post that can't be linked refuses the whole submission.
- **One at a time** (an Assign button on each card of a loop): action **Connect posts** (`gcbLncPostId`: the group's post; `gcbLncField`; `gcbLncTargetId`: `{{field_id}}` of a hidden field set to `{post_id}`; `gcbLncScope`) and **Disconnect posts** (`gcbLndPostId`, `gcbLndField`, `gcbLndTargetId`). The page reloads. Put Disconnect in a loop of the linked posts and Connect in a loop of the choices; there is no "is connected" condition, and connecting twice does nothing.
- **Readers:** Bricks' own query loops on the relationship or field.
- Only published posts the admin can read are offered, and only the group's own post is written. A two-way ACF field also writes the other post, so it only links posts the group manages.

## Courses and events the group runs

A group-owned course or event uses these same forms, with settings the add-ons add: lessons, modules, ordering and drip in `gcb-course-structure`; event details, repeats, cancelling, attendees and tickets in `gcb-event-templates`. Date pickers on group post forms submit `Y-m-d H:i` whatever the site's date format.

## A client dashboard

A developer's client editing site content (services, team, testimonials, courses, events) from the front end, without wp-admin: load `gcb-client-dashboard`. It uses these loops and forms with one private group of site editors.

## Members' certificates

With the Certificates module on and the site setting allowing it, a group admin's dashboard can list, export, revoke, reissue and issue their members' certificates: the **Group certificates** loop and the certificate Form actions. Load `gcb-certificates`.

Docs: https://grasshopperweb.agency/lessons/groups-group-admin-dashboard/ · https://grasshopperweb.agency/lessons/group-content-group-post-forms/
