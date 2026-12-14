```mermaid
classDiagram
    class BookMyShow {
        <<client>>
        +main(args)
    }

    class Seat {
        <<abstract>>
        -String id
        -double price
        +getId() String
        +getPrice() double
        +getType()* SeatType
    }

    class RegularSeat {
        +getType() SeatType
    }

    class ReclinerSeat {
        +getType() SeatType
    }

    class Screen {
        -String id
        -Map~String, Seat~ seats
        +addSeat(seat)
        +getSeat(seatId) Seat
        +getSeats() Collection~Seat~
    }

    class Theater {
        -String id
        -String name
        -Map~String, Screen~ screens
        +addScreen(screen)
        +getScreen(screenId) Screen
    }

    class Movie {
        -String id
        -String title
        -int durationMinutes
    }

    class Show {
        -String id
        -Movie movie
        -Theater theater
        -Screen screen
        -String startTime
        -String endTime
        +getSeat(seatId) Seat
        +getSeats() Collection~Seat~
    }

    class Booking {
        -String bookingId
        -String userId
        -String showId
        -List~String~ seatIds
        -double amount
        -PaymentType paymentType
        -BookingStatus status
    }

    class TheaterRepository {
        -Map~String, Theater~ theaters
        +save(theater)
        +get(theaterId) Theater
    }

    class MovieRepository {
        -Map~String, Movie~ movies
        +save(movie)
        +get(movieId) Movie
    }

    class ShowRepository {
        -Map~String, Show~ shows
        +save(show)
        +get(showId) Show
        +getShowsByMovie(movieId) List~Show~
    }

    class BookingRepository {
        -Map~String, Booking~ bookings
        -Map~String, Set~String~~ confirmedSeats
        +save(booking)
        +get(bookingId) Booking
        +getConfirmedSeatIds(showId) Set~String~
        +markSeatsConfirmed(showId, seatIds)
    }

    class TheaterService {
        -TheaterRepository repository
        +createTheater(theater)
        +addScreen(theaterId, screen)
    }

    class MovieService {
        -MovieRepository repository
        +createMovie(movie)
        +getMovie(movieId) Movie
    }

    class ShowService {
        -ShowRepository repository
        +createShow(show)
        +getShow(showId) Show
        +getShowsByMovie(movieId) List~Show~
    }

    class LockExpiry {
        +long deadline
        +String ownerUserId
    }

    class LockProvider {
        <<interface>>
        +tryLock(key, ttlMillis, userId) boolean
        +unlock(key, userId)
        +isLockedBy(key, userId) boolean
        +getLockedSeatIds(showId) Set~String~
    }

    class InMemoryLockProvider {
        -Map~String, LockExpiry~ locks
    }

    class SeatAvailabilityService {
        -BookingRepository bookingRepository
        -LockProvider lockProvider
        +getAvailableSeats(show) List~Seat~
    }

    class PaymentStrategy {
        <<interface>>
        +pay(booking) boolean
    }

    class UpiPaymentStrategy {
        +pay(booking) boolean
    }

    class CardPaymentStrategy {
        +pay(booking) boolean
    }

    class PaymentStrategyFactory {
        +getStrategy(type) PaymentStrategy
    }

    class BookingService {
        -LockProvider lockProvider
        -BookingRepository bookingRepository
        -PaymentStrategyFactory paymentFactory
        -AtomicInteger bookingCounter
        +createBooking(userId, show, seatIds, paymentType) Booking
        +confirmBooking(bookingId) boolean
        -releaseLocks(showId, seatIds, userId)
        -createLockKey(showId, seatId) String
    }

    class SeatType {
        <<enumeration>>
        REGULAR
        RECLINER
    }

    class PaymentType {
        <<enumeration>>
        UPI
        CARD
    }

    class BookingStatus {
        <<enumeration>>
        CREATED
        CONFIRMED
        FAILED
        CANCELLED
    }

    Seat <|-- RegularSeat
    Seat <|-- ReclinerSeat
    RegularSeat ..> SeatType
    ReclinerSeat ..> SeatType

    Theater "1" *-- "1..*" Screen : contains
    Screen "1" *-- "1..*" Seat : contains

    Show --> Movie : for
    Show --> Theater : at
    Show --> Screen : uses

    BookingRepository --> Booking : stores
    Booking --> PaymentType
    Booking --> BookingStatus

    TheaterService --> TheaterRepository : uses
    MovieService --> MovieRepository : uses
    ShowService --> ShowRepository : uses

    LockProvider <|.. InMemoryLockProvider
    InMemoryLockProvider --> LockExpiry : stores

    SeatAvailabilityService --> BookingRepository : checks confirmed seats
    SeatAvailabilityService --> LockProvider : checks temporary locks
    SeatAvailabilityService ..> Show : reads seats

    PaymentStrategy <|.. UpiPaymentStrategy
    PaymentStrategy <|.. CardPaymentStrategy
    PaymentStrategyFactory ..> PaymentStrategy : creates
    PaymentStrategyFactory ..> PaymentType : selects by

    BookingService --> LockProvider : locks seats
    BookingService --> BookingRepository : saves and confirms
    BookingService --> PaymentStrategyFactory : selects payment
    BookingService ..> Show : reads seat and price data
    BookingService ..> Booking : creates and confirms

    BookMyShow ..> TheaterService : sets up theater
    BookMyShow ..> MovieService : sets up movie
    BookMyShow ..> ShowService : sets up show
    BookMyShow ..> SeatAvailabilityService : checks availability
    BookMyShow ..> BookingService : creates and confirms bookings
```
