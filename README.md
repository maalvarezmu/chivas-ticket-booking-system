# Chivas Ticket Booking: trip reservations with conflict-free scheduling

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat&logo=ejs&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)

> A full-stack web app to run a small intercity transport operation on *chivas*, the traditional Colombian buses: manage the fleet, schedule trips without double-booking a vehicle, and sell and cancel tickets.

## Why it matters

Selling a seat is the easy part. The hard part of a transport operation is keeping the schedule consistent: one bus cannot be on two roads at once, and when a vehicle leaves the fleet, the passengers who already bought tickets still expect to travel. This project puts those rules in the server, not in the operator's memory.

| At a glance | |
|---|---|
| **Type** | Course project, Requirements Engineering, Universidad Nacional de Colombia |
| **Architecture** | Server-rendered Node.js app with a relational database |
| **Core logic** | Availability checking and automatic bus reassignment |
| **Interface** | Spanish, responsive grid built with Tailwind CSS |

## Preview

**Browse available trips**

![Grid of available trips](./src/public/images/preview.png)

**Trip detail and purchase**

![Trip detail with ticket purchase form](./src/public/images/preview4.png)

**Trip administration**

![Table of trips for the administrator](./src/public/images/preview2.png)

**Passenger profile**

![Profile edit form](./src/public/images/preview3.png)

## Features

### Administrator
- Create, edit and delete **trips**: origin, destination, date, departure time, duration and price.
- Create, edit and delete **chivas**: plate, capacity, driver and status (available or not).
- Get immediate feedback when the selected bus is busy, keeping the data already typed.

### Passenger
- Browse trips that still have seats.
- Buy one or several tickets; repeat purchases add to the same booking.
- Cancel all or part of a booking and release those seats.
- Update name, email and password.

## How scheduling works

A trip keeps its bus busy from departure until **arrival plus a 24-hour buffer**. A new trip is accepted only if the bus is marked as available and that window does not overlap any of its other trips.

When a bus is deleted, or its capacity or status changes, the app tries to move each of its trips to another bus:

```mermaid
flowchart TD
    A[Bus removed or modified] --> B{Does it have trips?}
    B -- No --> Z[Apply the change]
    B -- Yes --> C{For each trip: is there another free bus<br/>with the same capacity?}
    C -- Yes --> D[Reassign the trip<br/>passengers keep their tickets]
    C -- No --> E[Cancel the trip and its tickets]
    D --> Z
    E --> Z
```

### Design decisions
- **Matching capacity on reassignment** guarantees that every ticket already sold still has a seat.
- **Seats initialized from the bus capacity**, then adjusted on each purchase and cancellation.
- **Referential integrity in the database**: deleting a trip cascades to its tickets and assignments.
- **Clear separation of concerns**: routes, controllers and EJS views in their own folders.

## Data model

```mermaid
erDiagram
    CHIVAS ||--o{ VIAJES : operates
    VIAJES ||--o{ TIQUETES : sells
    USUARIOS ||--o{ TIQUETES : buys
    CHIVAS {
        int id
        string matricula
        int capacidad
        string estado
        string conductor
    }
    VIAJES {
        int id
        date fecha
        time hora
        string origen
        string destino
        int duracion
        float precio
        int tiquetes_disponibles
    }
    TIQUETES {
        int id
        int cantidad
    }
    USUARIOS {
        int id
        string nombre
        string email
    }
```

## Tech stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express |
| Views | EJS, Tailwind CSS |
| Data | MySQL |
| Tooling | Nodemon, PostCSS, dotenv, Morgan |

## Getting started

### Prerequisites
- Node.js and npm
- A MySQL server

### Installation

```bash
git clone https://github.com/maalvarezmu/chivas-ticket-booking-system.git
cd chivas-ticket-booking-system
npm install
cp .env.example .env   # fill in your MySQL credentials
```

Create the database with `database/db.sql`, replacing `tu_base_de_datos` with the value of `DB_DATABASE`. The script includes sample buses, trips and a demo user.

### Run

```bash
npm run build        # compile Tailwind CSS
npm run dev:server   # http://localhost:3000
```

## Project structure

```text
database/db.sql        Schema and sample data
src/app.js             Express setup
src/routes/            URL to controller mapping
src/controllers/       Booking and scheduling logic
src/views/             EJS templates
src/public/            Styles and images
```

## Context and credits

Built for the Requirements Engineering course. Images from [Pexels](https://www.pexels.com/license/).

## License

Released under the MIT License. See [LICENSE](LICENSE).
