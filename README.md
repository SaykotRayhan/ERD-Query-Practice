# EventHive · Assignment 3 (PostgreSQL)

A PostgreSQL database design for **EventHive**, an event-booking platform. The project covers the database tables, an entity relationship diagram (ERD), and four SQL reports that help an organizer see which events have never been booked and how much each popular event has earned.

No backend or deployment is included.

## Project links

| Item                                  | Link                                                                                   |
| ------------------------------------- | -------------------------------------------------------------------------------------- |
| GitHub repository                     | `https://github.com/SaykotRayhan/ERD-Query-Practice`                                   |
| ERD (drawSQL)                         | `https://drawsql.app/teams/saykot-rayhan/diagrams/assignment-3`                        |
| Interview video (Google Drive folder) | `https://drive.google.com/drive/folders/1wHuhwebg0hipkRW7mSANkXT7qvpJSkEQ?usp=sharing` |

## Overview

The system has three tables:

- **users**: accounts with a role of `attendee` (default) or `organizer`. Both roles can book tickets; an organizer can only book events run by someone else.
- **events**: events with a capacity, available seats, and a ticket price. Each event belongs to one organizer. Different events can share a title.
- **bookings**: a booking reserves one or more tickets for one user at one event. A user can book the same event more than once.

Two business rules shape every report:

1. **One booking can cover several tickets**, so ticket counts come from `tickets_booked`, not from counting rows.
2. **A cancellation releases seats**, but the booking stays in the history. Cancelled bookings are excluded from ticket sales and revenue.

The booking total is fixed at booking time (tickets × ticket price then). Later price changes do not change earlier totals.

## Entity relationships

| Relationship            | Forward | Reverse |
| ----------------------- | :-----: | :-----: |
| User organizes events   |   1:N   |   N:1   |
| User makes bookings     |   1:N   |   N:1   |
| Event receives bookings |   1:N   |   N:1   |

Attendance is **many-to-many** (a user can attend many events, and an event can have many attendees). It is resolved through the `bookings` table using the last two relationships above.

The ERD shows all field names, PostgreSQL data types, primary keys, foreign keys, unique and required fields, defaults, and valid ranges. See the ERD link above.

## Database design

All three tables have an `id` primary key and automatically filled `created_at` and `updated_at` timestamps. Every field is required (`NOT NULL`).

### users

| Column                 | Type         | Rules                               |
| ---------------------- | ------------ | ----------------------------------- |
| id                     | SERIAL       | primary key                         |
| name                   | VARCHAR(100) | required                            |
| email                  | VARCHAR(255) | required, unique                    |
| password               | VARCHAR(255) | required, stores a hash             |
| role                   | VARCHAR(20)  | `attendee` (default) or `organizer` |
| created_at, updated_at | TIMESTAMPTZ  | default `now()`                     |

### events

| Column                 | Type          | Rules                         |
| ---------------------- | ------------- | ----------------------------- |
| id                     | SERIAL        | primary key                   |
| title                  | VARCHAR(200)  | required, not unique          |
| description            | TEXT          | required                      |
| category               | VARCHAR(50)   | required                      |
| date                   | TIMESTAMPTZ   | required (date and time)      |
| location               | VARCHAR(200)  | required                      |
| total_seats            | INTEGER       | greater than 0                |
| available_seats        | INTEGER       | between 0 and `total_seats`   |
| price                  | NUMERIC(10,2) | 0 or more, two decimal places |
| organizer_id           | INTEGER       | foreign key to `users.id`     |
| created_at, updated_at | TIMESTAMPTZ   | default `now()`               |

### bookings

| Column                 | Type          | Rules                                |
| ---------------------- | ------------- | ------------------------------------ |
| id                     | SERIAL        | primary key                          |
| event_id               | INTEGER       | foreign key to `events.id`           |
| attendee_id            | INTEGER       | foreign key to `users.id`            |
| tickets_booked         | INTEGER       | at least 1                           |
| total_price            | NUMERIC(10,2) | ticket price at the time of booking  |
| status                 | VARCHAR(20)   | `confirmed` (default) or `cancelled` |
| created_at, updated_at | TIMESTAMPTZ   | default `now()`                      |

A user can book the same event more than once, so there is no unique constraint on `(event_id, attendee_id)`.

## Repository structure

```text

├── README.md             Project overview
├── queries.sql           The four SQL query

```

## Tools

- PostgreSQL
- drawSQL (ERD)
- Beekeeper Studio (running the SQL)
