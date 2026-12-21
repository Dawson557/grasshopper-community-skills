---
name: gcb-start-here
description: "Use when doing any Bricks work on a WordPress site running the Grasshopper's Community Builder plugins: courses, lessons, modules, curriculum, events, RSVPs, groups, members, member dashboards, community, paywalls, members-only or restricted content, drip or locked lessons, notifications, comments and reactions, certificates. Load before the first write. Routes to the matching gcb- skill, states the one rule (content lives in posts; templates decide how it looks), and carries the full build guide."
---

<!-- Generated from Grasshopper's Community Builder 2.2.0 includes/AI/start-here.md by bin/sync-start-here. Edit that file, not this one. -->

# Building with the Grasshopper's Community Builder suite

You are connected to a WordPress site running the Bricks theme and the Grasshopper's Community Builder plugin family (Groups, Content Locking, Notifications, Comments, Certificates, Courses, Events). You reach it over MCP. You cannot see the site's files, so everything here is what you need to know before you start writing.

This is about **courses, modules, lessons and events specifically**. General Bricks technique lives in the Bricks skills — see the first section.

---

## 0. Before you generate a single template

**Check whether two skills packages are loaded in your client.** Both are client-side, separate from the site's MCP abilities:

* **The Bricks skills** (names start with `bricks-`: `bricks-start-here`, `bricks-dynamic-data`, `bricks-query-loops`, …). Element schemas, the HTML/CSS import workflow, verification.
* **The Grasshopper's Community Builder skills** (names start with `gcb-`: `gcb-start-here`, `gcb-course-templates`, `gcb-frontend-build`, …). This document, split by task.

Look at the skills available to you. Do **not** call a site ability to check this; it is a fact about your client, not about the site.

**If either is missing, stop and tell the user before building anything.** Say roughly this:

> I can reach your site, but [the Bricks skills / the Grasshopper's Community Builder skills / neither skills package] [is / are] installed in this client. Without them I'd be guessing, and Bricks templates fail in ways that look fine in a response and broken on the page. To install them: go to **Grasshopper → Settings → AI** in wp-admin, copy the install prompt, and paste it into this chat. It installs both packages. You may need to restart this client or start a new chat afterwards for them to load.

If the user would rather proceed without them, keep going with this document and call `bricks/start-here` for general Bricks routing. It is a fallback, not a substitute — say so, and keep the scope small.

**When a `gcb-` skill and the site disagree, the site wins.** The `gcb/start-here` ability always matches the plugin version actually installed; a skills package can be any age. Tags and condition keys are confirmed with `bricks/list-dynamic-data-tags` and `gcb/list-display-conditions`.

Once they are loaded, use them. Load the task-specific one before you write:

| Doing this | Load this skill |
|---|---|
| Any new page, section or template shell | `gcb-frontend-build`, then `bricks-html-css-to-bricks` |
| Course, module or lesson templates and their loops | `gcb-course-templates` |
| Reordering lessons, modules, drip rules | `gcb-course-structure` |
| Paywalls, members-only content | `gcb-content-locking` |
| Event pages and RSVP | `gcb-event-templates` |
| Group pages and member dashboards | `gcb-group-surfaces` |
| The notification bell, inbox or preferences | `gcb-notifications` |
| A comment thread, replies, or reactions on comments | `gcb-comments` |
| A client dashboard: the site owner's client adds, edits or deletes site content without wp-admin | `gcb-client-dashboard` |
| Edit-profile, account or avatar pages | `gcb-member-profile` |
| Certificates: a "my certificates" page, the Certificate Name form, the verification page, group admins' certificate tools | `gcb-certificates` |
| Binding anything to real data | `bricks-dynamic-data` |
| Deciding where a template applies | `bricks-templates-conditions` |
| Repeating lessons, modules, events | `bricks-query-loops` |
| Showing or hiding an element | `bricks-element-conditions` |
| Checking your work rendered | `bricks-browser-verify` |

**Calling this suite's abilities:** `gcb/start-here` is a direct MCP tool (`gcb-start-here`). Every other `gcb/…` ability is called through `mcp-adapter-execute-ability` with `ability_name` set to the slash name, for example `gcb/get-course-structure`.

---

## 1. The one rule

**Course, module, lesson and event content lives in WordPress. Bricks templates decide how it looks. Never build the two together.**

Concretely: when the user asks for "a course page" or "a lesson about soil types", you create a **Course / Module / Lesson / Event post** and put the words in its post body. You do not create a Bricks page, and you do not paste the lesson text into a Bricks element.

Then, once, you build a **Single template** that renders every lesson. Not one per lesson. One.

### Why this is not a style preference

Four things break if you build the content into a Bricks page, and three of them are silent.

**Drip and locking act on `the_content`.** `Drip\Content_Guard` empties the post content filter at priority 9999; Content Locking redacts through REST and feeds. Text you typed into a Bricks heading or text element never passes through `the_content`, so **it is not redacted**. A lesson that is supposed to be locked renders its body to anyone who opens the URL. This is the failure mode that matters most — it looks like it works right up until it doesn't.

**Dynamic data needs post context.** `{course_progress_percent}`, `{next_lesson_url}`, `{drip_unlocks_in}` and the rest resolve against the post being rendered. On a standalone page there is no lesson in context and they come back empty.

**Enforcement is server-side and post-based.** The REST API, feeds, oEmbed and comments are all guarded per post. A Bricks page holding lesson text is just a page: none of those guards apply to it.

**A hundred lessons is a hundred pages to maintain.** One template change should reach every lesson. That is the entire point.

### What "content in WordPress" means in practice

* The lesson's **body text** goes in the post content. Use whatever post-writing ability you have.
* Structured facts — start time, capacity, drip rules — go in the post's own fields via the abilities below, not into template text.
* The template holds **layout, styling, navigation, progress readouts and the locked-state panel**. No lesson-specific copy, ever.

---

## 2. Build the template with the Post Content element

On a Lesson (or Course, or Module) Single template, render the body with Bricks' native **Post Content** element. Module templates only exist when Courses > Settings > General > **Module pages** is on (off by default).

**Do not use a Text element bound to `{post_content}`.** Drip redaction runs on the `the_content` filter. Post Content passes through it; a raw tag binding does not, and a locked lesson will leak its body.

The same caution applies to anything that bypasses the content: a video URL in a custom field, a Code element, an embed. If a lesson's real substance lives in one of those, drip will not hide it. Put the substance in the post body.

---

## 3. The condition pair

A locked lesson renders an **empty body**. With nothing else on the page that reads as broken, so the template always carries two containers:

* **The body** — condition `gcb_drip_available` `==` `1`
* **The locked panel** — condition `gcb_drip_available` `==` `0`

The plugin's own usage documentation calls this "the normal way to build a lesson template, not an extra." Treat it as required.

In the locked panel use `{drip_unlocks_in}`, `{drip_unlocks_at}` and `{drip_lock_reason}`. **Both date tags are deliberately empty when the gate is a completion rather than a date** — "after you finish Lesson 2" has no date to show. So condition the "opens in X" line on `empty_not` and give the panel a plain fallback sentence underneath.

The same shape applies to Content Locking, with `gcb_has_access` `==` `1` / `== 0` — real content in one branch, the offer in the other.

### Writing these conditions

Bricks' `bricks/update-element-conditions` ability validates against an allow-list of condition keys. This suite registers its own keys into that list, so `gcb_has_access`, `gcb_in_group`, `gcb_drip_available`, `gcb_lesson_complete`, `gcb_course_complete` and `gcb_module_complete` are all writable through it — and, for group dashboards, `gcb_is_group_admin`, `gcb_has_group_invitation`, `gcb_can_create_group` and `gcb_can_manage_post`.

Two things to know:

* Call **`gcb/list-display-conditions`** first. It returns which of these keys exist on this site, their operators and their allowed values. A condition belonging to a deactivated module is not accepted, and this is how you find that out before the write fails.
* If the write is refused as an unknown key, the site owner has switched off **"Let AI write this plugin family's display conditions"** at **Grasshopper → Settings → AI**. Tell them that, rather than working around it.

`gcb_in_group` takes an **array of numeric group IDs**. Get them from `gcb/list-groups`; never guess.

---

## 4. Telling locked-out visitors how to get in

A condition pair hides the content. It does not tell anyone **why** they can't see it or **what to do about it** — and an empty page with a bare "no access" line is the difference between a paywall that sells and one that annoys.

That is what the **Restricted Content template** is for. It is a template type this suite adds to Bricks, and it renders automatically on any locked post, immediately before or after the real content, for exactly the visitors who lack access.

### Why it beats putting the message in the page template

You build it **once**. It appears on every locked post of every tracked post type, without you adding anything to the Course template, the Lesson template, the Event template and whatever else gets locked later. It is also self-gating: the suite only renders it when the post type is tracked *and* the current visitor lacks access, so you never write an access condition on it yourself.

### Building one

1. **Bricks → Templates → Add New**, and set **Template Type** to **Restricted Content**.
2. In Template Settings, open the **Restricted Content** group and set **Position** — *Before content* (the default) or *After content*. Before is right for a paywall; after suits a teaser that ends in an offer.
3. Set the template's **Conditions**. Read the trap below before you choose them.
4. Build the offer, bound to dynamic data so one template serves every locked post.

### Make it specific with dynamic data

The template renders inside the locked post's own context, so the post tags resolve to the thing the visitor was actually trying to open. Use that — a message naming what they wanted converts, a generic one does not.

* **`{post_title}`** — "*{post_title}* is for members." Now one template speaks accurately on a hundred posts.
* **Split "log in" from "sign up"** with Bricks' own `user_logged_in` condition. A logged-out visitor needs a login link; a logged-in member who still lacks access needs an upgrade, and showing them a login button reads as broken. This is the single highest-value branch in the whole panel — make it before anything else.
* **Split tiers** with `gcb_in_group`. Condition one panel on the visitor being in your entry-level group — "Your Basic membership doesn't include this course" — and another on them being in none of them. Get the IDs from `gcb/list-groups`.
* **On events**, offer the actual route in: `{event_ticket_url}` as the button link, `{event_start}` so they know what they're buying, `{event_spots_remaining}` and `{event_is_full}` for urgency or an honest "sold out, join the waitlist."
* **Always give one clear next step** — a pricing page, a signup form, a Bricks Form that joins a group. A panel that explains the lock without offering a way through it is worse than nothing.

**Never put the locked content in this template.** It renders *to people without access*. Anything you place here is public to exactly the audience you are locking out.

### Locked is not the same as not-yet-released

Keep the two systems apart, because the remedy differs:

* **Content Locking** — "you don't have access." The fix is to buy, join or be granted. That is the Restricted Content template's job.
* **Drip** — "you have access; it isn't open yet." The fix is to wait or finish the previous lesson. That is the `gcb_drip_available` pair from section 3, using `{drip_unlocks_in}`.

Sending a drip-locked learner to a pricing page for something they already paid for is a support ticket. Check which system is actually gating before you write the message.

### Setting its conditions — and the one case that breaks

**A Post Type condition is a perfectly good, supported choice.** Condition the template on `course`, on `event`, on whatever you are writing the offer for, and build a message that speaks to that type. Nothing about the feature discourages this.

**It is also normal to wrap the template's own content in a condition.** The suite already renders this template only for visitors who lack access, so an access condition inside it is belt-and-braces rather than the thing doing the gating — but it costs nothing, it makes the template's intent readable in the builder, and it is the right hook when you want *parts* of the offer to differ (a login link for logged-out visitors, an upgrade link for logged-in ones). Build it that way if you prefer.

**The one case that breaks** is narrow and worth knowing, because the symptom is a blank page rather than an error:

> Do not put a Post Type condition on a Restricted Content template for a post type whose pages are rendered by a **Single template** rather than by their own per-page Bricks data.

That is exactly the Course / Lesson / Event case in this suite, so in practice: **for this suite's own post types, condition on Entire website.** For an ordinary Page or a post you built directly in the Bricks builder, a Post Type condition is fine.

Why the difference. Both a Single template and a Restricted Content template live in Bricks' `body` bucket and compete for the one `content` slot. A Post Type condition scores 7 for each (`Database::screen_conditions()`), they tie, and `$found[ $score ] = $template_id` means whichever Bricks iterates last takes the slot — so this is order-dependent and can differ between sites, which is why it reads as intermittent. If the Restricted Content template takes the slot, `prevent_hijacking_content_slot()` resets it to the post ID. From there:

* The post **has its own Bricks data** (you built that page in the builder) → Bricks renders it, `render_content()` runs, `bricks/content/html_after_begin` fires, and the Restricted Content template renders too. Everything works.
* The post **has no Bricks data of its own** (a Single template was supposed to render it) → `get_bricks_data()` returns false, `single.php` falls through to plain `the_content()`, `render_content()` never runs, and the filter the Restricted Content template hangs off never fires. **Neither template renders.**

Conditioning on **Entire website** sidesteps it entirely: that scores 2, the Single template wins the slot at 7, and the Restricted Content template still renders through its own independent lookup. You lose nothing — the suite already limits rendering to tracked post types and to visitors without access, so the Post Type condition was never what targeted it.

If a site owner reports blank Course or Lesson pages and has a Restricted Content template conditioned on that post type, this is the cause. Change the condition to Entire website.

**Also: a Restricted Content template with no conditions at all never renders.** `find_matching_template()` skips any candidate whose `templateConditions` is empty. Set Entire website rather than leaving conditions blank.

If you need genuinely different offers per post type while staying on Entire website, either build one template and branch inside it, or build several and let each one's own elements decide. To branch on post type, note that **Bricks has no post-type element condition** — use the `dynamic_data` condition with the tag `{post_type}` and compare it to the slug (`gcb_course`, `gcb_lesson`, `gcb_course_module`, `gcb_event`, `gcb_event_collection`).

---

## 5. Dynamic data you should be using

Look for these groups in the tag picker. Bind to them instead of writing anything into the template.

**Courses & Lessons** — work on Course, Module *and* Lesson templates, and inside a Query Loop over any of them:

`{course_id}` `{module_id}` `{module_title}` `{module_lesson_count}` `{course_progress_completed}` `{course_progress_total}` `{course_progress_percent}` `{module_progress_completed}` `{module_progress_percent}` `{module_is_complete}` `{lesson_is_complete}` `{next_lesson_id}` `{next_lesson_url}` `{next_lesson_title}` `{prev_lesson_id}` `{prev_lesson_url}` `{prev_lesson_title}` `{course_resume_url}` `{course_resume_id}` `{course_resume_title}` `{course_ungrouped_lesson_ids}` `{course_ungrouped_lesson_count}`

`{course_id}` and `{module_id}` both mean "the one in play here" — the course whether you are on a course, a lesson or a module; the module whether you are on a module or a lesson. That is what lets the same block move between templates unchanged. There is one tag per fact; if you are reaching for a second way to get something, you have the wrong tag.

**Course teachers:** list them with a **Course Teachers** loop (WordPress users, so `{wp_user_*}` tags inside; empty Course ID = the course of the course, module or lesson in context). `{course_teacher_ids}` is empty when a course has none, for hiding the section. Condition `gcb_is_course_teacher` shows something only to the course's teachers. "Courses I teach": a Posts query of Course with meta `_gcb_course_teacher` = `{wp_user_id}`. Teachers are set on the course's edit screen, never in a template.

**Content drip:** `{drip_is_available}` `{drip_unlocks_at}` `{drip_unlocks_in}` `{drip_lock_reason}` `{course_enrolled_at}` `{course_available_lesson_ids}`

**Events:** `{event_start}` `{event_end}` `{event_format}` `{event_location_url}` `{event_location_text}` `{event_virtual_url}` `{event_capacity}` `{event_calendar_url}` `{event_series_calendar_url}` `{event_google_calendar_url}` `{event_ticket_url}` `{event_attendee_count}` `{event_spots_remaining}` `{event_is_full}` `{event_waitlist_count}` `{event_user_status}` `{event_user_is_confirmed}` `{event_user_is_waitlisted}` `{event_user_waitlist_position}` `{event_user_can_rsvp}` `{event_user_attendance}` `{event_user_checkin_url}` `{event_user_checkin_qr}`. The last two are the viewer's own ticket (a link and an inline SVG QR code, `{event_user_checkin_qr:300}` for the size): put them only on a page each attendee sees for themselves, never inside an attendee loop. Hosts check people in on the front end with the **Event Check-in** element (`gcb-events-checkin`; condition `gcb_events_can_checkin`): never assemble one from loops or forms.

**Tickets** (sold through WooCommerce or SureCart with Grasshopper's Community Commerce): `{event_is_ticketed}` (branch the free RSVP form against buy buttons; a ticketed event refuses free RSVPs) `{event_tickets_on_sale}` `{event_tickets_from_price}` `{event_ticket_url}` (the first ticket on sale) `{event_user_pass_includes}` (on a session: the viewer's collection pass admits them). For several tickets, an **Event Tickets** loop with `{ticket_name}` `{ticket_price}` `{ticket_remaining}` `{ticket_sold}` `{ticket_is_sold_out}` `{ticket_is_on_sale}` `{ticket_sales_end}` `{ticket_buy_url}` `{ticket_product_url}` `{ticket_source}` `{ticket_includes_session}`. Set up products this way: price tiers of one kind of seat (sliding scale, early bird) are variations of one product, linked as one ticket; ticket types such as Regular and VIP are separate products, one ticket each, so each has its own stock and waitlist. **Each sold-out ticket has its own waitlist**: a seat that comes back is held for the first person, who gets a buy link. Join with the RSVP to event action's **Ticket ID** `{ticket_id}` inside the Event Tickets loop (shown on `{ticket_waitlist_open}`), leave with Cancel RSVP's **Ticket ID**; `{ticket_waitlist_count}` `{ticket_user_is_waitlisted}` `{ticket_user_waitlist_position}` `{ticket_user_offer_url}` `{ticket_user_offer_expires}`; the Event Waitlist loop's **Ticket ID** lists one ticket's queue. `{ticket_remaining}` and `{ticket_is_sold_out}` leave out held seats. A buyer of several seats holds one ticket each: list them with a **My Tickets** loop (the viewer's own rows; `{attendee_checkin_url}` and `{attendee_checkin_qr}` work only there), on the viewer's own page only.

**Cancelled and recurring events:** `{event_is_cancelled}` (badge it and hide the RSVP form; a cancelled event refuses RSVPs). A recurring event is a series of ordinary events, one per date, in one collection: `{event_is_recurring}` `{event_recurrence}` (the pattern in words) `{event_series_position}` `{event_series_count}` `{event_series_is_next}` `{event_series_next_url}` `{event_series_next_start}` `{event_series_id}`. All dates of a series: a Posts query of Events, meta `_gcb_events_series` = `{event_series_id}`, ordered by `_gcb_events_start`. To show only each series' next date in an events list, give the card a condition with two OR groups: `{event_is_recurring}` empty, or `{event_series_is_next}` not empty.

**Event Collections** (`gcb_event_collection`, a festival or conference): every `{event_*}` tag above also works on a collection. Its events ("sessions") are ordinary events whose parent is the collection: `{event_is_collection}` `{event_collection_id}` `{event_collection_title}` `{event_collection_url}` `{event_requires_collection}` `{event_collection_user_status}` `{event_session_count}` `{event_host_ids}`. List a collection's sessions with a native Posts query, Child of `{post_id}` (or `{event_collection_id}` on a session); collections plus standalone events with post types Event + Event Collection, Child of `0`. For an agenda by day, an **Event Collection Days** loop with `{collection_day_date}`, and inside it a Posts query (Child of `{post_id}`) with two DATETIME meta clauses on `_gcb_events_start`: `>=` `{collection_day_from}` and `<=` `{collection_day_to}` — never one BETWEEN clause. An **Event Hosts** loop yields WordPress users, so use `{wp_user_*}` tags inside it. A session that sells its own tickets still takes free RSVPs from pass holders whose pass includes it: show the RSVP form on `{event_user_can_rsvp}` not empty, and the buy buttons on `{event_is_ticketed}` not empty with `{event_user_pass_includes}` empty.

Inside an **Event Attendees** or **Event Waitlist** loop: `{attendee_name}` `{attendee_avatar}` `{attendee_status}` `{attendee_position}` `{attendee_date}` `{attendee_is_guest}` `{attendee_source}` `{attendee_user_id}` `{attendee_attendance}` (`attended` / `no_show` / empty). `{attendee_source}` reads "RSVP" or "Ticket (WooCommerce)" / "Ticket (SureCart)"; `{attendee_ticket_name}` is the ticket's name. `{attendee_email}` and `{attendee_user_id}` both exist — do not put either on a public template.

**Paid Access** (Grasshopper's Community Commerce): `{gcb_access_expires}` `{gcb_access_expires_days}` `{gcb_access_is_subscription}` describe the viewer's paid access to one group: a group ID argument (`{gcb_access_expires:12}`) or the enclosing Groups loop. Empty for lifetime access. Condition `gcb_paid_access_ends_within`, value `7` or `7:12`, for a renew banner. A paywall is the Restricted Content template with a link to the pricing page; there is no buy-link tag.

**Content Locking:** `{gcb_accessible_<post_type>_ids}`, one per tracked post type. Selectable in a Query Loop's **Include** field, which is how you build a "my courses" listing.

**Google Sign-In:** put `{gcb_google_sign_in_url}` in a Button's link on the login or registration page; it returns people to the page's `?redirect_to=`, so do not add a redirect of your own. `{gcb_google_sign_in_error}` is the message after a failed attempt and empty otherwise, so give its Text element a "not empty" condition. The button is an ordinary styled Button; there is no Google script or widget to embed.

**Groups:** `{gcb_group_id}` `{gcb_group_name}` `{gcb_group_description}` `{gcb_group_visibility}` `{gcb_group_role}` `{gcb_group_member_count}` — each takes a group ID (`{gcb_group_name:12}`) or, with none, means the group of the enclosing Groups / Group members / Group invitations loop. A private group's name resolves empty for anyone who is not a member, an invitee or a site administrator; that is deliberate, not a bug to work around. `{gcb_my_group_ids}` `{gcb_admin_group_ids}` `{gcb_pending_invitation_group_ids}` `{gcb_pending_invitation_count}` describe the viewer. Inside a **Group members** loop: `{gcb_member_user_id}` `{gcb_member_display_name}` `{gcb_member_joined}` `{gcb_member_role}` — there is no email tag, deliberately. Inside a **Group invitations** loop: `{gcb_invitation_invitee}` `{gcb_invitation_user_id}` `{gcb_invitation_invited_by}` `{gcb_invitation_date}`.

**Group Content:** `{gcb_owner_group_id}` `{gcb_owner_group_name}` for the current post; `{gcb_group_post_ids:12}` (or `{gcb_group_post_ids}` in a Groups loop) in a Posts loop's **Include** field lists a group's published posts. A ticked Group Content type with no public page (a group FAQ) is in the Posts loop's Post type list: show `{post_title}` and `{post_content}` in the loop, never link to the post. `{gcb_group_post_status}` (`:key` for the slug) and `{gcb_group_post_deleted_on:M j, Y}` (trash only) describe the current post to people who manage it, and are empty for everyone else. Inside a **Gallery images** loop: `{gcb_gallery_image}` (for an Image element) `{gcb_gallery_image_id}` `{gcb_gallery_image_alt}` `{gcb_gallery_image_caption}` and `{gcb_gallery_post_id}` (the post the gallery belongs to; `{post_id}` is the photo there). `{gcb_relationship_options:<field key>}` (`:any` for any published post; a trailing group ID on a Create page outside a Groups loop) gives a link picker's options as `ID:Title` lines.

**Certificates** (the Certificates module): `{certificate_title}` `{certificate_full_name}` `{certificate_status}` (`:key` for `valid` / `pending` / `revoked`) `{certificate_number}` `{certificate_code}` `{certificate_hours}` `{certificate_completed_date}` `{certificate_issued_date}` `{certificate_completed_datetime}` `{certificate_issued_datetime}` `{certificate_timezone}` `{certificate_issuer}` `{certificate_missing}` `{certificate_download_url}` `{certificate_verify_url}` `{certificate_pdf_url}` `{certificate_revoked_reason}` describe the certificate in context: a **My Certificates** or **Group certificates** loop row, the verification page's certificate, or the viewer's own for the course, event or collection being viewed or looped. `{certificate_name}` (the viewer's Certificate Name, to prefill the form) and `{certificate_details_url}` work anywhere. There is no holder email tag, deliberately. Conditions: `gcb_certificate_status` (none / pending / valid / revoked), `gcb_has_certificate_name`, `gcb_can_manage_group_certificates`.

**Notifications:** `{gcb_unread_notification_count}` works anywhere. The rest only resolve inside a **My Notifications** query loop: `{gcb_notification_title}` `{gcb_notification_message}` `{gcb_notification_url}` `{gcb_notification_date}` `{gcb_notification_type}` `{gcb_notification_category}` `{gcb_notification_is_unread}` `{gcb_notification_object_id}` `{gcb_notification_id}`.

**Comments** (the Comments module): inside a **Comments** loop item, `{gcb_comment_author_name}` `{gcb_comment_author_avatar}` `{gcb_comment_content}` `{gcb_comment_date}` `{gcb_comment_date_relative}` `{gcb_comment_permalink}` `{gcb_comment_parent_author_name}` `{gcb_comment_author_badge}` `{gcb_comment_depth}` `{gcb_comment_reply_count}` `{gcb_comment_reaction_total}` `{gcb_comment_my_reaction_name}` `{gcb_comment_my_reaction_icon}` `{gcb_comment_reactors}`; inside a **Comment reactions** item, `{gcb_reaction_name}` `{gcb_reaction_icon}` `{gcb_reaction_count}` `{gcb_reaction_reactors}`; `{gcb_comments_count}` inside the Comments element. The "who reacted" tags are empty unless the site's `comments.reactor_visibility` setting allows it, deliberately.

---

## 6. Query loops instead of hand-built lists

**A course's lessons:** Query Loop, post type Lesson, **Post Parent** set to `{course_id}`. No Order By needed — a Lesson-only loop sorts itself into course position automatically, and keeps doing so after the course starts using modules.

**A course's modules:** Query Loop, post type Module, **Child of** `{post_id}`, Order By **Menu order**.

**A module's lessons:** inside the module loop, a Lesson loop with **Child of** `{module_id}`. Inside a module loop, `{module_id}` is the module being looped, so each module lists only its own lessons, in order. Do not use `{post_id}` or `{course_id}` here: those list every lesson in the course under every module.

**A course's lessons that are in no module:** a Lesson loop outside the module loop, **Include** `{course_ungrouped_lesson_ids}`, Order By **Post include order**. Hide the section when `{course_ungrouped_lesson_count}` is `0`.

**"My courses":** Query Loop over Course with **Include** set to `{gcb_accessible_gcb_course_ids}`.

**A member's certificates:** Query type **My Certificates (Grasshopper's Community Builder)**, always the viewer's own. **A group's certificates** for its admins: **Group certificates (Grasshopper's Community Builder)** with Group ID `{gcb_group_id}`; its tools are Form actions (Revoke / Reinstate / Reissue / Issue certificate). Load `gcb-certificates`.

**A member's notifications:** Query type **My Notifications (Grasshopper's Community Builder)**. Always the current viewer's — there is no setting for showing anybody else's, deliberately.

**A group dashboard:** Query type **Groups (Grasshopper's Community Builder)** (source "Groups I admin" for the admin's dashboard, or "Public groups directory" for a follow page); nest **Group members (Grasshopper's Community Builder)** with Group ID `{gcb_group_id}` for the member list — it shows rows only to that group's admins — and **Group invitations (Grasshopper's Community Builder)** for pending invites (no Group ID = the viewer's own). A group's published posts: an ordinary Posts loop with **Include** `{gcb_group_post_ids}`. Its drafts, posts waiting for review and trash: **Group posts (Grasshopper's Community Builder)** with a **Status**; it shows rows only to that group's admins, and Bricks' own Posts loop cannot list anything unpublished. It sorts by **Order by** (`gcbGroupPostsOrderBy`: `modified` by default, `date`, `title`, `menu_order`, `include`) and **Order** (`gcbGroupPostsOrder`: `ASC` / `DESC`). **Child of** (`gcbGroupPostsParent`) lists a course's lessons and modules, a module's lessons or a collection's sessions, which belong to the group through their parent.

**Group admin actions are Bricks Form actions, not abilities.** Create / Update / Delete group, Manage group member (invite, remove, make admin, demote, cancel invitation), My group membership (accept, decline, leave), Create / Update / Trash / Restore group post, Remove / Update gallery image, and Connect / Disconnect posts. **Putting things in order is never a form or Up / Down buttons: it is dragging.** A list the group puts in order (testimonials, a FAQ) is a Group posts loop with `gcbGroupPostsOrderBy: "menu_order"` (not descending) and `gcbReorder: true` (**Reorder by dragging**) on the looping element; the group's admins drag rows, or use the keyboard, and each drop saves with no reload. An element in the row with the attribute `data-gcb-drag-handle` is the handle; without one the whole row drags. Readers get a Posts loop ordered by menu order, ascending. **A photo gallery on a group post** is an ACF Gallery or Meta Box image field: on Create / Update group post add a row to `gcbGpcGalleries` / `gcbGpuGalleries` (`file`: the ID of a File field with Max. files above 1; `field`: the gallery field, `metabox:<field id>` or `acf:<field key>`; on Update `mode`: `add` or `replace`). Manage it with a **Gallery images (Grasshopper's Community Builder)** loop (`gcbGalleryPostId`, empty for the current post; `gcbGalleryField`; `gcbReorder: true` to drag photos into order), each row with a Remove gallery image form (`gcbGirPostId`, `gcbGirField`, `gcbGirImageId`) and an Update gallery image form (`gcbGiuPostId`, `gcbGiuField`, `gcbGiuImageId`, `gcbGiuAlt`, `gcbGiuCaption`), the post and image coming from hidden fields set to `{gcb_gallery_post_id}` and `{gcb_gallery_image_id}`. Show a gallery to readers with Bricks' own Image Gallery element on the field. Group admins never get the media library. **Linking a group post to other posts** (volunteers to an event, a shared venue) is an MB Relationships relationship, a Meta Box Post field or an ACF Relationship field, keyed `mb_relationship:<relationship id>:<from|to>` (the side the group's post is on), `metabox:<field id>` or `acf:<field key>`. On Create / Update group post add a row to `gcbGpcRelationships` / `gcbGpuRelationships` (`field`; `value`: `{{field_id}}` of a Checkbox field, or Select / Radio for a field holding one post, with `valueLabelOptions: true` and options `{gcb_relationship_options:<field key>}`; `scope`: `group`, the default, or `any`, matching the tag's `:any`). With `gcbGpuPrefill: true` the picker shows the current links and replaces them; without it, ticked posts are only added. One at a time, e.g. an Assign button on each card of a loop: **Connect posts** (`gcbLncPostId`, `gcbLncField`, `gcbLncTargetId` from a hidden field set to `{post_id}`, `gcbLncScope`) and **Disconnect posts** (`gcbLndPostId`, `gcbLndField`, `gcbLndTargetId`). Only published posts the admin can read are offered, and only the group's own post is written. Show links to readers with Bricks' own query loops on the relationship or field. On a Create or Update group post form, `gcbDraftButton: true` adds a Save Draft button beside the form's own, and `gcbRequiredToPublish: true` on a field (instead of `required`) lets a draft leave it empty. An edit form is a Group posts loop with **Only these post IDs** `{url_parameter:post}` around an Update form with `gcbGpuPrefill: true`, its Post ID a hidden field set to `{post_id}`. Put the group ID in a hidden field set to `{gcb_group_id}` and point the action's Group ID at `{{that_field}}`. Gate each form with the matching condition (`gcb_is_group_admin`, `gcb_can_manage_post`) — the action refuses the wrong person on the server anyway, but a form that always errors is a broken page. For Delete group, the form needs a text field where the person types the group's name.

**A course or event a group runs** is built from the same Create / Update group post forms, with Course or Event ticked under Group Content (Event brings Event Collection with it, for collections and repeats) and the course, event or collection owned by the group. Lessons, modules and a collection's sessions belong to the group *through their parent*: nothing to tick or own for them, and list them with a Group posts loop **Child of** the course, the module (`{post_id}` inside a modules loop) or the collection. Courses adds settings to those actions: a lesson's or module's course `gcbGpcCourseId` (required, a course the group owns), a lesson's module `gcbGpcModuleId` / `gcbGpuModuleId` (`0` ungroups; a lesson never changes course from a form), one drip rule `gcbGpcDrip` / `gcbGpuDrip` (`none`, `delay`, `date`, `after_lesson`, `after_module`, with `…DripAmount`, `…DripUnit`, `…DripAnchor`, `…DripDate`, `…DripTarget`) and, on a course, `gcbGpcSequential` / `gcbGpuSequential`. For the module and drip-target Selects, turn on Value:label options and use `{course_module_options}` / `{course_lesson_options}` (empty for anyone who can't edit the course). New lessons go to the end of their module; **Reorder by dragging** on a Group posts loop **Child of** the module or the course (ordered by menu order) reorders a lesson within its module and a module within its course. Events adds an event's details as `gcbEvGpc…` / `gcbEvGpu…` + `Start`, `End`, `Timezone`, `Format`, `Address`, `MapLink`, `MeetingLink`, `Capacity`, `Collection` (a collection the group owns, `0` detaches) and a repeat (`RepeatFreq` `daily` / `weekly` / `monthly` / `dates`, `RepeatEvery`, `RepeatDays`, `RepeatMonthly`, `RepeatUntil`, `RepeatDates`). Map each to a form field as `{{field_id}}`; a Date picker on these forms submits `Y-m-d H:i` whatever the site's date format. Running the event is five more Form actions, open to the group's admins and the event's hosts: **Cancel or reinstate event date** (`gcb_events_cancel_date`), **Message attendees** (`gcb_events_message_attendees`), **Manage attendee** (`gcb_events_manage_attendee`: add a member of the owning group by user ID or a guest by name and email, remove, mark attended / no-show / clear, with the row from a hidden field set to `{attendee_id}` in an Event Attendees loop), **Link ticket** (`gcb_events_link_ticket`, its item a select whose options are `{gcb_ticket_item_options}`, the products a site admin assigned to that group) and **Unlink ticket** (`gcb_events_unlink_ticket`, a hidden field set to `{ticket_id}` in an Event Tickets loop). A row tag typed straight into an action setting finds no row when the form is sent: put it in a hidden field and map `{{field_id}}`, as for `{gcb_member_user_id}`.

Never enumerate lessons as static elements. The list changes when the site owner adds one.

---

## 6a. The notification bell is an element, not something you assemble

This family ships exactly one element for this, and this is it: **Notifications** (`gcb-notifications`). Use it rather than building a bell out of a Div, a Dropdown and a query loop.

It exists because two things cannot be expressed in the builder: knowing the viewer's unread count, and marking a notification read when it is clicked. Everything you can *see* is an ordinary child element — insert the element and you get a bell, a panel and a notification row, all of which you restyle, replace or delete as normal.

**The panel inside it is Bricks' own Dropdown element.** There used to be a second element of ours, `gcb-notifications-panel`; it is gone. Do not look for it, and do not try to recreate it — the Dropdown is what opens and closes the panel, keeps it inside the viewport, and renders the accessible toggle button, and it is styled from the Dropdown's own Content control group like any other dropdown on the site.

Four things worth knowing before you conclude something is broken:

* **The default child tree arrives already wired.** The row inside the panel is a Block with its query loop and its unread condition pre-set. Do not re-configure them.
* **The panel's own styling lives on the Dropdown, in its Content group** — background, min-width, border, shadow, typography, and the per-item controls that target the notification rows. Not on the wrapper.
* **Conditions do not evaluate on the Bricks canvas** — that is Bricks' own behaviour for every condition, not this element's. A read marker and an unread marker both render while editing. Check the live page.
* **Sample rows appear in the builder** when the person editing has no notifications, so there is something to style. They are not on the live site and they do not link anywhere.

The unread dot is the one thing the element draws itself, and it has its own controls (background, size, radius, offset, optional count). Everything else is yours.

**Notification preferences are an element too:** **Notification preferences** (`gcb-notification-preferences`). Members switch each notification category, and each of their groups, on or off in the site and by email; the grid depends on the member, so a Bricks Form cannot express it. The old "Save notification preferences" form action is removed — never build a preferences form. Put the element on a page and set that page as the **Preferences page** under Notifications → Settings → Email.

---

## 6b. A comment thread is an element too

With the Comments module on, use the **Comments** element (`gcb-comments`). Do not assemble a thread from Bricks' Post Comments element plus custom code, and do not build your own comment form: the element is what posts, replies, edits, deletes and reacts without a reload, and its form is Bricks' own Form with the **Post comment (Grasshopper's Community Builder)** action.

* It arrives as a working thread of ordinary child elements. Restyle or delete them; keep their `data-gcb-comment-*` attributes, which the script relies on.
* Replies are one flat **Threaded** loop. Indent the looped item with `margin-inline-start: calc(var(--gcb-depth) * 2rem);`, never a loop per level.
* Reactions show in one of three modes set on the element (All, Primary + picker, Just picker). The reactions themselves are managed by the site owner on **Community Builder › Comment Settings**; no ability writes them. `gcb/comment-settings` reads them.
* Who may comment, moderation, threading depth and paging come from Settings › Discussion. Don't rebuild them with conditions.
* A course's teachers and an event's hosts lead the thread: their comments carry a badge (`{gcb_comment_author_badge}`, shown on condition `gcb_comment_author_has_badge`; the default tree has it beside the name), they can delete any comment there (the Delete button's `gcb_comment_can_delete` already allows it), and they are notified about new comments. The badge text is set on Comment Settings › Badges or with `gcb/set-comment-badge`; never hard-code "Teacher" in a template.

Load `gcb-comments` for the loops, tags and conditions.

---

## 7. Use the suite's abilities for structure, not raw post fields

A generic post-writing ability can usually set `parent` and `menu_order` directly. **Do not use it for course structure.** Those writes skip the cache flush and the actions that keep course shape and progress records consistent — harmless across separate requests, wrong within one, which is exactly the case you hit when you make several calls in a row.

| To do this | Call |
|---|---|
| See a course's shape before changing it | `gcb/get-course-structure` |
| Add a lesson or a module to a course | `gcb/create-lesson` / `gcb/create-module` |
| Put a lesson in a course / detach it | `gcb/set-lesson-course` |
| Position a lesson | `gcb/set-lesson-order` |
| Group a lesson under a module | `gcb/set-lesson-module` |
| Reorder the modules themselves | `gcb/set-module-order` |
| Read or replace drip rules | `gcb/get-drip-rules` / `gcb/set-drip-rules` |
| See or grant access to a post | `gcb/list-post-access` / `gcb/grant-post-access` |
| Groups and membership | `gcb/list-groups`, `gcb/create-group`, `gcb/add-user-to-groups` |
| A group's members and roles | `gcb/list-group-members`, `gcb/set-group-member-role` |
| Which group owns a post | `gcb/set-post-owner-group`, `gcb/group-content-settings` |
| How an event is doing, and who signed up (read only) | `gcb/get-event-attendance` / `gcb/list-event-attendees` |
| Switch a course's or event's certificate on, set its hours | `gcb/get-certificate-settings` / `gcb/set-certificate-settings` |
| Choose default certificate templates (site-wide or per post type) | `gcb/set-certificate-defaults` |
| List, issue, revoke, reinstate or correct certificates | `gcb/list-certificates`, `gcb/issue-certificate`, `gcb/revoke-certificate`, `gcb/reinstate-certificate`, `gcb/reissue-certificate` |
| How comments and reactions are set up | `gcb/comment-settings` (change its settings with `gcb/update-settings`, `comments.*`; badge text with `gcb/set-comment-badge`) |
| Any suite setting | `gcb/get-settings` / `gcb/update-settings` |
| Translate a course, a collection or one event (Polylang) | `gcb/translate-course`, `gcb/translate-collection`, `gcb/translate-event` |
| Link existing posts as translations of each other (Polylang) | `gcb/link-translations` |

Always read before you write. `get-course-structure` returns current positions; `get-drip-rules` returns the rule types this site accepts, so you never have to guess a field name.

**A lesson's position means different things in different courses.** With no modules it is the position in the course. With modules it is the position *within its module*, and `gcb/set-module-order` decides where that whole block sits. Read the structure first or you will produce a confident, wrong ordering.

**Drip rules decide what a paying learner can open.** A wrong rule locks people out and they notice before the site owner does. `gcb/set-drip-rules` is all-or-nothing and returns a plain-English description of what it stored — read that back to the user before moving on.

---

## 8. Things that will catch you out

**Editors bypass drip entirely.** Your own view of a locked lesson is not what a learner sees. Verify locked states logged out or in a private window, or you will report a working paywall that shows everyone everything.

**A Restricted Content template conditioned on a post type blanks the page — but only for post types rendered by a Single template.** That is the Course / Lesson / Event case, so for this suite's types condition it on *Entire website*. See section 4 for the mechanism. If a site owner reports blank course or lesson pages and has a Restricted Content template, check this first; it is the most likely cause and the fix is one setting.

**An empty lesson body logged out is drip, not Content Locking.** Content Locking does not filter `the_content` at all. If content is disappearing, check drip rules first.

**Bricks' `postTypes` global setting gates the builder only.** It does not control whether a template renders for a post type. Adding a CPT there will not fix a rendering problem, and removing one will not cause it.

**Abilities can be switched off.** Everything in section 6 has an individual toggle at **Grasshopper → Settings → AI**, plus a master switch. If a call comes back saying the ability is switched off for this site, that is a deliberate choice by the site owner — report it, name the screen, and do not look for another route to the same write.

---

## 8a. Multilingual sites (Polylang)

Applies when the abilities return `lang` on posts. Untranslated content behaves as usual.

**A post and its translations are one post.** Seats, attendees, tickets, progress, drip clock, certificates, access, teachers, hosts and comments live on the default-language version and every translation shows them; only the text, and a course's lessons or a collection's sessions, are per language. Trashing, restoring or deleting any translation does the same to every language, whoever does it (wp-admin, a front-end Trash form, deleting a group, an ability, your own script or test cleanup). To remove one language only, unlink it in Polylang's Languages box first.

**Every Bricks template needs a twin in each language.** Bricks only picks templates in the page's language: a French lesson with no French Lesson template renders without it, and a French page with no French header has no header. After building or changing a template, make or update its translation (Polylang's Languages box on the template copies the Bricks content; `gcb/link-translations` links an existing copy). The same goes for headers, footers and Restricted Content templates.

**Loops follow the page's language.** On `/fr/` a Posts loop lists French posts (a course's modules and lessons, a collection's sessions, `{gcb_group_post_ids}`), and My Tickets shows each ticket's event in the page's language. Don't add a language filter or hard-code IDs from one language. The exception is the **Group posts** loop, a management list: it lists every translation as its own row.

**Settings text has per-language fields.** Notification categories, automatic notification wording, group names and descriptions, comment badges and reactions, certificate templates and Events notices each have a field per language under the main one; an empty field falls back to the main text. Fill those in; never put another language's wording in a template.

**Abilities take `lang`.** `gcb/create-lesson` and `gcb/create-module` write in the course's language, or in `lang` (into the course's translation in that language). `gcb/get-course-structure` with `lang` reads that translation. Make a whole translation with `gcb/translate-course` or `gcb/translate-collection` (drafts, titles left for translating; running again adds only what's missing), and link posts made separately with `gcb/link-translations`. A lesson can't be moved into a course in another language.

---

## 9. Before you say you are done

1. The lesson body is in the **post**, not in a Bricks element.
2. The template uses the **Post Content** element.
3. Both halves of the condition pair exist, and the locked panel says something useful when there is no date to show.
4. If content is locked rather than dripped, a **Restricted Content template** tells the visitor how to get in, its conditions are not left empty, and on this suite's own post types it is conditioned on **Entire website**.
5. That message names what they were trying to open and offers one clear next step.
6. Lists are **query loops**, not enumerated elements.
7. You viewed the page **logged out** — or in a private window — and the locked state actually locks *and* the offer actually shows.
8. Nothing in the template contains copy belonging to one specific lesson.
9. On a multilingual site, every template you touched has its twin in each language, and you checked the page in each language.

If you cannot verify item 7, say so plainly rather than reporting the build as finished.
