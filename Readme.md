

Event
   |
   +---- TicketType
              |
              +---- Reservation
                        |
                        +---- Booking




Event
 └── TicketTypes

Reservation

Booking


              API
               |
               v
         Application
          /        \
         v          v
      Domain    Infrastructure
                   |
                   v
              Database/Redis



dotnet new sln -n EventBooking

dotnet new webapi \
  -n EventBooking.Api \
  -f net10.0

dotnet new classlib \
  -n EventBooking.Domain \
  -f net10.0

dotnet new classlib \
  -n EventBooking.Application \
  -f net10.0

dotnet new classlib \
  -n EventBooking.Infrastructure \
  -f net10.0

dotnet sln add src/EventBooking.Api
dotnet sln add src/EventBooking.Domain
dotnet sln add src/EventBooking.Application
dotnet sln add src/EventBooking.Infrastructure

dotnet add src/EventBooking.Application \
  reference src/EventBooking.Domain

dotnet add src/EventBooking.Infrastructure \
  reference src/EventBooking.Application

dotnet add src/EventBooking.Infrastructure \
  reference src/EventBooking.Domain

dotnet add src/EventBooking.Api \
  reference src/EventBooking.Application

dotnet add src/EventBooking.Api \
  reference src/EventBooking.Infrastructure


Domain/

Events/
    Event.cs
    EventId.cs
    EventStatus.cs

TicketTypes/
    TicketType.cs
    TicketTypeId.cs

Reservations/
    Reservation.cs
    ReservationStatus.cs

Bookings/
    Booking.cs
    BookingStatus.cs

Common/
    Entity.cs
    AggregateRoot.cs
    DomainEvent.cs




# Database:

Events
-------------------------
Id
Name
StartsAt
Venue
Status
CreatedAt

TicketTypes
-------------------------
Id
EventId
Name
Price
Capacity
ReservedQuantity
SoldQuantity
Version

Reservations
-------------------------
Id
EventId
TicketTypeId
Quantity
Status
ExpiresAt
IdempotencyKey
CreatedAt

Bookings
-------------------------
Id
ReservationId
EventId
TicketTypeId
Quantity
TotalAmount
Status
CreatedAt