# General

We would like to solve the problem that ju have a manual offline booking system in for an example a ledger.

Companies should be able to log in and add "time slots" that customers should be able to log in and book.  
The customers should be able to see available time slots, booked time slots and cancel a booking.  
The time slots should be 1h long initially.

The booking system should be able to work for the following business:

- Washing room - "Requires hands on administration"
- Group room - "Requires hands on administration"
- Hairdresser
- Naprapat
- Chiropractor
- etc

The Goal is a MVP solution.

# Functions we would like our **MVP** to have

## Common attributes

- Simple UI (Responsive web design)
- Login function (Logout)
- See available times, make a booking and remove booking
- 1h time slots

## Customer (the one that make bookings)

- Create user/delete self
- 1 User, unlimited customers
- 1 Customer booking per day, not multiple bookings
- Book ONE slot time (CRUD)
- Booking confirmation (email)

## Hairdresser Client

- Add/Remove users (Group room)
- CRUD time slots (1h)
- Possibility to cancel one day totally with mail confirmation to customers if sick or other reason.


# Optional

- Google calendar integration
- Add to calendar link (ical)
- Custom time (5min-8h)
- Separate calendar for multiple seats/room