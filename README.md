
# Exp - 3 RAILWAY MANAGEMENT SYSTEM

## AIM:
To develop the Railway Reservation System using Star UML tool.
## PROCEDURE:
### USECASE :
Identified the primary Actors (`Passenger`, `Admin`, `Clerk`) and mapped all their key interactions (e.g., Login, Book Ticket, Manage Schedules) to define the system's functional boundary.

### CLASS :
Defined all necessary Classes (`Passenger`, `Tickets`, `Train Details`, `Payment`), specified their essential Attributes and Methods, and established the relationships between them to form the conceptual data model.

### SEQUENCE :
Detailed the exact sequence of messages between lifelines (`passenger`, `IRCTC Website`, `Railway System`) for a Ticket Booking from Login $\rightarrow$ Verify User $\rightarrow$ Check Availability $\rightarrow$ Initiate Payment $\rightarrow$ Ticket Generated.

### ACTIVITY :
Charted the complete control flow for Ticket Booking, including decision points (`CHECK TICKET AVAILABILITY`) and concurrency (PAYMENT METHOD selection for UPI, CARD, NET), starting at LOGIN and concluding at PRINT TICKET.

### COMMUNICATION :
Placed the interacting objects (`Passenger`, `IRCTC`, `Railway System`) and used numbered arrows to model the sequential message exchange for the booking process, highlighting which object handles each action (e.g., verifying user, processing payment).

### PACKAGE :
Grouped the system's components into five high-level, logical Packages (`Passenger`, `IRCTC`, `Ticket`, `Payment`, `Train`) and mapped the dependencies between these modules to show the architectural organization.

## UML DIAGRAMS:
### USECASE DIAGRAM :
![UseCaseDiagram1](https://github.com/user-attachments/assets/a2460c83-ae8a-48c0-8cb8-c189d731dac0)


### CLASS DIAGRAM :
![ClassDiagram1](https://github.com/user-attachments/assets/fbbc0940-9293-4371-a45f-1503a580039a)


### SEQUENCE DIAGRAM :
![SequenceDiagram1](https://github.com/user-attachments/assets/32f4e8fc-0aa7-496b-95f5-f945f53c89d0)


### ACTIVITY DIAGRAM :
![ActivityDiagram1](https://github.com/user-attachments/assets/c4cfdff5-6502-4e70-a55f-ae6b0135b0d0)


### COMMUNICATION DIAGRAM :
![WhatsApp Image 2025-10-29 at 10 51 52_1a470666](https://github.com/user-attachments/assets/e29bf9a1-fd84-4abf-9370-57a423038e6f)


### PACKAGE DIAGRAM :
![PackageDiagram1](https://github.com/user-attachments/assets/c253865f-2b0c-49a6-b146-2ff6e20248ae)


## RESULT:
Thus the project to develop e-ticketing system was developed using Star UML Software.
