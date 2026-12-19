# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database project for an event booking platform.
It stores users,events and bookings, and answers questions such as which events have never been booked and how much revenue popular events have earned.

## Design Considerations

- The database has three tables:`users`, `events` and `bookings`.
- One user can book the same event more than once, and one event can be booked by many users.
- Roles and booking statuses use `CHECK` constraints instead of `ENUM` types.
- A booking keeps its total price from the day it was made. A later price change does not change old bookings.
- Available seats always stay between zero and the total seats.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically.

## Database Tables

### Users Table

Stores the people who use the platform.

Attributes:

- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique,required)
- `password` (required,hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

### Events Table

Stores the events that can be booked.

Attributes:

- `id` (Primary Key, auto-generated)
- `title` (required, not unique because events can share a title)
- `description`, `category`, `location` (required)
- `date` (required,date and time)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and `total_seats`)
- `price` (0 or more,two decimal places)
- `organizer_id` (Foreign Key referencing Users)
- `created_at`, `updated_at`

### Bookings Table

Stores every time a user books tickets for an event. It links users and events.

Attributes:

- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing Events)
- `attendee_id` (Foreign Key referencing Users)
- `tickets_booked` (at least 1)
- `total_price` (0 or more,fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

## Table Relationships

| Relationship     | Forward | Reverse | Meaning                                                                                                                                                                 |
| ---------------- | ------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User → Events    | 1:N     | N:1     | An organizer can run zero or more events. Each event has one organizer.                                                                                                 |
| User → Bookings  | 1:N     | N:1     | A user can make zero or more bookings. Each booking belongs to one user.                                                                                                |
| Event → Bookings | 1:N     | N:1     | An event can have zero or more bookings. Each booking is for one event.                                                                                                 |
| Users ↔ Events   | M:N     | M:N     | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle and holds the extra data such as tickets, price and status. |

## ERD

[EventHive ERD](https://drawsql.app/teams/md-asik/diagrams/eventhive)

## queries.sql Explanation

All four queries are in the `queries.sql` file, in order, and each one is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**
Show every booking with the attendee's name and the event's title, ordered by booking ID.

**Explanation:**
`bookings` is joined to `users` through `attendee_id` and to `events` through `event_id`, both with `INNER JOIN`.
Confirmed and cancelled bookings both appear, and `ORDER BY` booking ID gives the required order.

### Query 2: NOT EXISTS

**Requirement:**
Find events that have never received a booking.

**Explanation:**
For each event, the inner `SELECT` looks for any booking that points to it.
`NOT EXISTS` keeps the event only when nothing is found.
An event with only cancelled bookings still has history, so it is not listed.

### Query 3: WHERE

**Requirement:**
List `tech` events that still have a free seat and start on or after 1 February 2027, 09:00 in Dhaka.

**Explanation:**
Three conditions are joined with `AND`: the category is `tech`, `available_seats` is above zero, and the date is on or after `2027-02-01 09:00:00+06`.
The result is sorted by start time, then by event ID.

### Query 4: GROUP BY and HAVING

**Requirement:**
Find events with more than two confirmed bookings and show their tickets sold and revenue.

**Explanation:**
`WHERE` removes cancelled bookings before grouping.
`GROUP BY` event ID makes one group per event, which keeps events with the same title separate.
`HAVING` keeps only groups with more than two confirmed bookings, after `COUNT` and `SUM` are calculated.
The result is sorted by revenue (highest first), then by event ID.

## Key Features

- Clean three-table design with proper keys and constraints
- Price snapshot stored at booking time
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT` and `SUM`
- Queries tested in PostgreSQL against the sample dataset (5 users, 7 events, 15 bookings)

## Viva Video

Video submission link: [EventHive Viva Videos](https://drive.google.com/drive/folders/1dlF2aqKozZJ8lx7fd9eQ-rfbSrSqTduN?usp=sharing)

## Conclusion

EventHive shows how a simple event platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.
