Key Concepts Used
(Object-Oriented Programming (OOP),
Classes and Objects,
Lists and Dictionaries,
Conditional Statements,
Loops,
Menu-driven programming)

Flight Class
The Flight class is used to store flight-related information.

Attributes:
flight_no – Unique flight number
source – Departure location
destination – Arrival location
seats – Number of available seats
price – Ticket cost
Each object of this class represents a single flight.

AirlineReservationSystem Class
This is the main controller class of the application.

Data Storage
flights (dictionary): Stores all flight objects using flight number as the key.
bookings (list): Stores all confirmed ticket bookings.

add_flights()
Initializes the system with predefined flight data.
This avoids user input and keeps the program simple for beginners.

view_flights()
Displays all available flights with:
Flight number
Source and destination
Available seats
Ticket price

book_ticket()
Handles the ticket booking process:
Accepts flight number input
Validates flight existence
Checks seat availability
Accepts passenger name
Confirms booking and updates seat count

view_bookings()
Displays all booked tickets.
If no bookings are available, a message is shown to the user.

cancel_ticket()
Allows users to cancel a booked ticket:
Passenger name is used to identify the booking
Seat count is restored
Booking is removed from the list

menu()
Provides a menu-driven interface that allows users to:
Navigate between system options
Perform operations until exit is selected

Program Execution
The program starts by:
Creating an object of AirlineReservationSystem
Calling the menu() method to launch the application
