Qorvex-EventVault — EventHive Database Design & SQL Queries

Relational database schema design, Entity-Relationship Diagram (ERD), and PostgreSQL reporting queries for **EventHive** (Batch 8 · Assignment 3).

---

## Links & Deliverables

* **ERD Diagram (DrawSQL):** [View Interactive ERD](https://drawsql.app/teams/ibtasam-taha/diagrams/l2-a3)
* **Viva Video Explanation:** [Watch Viva Presentation](PASTE_YOUR_GOOGLE_DRIVE_OR_YOUTUBE_LINK_HERE)
* **SQL Queries File:** [`queries.sql`](./queries.sql)

---

## Entity-Relationship Diagram (ERD)

![EventVault ERD](./erd.png)

### Schema & Business Rules Overview

1. **`users`**
   * Stores user accounts with `id` (PK), `name`, `email` (`UNIQUE`), `password`, `role` (`'attendee'` default or `'organizer'`), and auto-updating `created_at` / `updated_at` timestamps.
   * Both attendees and organizers can book tickets, except organizers cannot book their own events.

2. **`events`**
   * Stores event listings linked to an organizer (`organizer_id` FK → `users.id`).
   * Enforces positive capacity (`total_seats > 0`), valid seat bounds (`0 <= available_seats <= total_seats`), and non-negative monetary pricing (`NUMERIC(10, 2)`).
   * Different events are allowed to share the same title.

3. **`bookings`**
   * Resolves the M:N attendance relationship between `users` (`attendee_id` FK) and `events` (`event_id` FK), allowing a user to book the same event multiple times.
   * Enforces `tickets_booked >= 1` and tracks booking status (`'confirmed'` default or `'cancelled'`).
   * Confirming a booking deducts seats from `available_seats`; cancelling restores those seats while preserving booking history.
   * Captures `total_price` (`tickets_booked * price`) at the time of booking so future price updates do not alter past totals.

---

## Included SQL Reports (`queries.sql`)

| Query | Description | Key SQL Concepts Used |
| :--- | :--- | :--- |
| **Query 1** | Full booking history (including cancelled bookings) sorted by `booking_id` ascending | `INNER JOIN`, `ORDER BY` |
| **Query 2** | Events with zero booking history (excluding events that only have cancelled bookings) | `WHERE NOT EXISTS` |
| **Query 3** | Available `tech` category events starting on or after `2027-02-01 09:00:00+06` | `WHERE`, `AND`, `ORDER BY` |
| **Query 4** | Ticket sales and revenue report for events with more than 2 confirmed bookings | `INNER JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM` |