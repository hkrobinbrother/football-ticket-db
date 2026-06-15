# Football Ticket Booking System 🏟️

A PostgreSQL-based database system for managing football match ticket bookings.

## Database Schema

### Tables
- **Users** - Stores all platform users (Football Fans & Ticket Managers)
- **Matches** - Stores all football match details and ticket pricing
- **Bookings** - Records all ticket purchases linking users to matches

## ERD Diagram

![ERD Diagram](football-erd.drawio.png)

## Setup Instructions

1. Create a PostgreSQL database
2. Run `QUERY.sql` to create tables and insert sample data
3. Execute individual queries to test functionality

## SQL Queries Covered

| Query | Concept Used |
|-------|-------------|
| Champions League available matches | WHERE, AND |
| Search users by name | ILIKE, LIKE |
| Find NULL payment status | IS NULL, COALESCE |
| Booking details with user & match | INNER JOIN |
| All users including non-bookers | LEFT JOIN |
| Bookings above average cost | Subquery |
| Top 2 matches by price | LIMIT, OFFSET |

## Technologies Used

- PostgreSQL (via Neon)
- SQL
- Draw.io (ERD)

## Author

Hasan Kabir Robin