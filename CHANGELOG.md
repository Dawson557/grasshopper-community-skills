# Grasshopper Community Skills — Changelog

One short line per change. This package is versioned separately from the plugins.

## Unreleased

* `gcb-course-templates` and `gcb-start-here`: modules have no pages unless Courses > Settings > General > Module pages is on (Courses 1.2.0).

## 0.4.0

* `gcb-notifications`: the "Mark notifications as read" interaction action, and the bell marking link-less notifications read on open.
* New `gcb-certificates` skill: certificate pages, the Certificate Name form, the verification template, group admins' certificate tools and the certificate abilities.
* `gcb-group-surfaces` and `gcb-member-profile` point to `gcb-certificates`; `gcb-start-here` routes to it.
* New `gcb-comments` skill: the Comments element, reaction display modes, comment loops, tags, conditions and the Post comment form action.
* `gcb-start-here` routes comment threads to `gcb-comments`.

## 0.3.0

* Events: add-to-calendar tags (`.ics` download and Google Calendar link).
* Events: recurring events (series tags and recipes), cancelled events and `{event_location_text}`.
* Events: pass holders RSVP to festival sessions that sell their own tickets.
* `gcb-event-templates` covers paid tickets (Event Tickets and My Tickets loops, ticket tags), collections and hosts.
* Post-type slugs in `gcb-content-locking` and `gcb-start-here` are the real ones (`gcb_course`, `gcb_lesson`, `gcb_event`).
* `gcb-start-here` updated to match the latest Grasshopper Community Builder build guide.

## 0.2.0

* `gcb-notifications`: preferences pages use the new Notification preferences element; the removed form action is gone from the guidance. Covers notification categories (including the locked Admin category), the Send action's Category setting and the `{gcb_notification_category}` tag (Grasshopper Community Builder 0.18.0).
* New `gcb-member-profile` skill: front-end profile and account pages that keep working when members are blocked from wp-admin and the REST API.
* `gcb-content-locking` mentions Block wp-admin and points profile pages to `gcb-member-profile`.

## 0.1.1

* Install and update now run entirely with git, so an agent can do either from a pasted prompt without hitting a blocked download.
* `gcb-start-here` updated to match the latest Grasshopper Community Builder build guide.

## 0.1.0

* First release: nine `gcb-` skills covering courses, drip, content locking, events, groups and notifications.
* Content locking: Private Site, the no-access page and `{gcb_no_access_post_id}`.
