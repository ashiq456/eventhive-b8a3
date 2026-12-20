# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is an event booking database designed using PostgreSQL. It manages users, events, and ticket bookings.

## Database Tables

### 1. Users
Stores user information, including name, email, password, and role.

- Primary Key: `id`
- Unique field: `email`
- Roles: `attendee`, `organizer`

### 2. Events
Stores event details, including title, description, category, date, location, seat availability, ticket price, and organizer information.

- Primary Key: `id`
- Foreign Key: `organizer_id` references `users(id)`

### 3. Bookings
Stores ticket booking information, including event, attendee, number of tickets, total price, and booking status.

- Primary Key: `id`
- Foreign Key: `event_id` references `events(id)`
- Foreign Key: `attendee_id` references `users(id)`

## Entity Relationships

- One User (organizer) can organize many Events.
- One User can make many Bookings.
- One Event can have many Bookings.
- Users and Events have a many-to-many relationship through the Bookings table.

## Technologies Used

- PostgreSQL
- SQL
- Beekeeper Studio
- diagrams.net (ERD)

## SQL Queries

The `queries.sql` file contains four queries:

1. Booking History using INNER JOIN.
2. Events with No Booking History using NOT EXISTS.
3. Available Tech Events using WHERE and ORDER BY.
4. Ticket Sales and Revenue using GROUP BY, HAVING, COUNT, and SUM.

## Author

EventHive — Batch 8 Assignment 3
