---
name: gcb-group-surfaces
description: "Use when building a group page, group directory, member dashboard, community area, team or cohort page, group admin tools (invite, remove, promote or demote members, edit or delete a group), a join-group or leave-group button, invitations, or group-owned posts (a group newsletter, a 'post to my group' form) on a site running Grasshopper's Community Builder Groups. Covers the Groups, Group members and Group invitations loops, group tags, group-admin conditions, the group Form actions and the Group Content post forms."
---

# Grasshopper's Community Builder: groups and member dashboards

**Requires:** the Groups module (Group Content for group-owned posts). Confirm tags with `bricks/list-dynamic-data-tags` and conditions with `gcb/list-display-conditions`. Form mechanics: `bricks-forms`.

## Loops

| Query type | Returns |
|---|---|
| **Groups (Grasshopper's Community Builder)** | The viewer's groups: all, admin of, member of, or the **public groups directory** |
| **Group members (Grasshopper's Community Builder)** | One group's members. Group ID `{gcb_group_id}` when nested in a Groups loop. **Rows only for that group's admins** |
| **Group invitations (Grasshopper's Community Builder)** | No Group ID: the viewer's own invitations. With one: that group's invitees, for its admins |
| Posts loop, **Include** `{gcb_group_post_ids}` | A group's posts (inside a Groups loop, or `{gcb_group_post_ids:12}`) |

A dashboard nests them: Groups loop → Group members + Group invitations. Pending (unpublished) group posts can't be looped: Bricks posts loops only return published posts.

## Tags

`{gcb_group_id}` `{gcb_group_name}` `{gcb_group_description}` `{gcb_group_visibility}` `{gcb_group_role}` `{gcb_group_member_count}`: the loop's group, or pass an ID (`{gcb_group_name:12}`). Viewer: `{gcb_my_group_ids}` `{gcb_admin_group_ids}` `{gcb_pending_invitation_count}`. Members loop: `{gcb_member_user_id}` `{gcb_member_display_name}` `{gcb_member_joined}` `{gcb_member_role}`. Owned post: `{gcb_owner_group_id}` `{gcb_owner_group_name}`.

- There's **no member email tag**, deliberately. Don't try to add one.
- A private group's name is empty for non-members. That's privacy, not a bug.
- Nothing renders for logged-out visitors, even for public groups.

## Conditions

`gcb_is_group_admin` (empty = the loop's group) on admin tools, `gcb_has_group_invitation` for an invitations banner, `gcb_can_create_group`, `gcb_in_group`, and `gcb_can_manage_post` on Edit/Trash buttons for group posts.

## Admin actions are Form actions, not abilities

Create / Update / Delete group, **Manage group member** (invite, remove, make admin, demote, cancel invitation), **My group membership** (accept, decline, leave), **Join group**, and Create / Update / Trash group post.

- Group ID: a hidden field set to `{gcb_group_id}`, and the action's Group ID `{{that_field}}`. Member target: a hidden field with `{gcb_member_user_id}`.
- When an ID comes from a field or URL, fill **Restrict to group ID(s)** where offered, or the submission is refused.
- Gate each form with its condition. The server refuses the wrong person anyway, but a form that always errors is a broken page.
- Delete group needs a text field where the admin types the group's exact name.
- Update actions leave empty settings unchanged.
- Group post types must be enabled under Groups & Access → Group Content first. New posts are Pending by default.

## Members' certificates

With the Certificates module on and the site setting allowing it, a group admin's dashboard can list, export, revoke, reissue and issue their members' certificates: the **Group certificates** loop and the certificate Form actions. Load `gcb-certificates`.

Docs: https://grasshopperweb.agency/lessons/groups-group-admin-dashboard/ · https://grasshopperweb.agency/lessons/group-content-group-post-forms/
