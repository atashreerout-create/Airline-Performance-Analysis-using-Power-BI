# Airline-Performance-Analysis-using-Power-BI
# Airline Data Analytics Dashboard — Power BI Project

Project Objective:

To analyze flight operations, passenger trends, and ticket booking patterns using Power BI.  
The goal is to help airlines improve operational efficiency, monitor flight performance, and enhance customer experience.

## Datasets Used

The dashboard uses three interconnected datasets:

- **Flight_Information** — FlightID, FlightNumber, Airline, Destination, Status  
- **Passenger_Information** — PassengerID, FlightID, SeatNumber  
- **Ticket_Information** — TicketID, FlightID, BookingStatus  

These datasets collectively provide a complete view of airline operations.

# Project Workflow

## Data Preparation & Cleaning**
Performed in **Power Query Editor**:
- Loaded all three datasets  
- Removed duplicate records  
- Handled missing values  
- Standardized column names & data types  
- Ensured clean and high-quality data for modeling  

## Data Modeling
Built a relational data model using **FlightID** as the primary key:

- Flight_Information → Passenger_Information  
- Flight_Information → Ticket_Information  

Configured:
- One-to-Many relationships  
- Active relationships  
- A clean star-schema structure  

---

##  Data Enrichment
Enhanced the dataset by adding:

###  Conditional Column
Classified flights as:
- **Best** → Status = "On Time"  
- **To Be Improved** → Status ≠ "On Time"  

###  Column From Examples
Extracted numeric flight numbers from mixed-text FlightNumber fields using Power Query’s AI-assisted feature.


##  DAX Calculations
Created key DAX measures to support reporting:

##DAX
Total_Passengers = COUNT(Passenger_Information[PassengerID])
Total_Tickets = COUNT(Ticket_Information[TicketID])
Best_Flights_Only = CALCULATETABLE(Flight_Information, Flight_Information[Status] = "On Time")

## Visualizations & Interactive Features
## Visuals created:

Passenger Count by Airline (Bar Chart)
Ticket Booking Status Distribution (Donut Chart)
Flights by Airline & Destination (Column Chart)

Interactivity:
Airline and Destination slicers
Multi-page navigation using bookmarks & buttons

Tooltip insights
Clean, user-friendly UI

##Final Dashboard & Power BI Service
Published the dashboard for cloud access and automation.

##Power BI Service Features:
RLS (Row-Level Security):
Example: Airline A sees only its own data
Daily Scheduled Refresh at 5 PM
Role assignment & dataset security
Cloud-based access via Workspace
