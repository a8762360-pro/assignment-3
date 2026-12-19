# EventHive

A PostgreSQL database project for an event ticketing platform. It models users, events, and bookings with relational constraints and provides four reporting queries in `queries.sql`.

## Overview

EventHive tracks organizers, attendees, events, and ticket reservations. The schema accounts for partial seat availability, cancellations that keep booking history, and ticket totals locked at booking time so later price updates do not alter past orders.

## Design Notes

- **Core tables:** `users`, `events`, and `bookings`.
- **Role and status rules:** `CHECK` constraints are used instead of `ENUM` types for `role` (`attendee`, `organizer`) and `status` (`confirmed`, `cancelled`).
- **Price locking:** `bookings.total_price` records the order total when booked, protecting earlier records from future price edits.
- **Seat bounds:** `available_seats` is kept between `0` and `total_seats` via constraints, while `tickets_booked` must be at least `1`.
- **Titles & timestamps:** Event `title` values do not have to be unique. Every table uses an auto-incrementing `id` primary key plus `created_at` and `updated_at` timestamps (`TIMESTAMPTZ`), with hashed passwords only.

## Schema Summary

### `users`
- `id` — Primary Key
- `name` — Required
- `email` — Required, unique
- `password` — Required (hashed)
- `role` — `attendee` (default) or `organizer`
- `created_at`, `updated_at`

### `events`
- `id` — Primary Key
- `title` — Required (duplicates allowed)
- `description`, `category`, `location` — Required
- `date` — Required (`TIMESTAMPTZ`)
- `total_seats` — Positive (`>= 1`)
- `available_seats` — Between `0` and `total_seats`
- `price` — `>= 0` (`DECIMAL(10,2)`)
- `organizer_id` — Foreign Key to `users(id)`
- `created_at`, `updated_at`

### `bookings`
- `id` — Primary Key
- `event_id` — Foreign Key to `events(id)`
- `attendee_id` — Foreign Key to `users(id)`
- `tickets_booked` — `>= 1`
- `total_price` — `>= 0` (snapshot at booking time)
- `status` — `confirmed` (default) or `cancelled`
- `created_at`, `updated_at`

## Relationships

| Relationship | Type | How It Works |
| :--- | :---: | :--- |
| **User organizes Events** | `1:N` / `N:1` | One organizer can create many events (or none), and each event is hosted by one organizer (`events.organizer_id`). |
| **User makes Bookings** | `1:N` / `N:1` | One user can make multiple bookings (or none), and each booking belongs to one user (`bookings.attendee_id`). |
| **Event receives Bookings** | `1:N` / `N:1` | One event can have many bookings (or none), and each booking is for one event (`bookings.event_id`). |
| **Users attend Events** | `M:N` | Many users can attend many events. This is handled through the `bookings` table, which also stores ticket count, total price, and status. |

## ERD Link:
https://drawsql.app/teams/md-alomgir/diagrams/eventhive


## `queries.sql` Walkthrough

All four queries are ordered in `queries.sql` with exact required output column names and comments.

1. **Booking history (`INNER JOIN`)**  
   Joins `bookings`, `users`, and `events` to list every booking (confirmed and cancelled) with attendee name, event title, ticket count, original total, and status, ordered by `booking_id` ascending.

2. **Never-booked events (`NOT EXISTS`)**  
   Returns events whose `id` does not appear in `bookings` at all, sorted by `event_id` ascending. Events with only cancelled bookings still have a booking row, so they are excluded.

3. **Available tech events (`WHERE`)**  
   Filters `category = 'tech'`, `available_seats > 0`, and `date >= '2027-02-01 09:00:00+06'`, ordered by `date` ascending then `event_id` ascending.

4. **Ticket sales and revenue (`GROUP BY` & `HAVING`)**  
   Filters `status = 'confirmed'` before grouping by `e.id, e.title` so same-named events stay separate. `HAVING COUNT(b.id) > 2` keeps events with more than two confirmed bookings, ordered by `revenue` descending then `event_id` ascending.

## Verification

Tested table constraints and all four queries in PostgreSQL against a small sample dataset (5 users, 7 events, 15 bookings) and checked exact column names and ordering.

## Viva Video Link:
https://drive.google.com/drive/folders/1Lnzu_wp0tEcPJg3NLvXH0kAUJUasNxRa?usp=sharing