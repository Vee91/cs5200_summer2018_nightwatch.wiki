# Train Ticket Booking

## Description:
It's summer! Time to go on a vacation. Not sure where to look for flight tickets while you are travelling or to manage your tickets? Just go to xyz.com(name of the website will be added later when finalized). One stop shop for all your ticketing needs.

## Problem Statement:
For tourists, it is often difficult to manage the tickets that are already booked or to book new tickets while travelling around. There are cases where flight is delayed or cancelled or if someone needs an extra ticket while on the go. For the employees of the airline like pilots or flight attendants, they need to be updated on their schedule and about the flight details that they will be flying in. Passengers when in the flight want the mean that they selected during the booking to be served to them.

## Solution:
Our website allows users to search and compare different itineraries from various airlines and provides all the information needed so that users can make the best decision and plan their trip with little effort. It also allows users to select from variety of meals that airlines provide. Pilots and flight attendants can check the flight schedule that they are assigned to ahead of time and prepare for them. Additionally, flight attendants get the meal data that passengers have opted for, to make their job easy and to make the flight pleasant for passengers.

### Domain objects:
1. Flights(Airplane)
2. Tickets
3. Itinerary
4. Airport

### Users:
1. Tourists/Passengers
2. Pilots
3. Flight Attendants
4. Admin
5. Anonymous

### User goals:
1. Tourist(anonymous user) can search and compare itineraries.
2. Passenger can book tickets and manage their bookings
3. Pilots and flight attendants can check their flight assignments
4. Flight attendants can check the meal option selected by passengers
5. Admin can crud flights, airports, tickets, users etc

### User-User relation:
1. Pilots take Passengers to the destination
2. Flight attendants looks after the passengers in flight
3. Admin creates flight schedule and assignments

### User-Domain object relation:
1. Passenger books ticket
2. Passenger travels to destination airport
3. Pilots and Flight attendants are assigned to planes
4. User searches itinerary 

### Domain-Domain relation:
1. Airplanes fly to airpot
2. Airplanes have tickets
3. Itinerary consists of airplanes and airports

## API usage:
Our website uses third party API to search flights and destinations. Find itineraries and compare them. Extensively search flight details and compare prices. It also allows users to search for low fare tickets and destination information. It is also used to give airport suggestions while inputting source and destination airports.