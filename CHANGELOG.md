# Grasshopper's Community Skills — Changelog

One short line per change. This package is versioned separately from the plugins.

## Unreleased

* `gcb-start-here`, `gcb-group-surfaces`, `gcb-client-dashboard`, `gcb-course-structure`: on multilingual sites a post and its translations are one post; trashing, restoring or deleting any translation does the same to every language (core 2.3).
* `gcb-start-here`, `gcb-course-templates`, `gcb-event-templates`, `gcb-group-surfaces`, `gcb-frontend-build`: building multilingual sites: a template twin per language, what translations share, how loops behave on `/fr/`, checking each language and a language switcher in headers (core, Courses and Events 2.3).
* `gcb-course-structure` and `gcb-start-here`: creating lessons and modules with `gcb/create-lesson` and `gcb/create-module`, `lang` on the course abilities, and translating a course or collection (`gcb/translate-course`, `gcb/translate-collection`, `gcb/translate-event`, `gcb/link-translations`) (core, Courses and Events 2.3).

## 1.3.0

* `gcb-event-templates` and `gcb-start-here`: waitlists on paid events (Join and Leave forms with **Ticket ID**, held-seat tags, the waitlist loop's **Ticket ID**), and setting up ticket products: price tiers as variations of one product, ticket types such as Regular and VIP as separate products (Events 2.2.0).
* `gcb-group-surfaces` and `gcb-start-here`: linking group posts to other posts (the Relationships picker, `{gcb_relationship_options}`, Connect and Disconnect posts) (core 2.2.0).

## 1.2.0

* `gcb-client-dashboard` (new): a front-end dashboard where a developer's client adds, edits, orders and deletes site content without wp-admin, through one group of site editors; interviews the developer on which content types to include.
* `gcb-event-templates` and `gcb-start-here`: ticking Event under Group Content allows Event Collection too; loop-row tags go through a hidden field in Form action settings (Events 2.2.0).
* `gcb-course-structure`, `gcb-event-templates`, `gcb-group-surfaces` and `gcb-start-here`: courses and events a group runs from the front end (lessons, modules, ordering and drip; event details, repeats, cancelling, attendees and tickets), and the Group posts loop's **Child of** (core 2.2.0, Courses 2.2.0, Events 2.2.0).
* `gcb-group-surfaces` and `gcb-start-here`: group post drafts, Required to publish, the **Group posts** loop, and restoring trashed posts (core 2.2.0).
* `gcb-group-surfaces` and `gcb-start-here`: group post types with no public page, such as a group FAQ (core 2.2.0).
* `gcb-group-surfaces`, `gcb-course-structure`, `gcb-client-dashboard` and `gcb-start-here`: putting group posts in order with **Reorder by dragging** and the Group posts loop's **Order by**, and removing a featured image (core 2.2.0).
* `gcb-group-surfaces` and `gcb-start-here`: photo galleries on group posts (the Galleries setting, the **Gallery images** loop, Remove and Update gallery image) (core 2.2.0).

## 1.1.0

* `gcb-member-profile`: the **User Profiles** module (was Profile Photos) and its **Update account details** form action for name, email and password (core 2.1.0).
* `gcb-course-templates`: course teachers (the Course Teachers loop, `{course_teacher_ids}`, `gcb_is_course_teacher`) (Courses 2.1.0).
* `gcb-comments`, `gcb-event-templates` and `gcb-start-here`: teacher and host badges (`{gcb_comment_author_badge}`, `gcb_comment_author_has_badge`, `gcb/set-comment-badge`), and their delete rights and notifications (core, Courses and Events 2.1.0).
* `gcb-event-templates` and `gcb-start-here`: front-end check-in is the **Event Check-in** element (Events 2.1.0).

## 1.0.1

* The name is written Grasshopper's Community Skills.
* `gcb-certificates` and `gcb-start-here`: `gcb/set-certificate-defaults` (per-post-type default templates), the template order, and certificates issuing in the course's or event's language (core 2.0.1).
* `gcb-certificates`: the verification page per language (Polylang twins of the Certificate Verification template).

## 1.0.0

* Breaking: the package is now Grasshopper's Community Skills (`grasshopper-community-skills`) for Grasshopper's Community Builder 2.0.0. Every skill is `gcb-*` (`gcb-start-here`, `gcb-course-templates`, …), the tags are `{gcb_*}`, the abilities `gcb/*`, the install path `~/.bricks/skills/grasshopper-community-skills` and the scripts `gcb-skills-update-check` and `gcb-skills-upgrade`. Delete the old `bce-*` skill folders and install this package; `bce-skills` 0.5.0 says the same.
* `gcb-course-templates` and `gcb-start-here`: modules have no pages unless Courses > Settings > General > Module pages is on (Courses 1.2.0).

## 0.4.0

* `bce-notifications`: the "Mark notifications as read" interaction action, and the bell marking link-less notifications read on open.
* New `bce-certificates` skill: certificate pages, the Certificate Name form, the verification template, group admins' certificate tools and the certificate abilities.
* `bce-group-surfaces` and `bce-member-profile` point to `bce-certificates`; `bce-start-here` routes to it.
* New `bce-comments` skill: the Comments element, reaction display modes, comment loops, tags, conditions and the Post comment form action.
* `bce-start-here` routes comment threads to `bce-comments`.

## 0.3.0

* Events: add-to-calendar tags (`.ics` download and Google Calendar link).
* Events: recurring events (series tags and recipes), cancelled events and `{event_location_text}`.
* Events: pass holders RSVP to festival sessions that sell their own tickets.
* `bce-event-templates` covers paid tickets (Event Tickets and My Tickets loops, ticket tags), collections and hosts.
* Post-type slugs in `bce-content-locking` and `bce-start-here` are the real ones (`bce_course`, `bce_lesson`, `bce_event`).
* `bce-start-here` updated to match the latest Bricks Community build guide.

## 0.2.0

* `bce-notifications`: preferences pages use the new Notification preferences element; the removed form action is gone from the guidance. Covers notification categories (including the locked Admin category), the Send action's Category setting and the `{bce_notification_category}` tag (Bricks Community Extension 0.18.0).
* New `bce-member-profile` skill: front-end profile and account pages that keep working when members are blocked from wp-admin and the REST API.
* `bce-content-locking` mentions Block wp-admin and points profile pages to `bce-member-profile`.

## 0.1.1

* Install and update now run entirely with git, so an agent can do either from a pasted prompt without hitting a blocked download.
* `bce-start-here` updated to match the latest Bricks Community build guide.

## 0.1.0

* First release: nine `bce-` skills covering courses, drip, content locking, events, groups and notifications.
* Content locking: Private Site, the no-access page and `{bce_no_access_post_id}`.
