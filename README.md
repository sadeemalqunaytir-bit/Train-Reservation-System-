
# Train Schedule and Reservation Management System

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Agile](https://img.shields.io/badge/Agile-Scrum-00897B?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-MVC-70558D?style=for-the-badge)

## Project Overview

The Train Schedule and Reservation Management System is an academic software development project developed at Imam Mohammad Ibn Saud Islamic University (IMSIU).

The system is designed to provide a centralized platform for managing train operations, schedules, passenger information, ticket reservations, and seat allocation through an organized and user-friendly interface.

The project aims to improve operational efficiency, minimize manual errors, maintain data accuracy, and support administrative decision-making.

## System Features

The system's functional requirements are organized into six main modules:

### 1. User Management
- User login and logout.
- Role-based access for administrators and staff.
- Password management.

### 2. Train and Schedule Management
- Create, modify, and delete trains and schedules.
- Manage train routes, departure times, and arrival times.
- Manage seat capacity and ticket pricing.
- Monitor train availability.

### 3. Reservation and Ticketing
- Check seat availability.
- Create and cancel ticket reservations.
- Update available seat capacity.
- Prevent overbooking.
- Generate unique booking identifiers.

### 4. Passenger Management
- Register new passengers.
- View and update passenger information.
- Manage passenger booking history.

### 5. Dashboard and Reports
- Display operational statistics.
- Monitor train occupancy and reservations.
- Generate daily, weekly, and monthly reports.
- Analyze revenue and operational performance.

### 6. Security and Data Validation
- Validate user credentials and input data.
- Prevent invalid or duplicate records.
- Define access permissions.
- Maintain data integrity.

## Technologies Used

- **Programming Language:** Dart
- **Framework:** Flutter
- **Version Control:** Git and GitHub
- **Development Methodology:** Agile Scrum
- **Architectural Pattern:** Model-View-Controller (MVC)
- **System Modeling:** UML

## System Architecture

The system follows the Model-View-Controller (MVC) architectural pattern to improve system organization, maintainability, and testability.

| Component | Responsibility |
|---|---|
| Model | Manages users, trains, passengers, reservations, and application data. |
| View | Displays system information and provides interactive user interfaces. |
| Controller | Processes user requests and coordinates interactions between the Model and View. |

## System Modeling

The system was modeled using Unified Modeling Language (UML) diagrams to represent its structure, behavior, and interactions.

- Use Case Diagrams
- Sequence Diagrams
- Activity Diagrams
- Class Diagram
- MVC Architecture Diagram

## Development Process

The project was developed using Agile Scrum across three sprints.

| Sprint | Main Activities |
|---|---|
| Sprint 1 | Project initiation, scope definition, requirements engineering, product backlog creation, and sprint planning. |
| Sprint 2 | UML modeling, architectural design, and initial implementation. |
| Sprint 3 | Continued implementation, functional testing, documentation, and first application release. |

## Software Testing

Functional testing was conducted to evaluate system behavior and verify selected requirements.

The documented test cases covered:

- User authentication
- Username and password validation
- Credential verification
- Passenger registration
- Passenger information validation
- Duplicate record detection
- Error handling
- Saving passenger information

All documented test cases produced their expected results.

## Application Screenshots

<!-- Add actual application screenshots here -->

## Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- An IDE with Flutter support

### Installation

Clone the repository:

```bash
git clone https://github.com/sadeemalqunaytir-bit/Train-Reservation-System-.git
```

Install the required dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## Development Team

- Sadeem Saud Al-Qunaytir — Team Leader
- Sadeem Al-Nahdi
- Retal Al-Rajhi
- Najd Al-Obaishi
- Aryam Alshehri
- Reema Al-Subaie

## Academic Information

- **University:** Imam Mohammad Ibn Saud Islamic University (IMSIU)
- **College:** College of Computer and Information Sciences
- **Department:** Computer Science
- **Course:** CS1350 — Software Engineering I
- **Instructor:** Dr. Rawan Albusayli
- **Academic Year:** 2025–2026

---

Developed collaboratively as part of an academic software engineering project.
