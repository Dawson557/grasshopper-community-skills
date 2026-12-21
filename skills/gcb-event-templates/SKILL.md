---
name: gcb-event-templates
description: "Use when building an event page, event single template, events list or calendar-style listing, RSVP or cancel button, waitlist, attendee list, spots-left or sold-out badge, ticket or pass buttons, a festival or conference agenda, recurring event dates or a cancelled badge on a site running Grasshopper's Community Events. Covers the event dynamic tags and meta keys, Event Attendees, Event Waitlist, Event Tickets and My Tickets loops, collections, recurring series, the RSVP and Cancel RSVP form actions (also joining a sold-out ticket's waitlist), how to set up ticket products (tiers as variations, ticket types as separate products), the Event Check-in element for front-end check-in, events a group creates and runs from the front end (details, repeats, cancelling, messaging and managing attendees, linking tickets), and what must never be shown publicly."
---

# Grasshopper's Community Builder: event templates

**Requires:** the Events add-on. Confirm tags with `bricks/list-dynamic-data-tags`. There's no pre-built event page or calendar: build them from loops and tags. Event body text goes in the Event post, not the template.

## The Event template

Bricks → Templates, type Single, condition Post Type: Event.

| Tag | Notes |
|---|---|
| `{event_start}` `{event_end}` | Site date format; `{event_start:F j, Y}` for your own. End may be empty |
| `{event_format}` | In Person, Virtual or Hybrid |
| `{event_location_url}` `{event_virtual_url}` | Wrap each block in an `empty_not` condition on its own tag; don't branch on `{event_format}` |
| `{event_location_text}` | The address or venue as typed, line breaks kept. Empty unless In Person or Hybrid |
| `{event_is_cancelled}` | Not empty while cancelled: show a badge, hide the RSVP form (it refuses RSVPs anyway) |
| `{event_capacity}` `{event_spots_remaining}` | Empty when unlimited |
| `{event_calendar_url}` `{event_series_calendar_url}` `{event_google_calendar_url}` | Add-to-calendar links: `.ics` (a collection's holds every session; series = every date) and Google (single events). Put on a Button link with an `empty_not` condition on the same tag; empty without access, without a start, or when cancelled |
| `{event_attendee_count}` `{event_waitlist_count}` `{event_is_full}` | |
| `{event_user_status}` `{event_user_is_confirmed}` `{event_user_is_waitlisted}` `{event_user_waitlist_position}` | The viewer |
| `{event_is_ticketed}` `{event_tickets_on_sale}` `{event_tickets_from_price}` `{event_ticket_url}` | Paid tickets (see Tickets below) |

An **events list** is a Posts loop over post type Event. Meta keys for ordering or filtering: `_gcb_events_start`, `_gcb_events_end`, `_gcb_events_format`, `_gcb_events_capacity`, `_gcb_events_cancelled`, `_gcb_events_series`.

## Recurring events

A recurring event is a series of ordinary events, one per date, in one collection; each date has its own RSVPs. Tags: `{event_is_recurring}`, `{event_recurrence}` ("Every week on Tuesday, until …"), `{event_series_position}` / `{event_series_count}` ("Session 3 of 6"), `{event_series_is_next}`, `{event_series_next_url}` / `{event_series_next_start}`, `{event_series_id}`.

- **All dates of this series:** Posts loop, post type Event, meta query `_gcb_events_series` = `{event_series_id}`, order by meta `_gcb_events_start`.
- **Events list showing only each series' next date:** keep the query; on the card, a condition with two OR groups: `{event_is_recurring}` empty, or `{event_series_is_next}` not empty.

## RSVP block (Bricks Form actions)

- **RSVP to event**, Event ID `{post_id}`. Confirms, or waitlists when full.
- **Cancel RSVP**, same Event ID. Logged-in attendees only.
- Show the RSVP form when `{event_user_status}` is empty; relabel "Join the waitlist" on `{event_is_full}`.
- Show "You're confirmed" plus the cancel form on `{event_user_is_confirmed}`; the queue position on `{event_user_is_waitlisted}`.
- Guests: only on events not restricted by Content Locking. Add Guest name and Guest email fields and map them.
- A festival session that sells its own tickets still takes free RSVPs from pass holders: show the RSVP form on `{event_user_can_rsvp}` not empty, and the buy buttons on `{event_is_ticketed}` not empty with `{event_user_pass_includes}` empty. Once the ticket stock is gone a pass holder is waitlisted and confirmed automatically, before any ticket offer, when a seat comes back.

## Tickets

Tickets are store products (WooCommerce or SureCart, through Grasshopper's Community Commerce) linked to an event or collection in its Event settings. A ticketed event refuses free RSVPs.

- Show the RSVP form when `{event_is_ticketed}` is empty, buy buttons when it isn't. `{event_ticket_url}` links the first ticket on sale; `{event_tickets_from_price}` is "from $25".
- Several tickets: an **Event Tickets** loop (On sale only, if wanted) with `{ticket_name}` `{ticket_price}` `{ticket_remaining}` `{ticket_is_sold_out}` `{ticket_is_on_sale}` `{ticket_sales_end}` `{ticket_buy_url}`.
- `{event_spots_remaining}` and `{event_is_full}` follow the tickets' stock, so a sold-out badge works unchanged. Seats held for a waitlist are not counted as buyable.
- **Product setup.** Price tiers of one kind of seat (sliding scale, pay-what-you-can, early/standard) are **variations of one product**, linked as one ticket: they share one stock and one waitlist, and a held seat can be bought at any tier. Different kinds of ticket (Regular vs VIP, Day pass vs Weekend pass) are **separate products**, one ticket each: each has its own stock and its own waitlist, so VIP can sell out and queue while Regular still sells.
- **Waitlists on paid events.** Each sold-out ticket has its own waitlist; a seat that comes back is held for the first person, who gets a private buy link (notification or email) for a few hours. In the Event Tickets loop: a Form with **RSVP to event** and **Ticket ID** `{ticket_id}` (no Event ID), button "Join the waitlist", shown on `{ticket_waitlist_open}` not empty (guests need Guest name and Guest email fields; they must check out with that email); a Cancel RSVP form with **Ticket ID** `{ticket_id}` shown on `{ticket_user_is_waitlisted}`; "You're #`{ticket_user_waitlist_position}`"; and a Button to `{ticket_user_offer_url}` with "Held for you until `{ticket_user_offer_expires}`", shown when the URL is not empty. `{ticket_waitlist_count}` counts the queue. To list a ticket's waitlist, set the Event Waitlist loop's **Ticket ID** to `{ticket_id}` (`pass` for pass holders). Don't build a buy flow for held seats: the store's checkout refuses a held seat to anyone else.
- A buyer of several seats has one ticket each: a **My Tickets** loop lists the viewer's own, with `{attendee_checkin_qr}` per seat. Viewer's own page only.

## Collections and hosts

A collection (`gcb_event_collection`: a festival, conference, retreat) groups events (sessions); every `{event_*}` tag works on it. Sessions: Posts loop, post type Event, Child of `{post_id}` (or `{event_collection_id}` on a session). Agenda by day: an **Event Collection Days** loop, then a Posts loop with two DATETIME meta clauses on `_gcb_events_start` (`>=` `{collection_day_from}`, `<=` `{collection_day_to}`). On a session, `{event_requires_collection}` and `{event_user_pass_includes}` decide whether to show the RSVP form. Speakers: an **Event Hosts** loop with `{wp_user_*}` tags. Hosts also lead the event's comment thread (a Host badge, delete rights, new-comment notifications); that's the Comments element's job, see `gcb-comments`.

## Attendee loops

Query types **Event Attendees** and **Event Waitlist** (Event ID empty = current event). Keep the waitlist on queue order, ascending. On a ticketed event the waitlist loop's **Ticket ID** picks one ticket's queue (empty = every queue, positions per queue).

Tags inside: `{attendee_name}` `{attendee_avatar}` `{attendee_status}` `{attendee_position}` `{attendee_date}` `{attendee_is_guest}` `{attendee_source}` ("RSVP" or "Ticket (WooCommerce)") `{attendee_ticket_name}` `{attendee_attendance}` (`attended` / `no_show` / empty; organizer-only pages).

## Tickets and check-in

- `{event_user_checkin_qr}` is the viewer's ticket as an inline SVG QR code (`{event_user_checkin_qr:300}` for the size, default 200) in a Basic Text or Rich Text element; `{event_user_checkin_url}` is the link it encodes. Both are empty unless the viewer is confirmed. `{event_user_attendance}` is `attended` / `no_show` / empty, for a "thanks for coming" block.
- **Ticket tags go only on the attendee's own view** (account page, "my tickets", the event page they're viewing). **Never put them inside an attendee or waitlist loop**: a ticket is a bearer secret for its holder alone.
- **Front-end check-in is the Event Check-in element** (`gcb-events-checkin`): scanner, counter, search, promote and walk-ins, for hosts only. On a page of its own it lists each host's events (`?event_id=`); on the Event template it is the door for that event. Never build a check-in page from loops or forms. Style it with its own controls; condition `gcb_events_can_checkin` shows hosts anything else beside it. Point Events > Settings › Hosts check people in on at that page.

**These loops aren't restricted.** Never put `{attendee_email}` or `{attendee_user_id}` on a public template. Gate the whole list with `gcb_has_access` or a login condition when names shouldn't be public.

## Events a group runs

With **Event** ticked under Group Content (it allows Event Collection too, for collections and repeats) and the event or collection owned by a group, its admins create and edit events with Create / Update group post. A session in the group's collection belongs to the group through it.

- **Details:** settings `gcbEvGpc…` (Create) / `gcbEvGpu…` (Update) + `Start`, `End` (Date picker with time), `Timezone`, `Format` (`in_person`, `virtual`, `hybrid`), `Address`, `MapLink`, `MeetingLink`, `Capacity` (refused on a ticketed event), `Collection` (`0` detaches). Each is `{{field_id}}`. A bad value stops the whole form.
- **Repeat:** `…RepeatFreq` (`daily`, `weekly`, `monthly`, `dates`), `…RepeatEvery`, `…RepeatDays`, `…RepeatMonthly`, `…RepeatUntil` (Y-m-d), `…RepeatDates`. The new dates go in a collection the group owns.
- **Running it**, for the group's admins and the event's hosts, one small form each: **Cancel or reinstate event date** (`gcb_events_cancel_date`), **Message attendees** (`gcb_events_message_attendees`), **Manage attendee** (`gcb_events_manage_attendee`: `add` a group member by user ID or a guest by name and email; `remove`, `attended`, `no_show`, `clear` with the row from a hidden field set to `{attendee_id}` inside an Event Attendees loop), **Link ticket** (`gcb_events_link_ticket`: a select field with value:label options `{gcb_ticket_item_options}`, the products a site admin assigned to the group) and **Unlink ticket** (`gcb_events_unlink_ticket`, a hidden field set to `{ticket_id}` in an Event Tickets loop). Row tags typed straight into an action setting find no row when the form is sent; always go through a hidden field and `{{field_id}}`.
- Put these on a page only they see (`gcb_is_group_admin` or the event's hosts); the actions refuse anyone else anyway. Check-in is still the Event Check-in element.

## Multilingual sites (Polylang)

- **One twin per language** of the Event template (and any collection or check-in page template): Bricks only uses a template in the page's language.
- **An event and its translations are one event.** Capacity, spots left, attendees, the waitlist, tickets, check-ins, hosts, cancelling and comments are shared: an RSVP on `/fr/` takes a seat of the English event, and the attendee and waitlist loops show the same people on both. Dates, times, format and links are kept the same on every translation; the title, content and address text are per language. Ticket names have a field per language.
- **A collection's translation has its own sessions** (each a translation of an English one), so a sessions loop Child of `{post_id}` lists the French ones on `/fr/`. An events list (Posts loop) lists the page's language.
- Members' language: My Tickets shows each ticket's event in the page's language; the Event Check-in door opens a French event on the French check-in page.

## Members-only events

Lock with Content Locking (load `gcb-content-locking`). A locked event refuses RSVPs from people without access. Its offer can use `{event_start}` and `{event_spots_remaining}`.

Docs: https://grasshopperweb.agency/lessons/events-event-template/ · https://grasshopperweb.agency/lessons/events-rsvp-forms/
