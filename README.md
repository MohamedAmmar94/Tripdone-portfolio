# TripDone — Travel & Tourism Booking Platform

A multi-service travel and tourism platform built to simplify booking and managing travel-related services in Saudi Arabia and internationally.

TripDone brings multiple service categories under one platform, supported by a Laravel backend, RESTful APIs, an administrative dashboard, payment integrations, and background processing.

> **Repository Scope:** This repository contains project documentation and application screenshots for portfolio and presentation purposes. The application source code is not included.

## Project Overview

TripDone provides a unified platform for managing different travel and lifestyle services, including:

- Restaurant reservations and personal services.
- Car rentals with vehicle selection and booking schedules.
- Airport pickup, drop-off, and additional airport services.
- Visa services and document submission workflows.
- Marine trips, destinations, and yacht-related services.
- VIP services and personalized experiences.
- Personal care and shopping services.
- International eSIM packages.
- Order-related chat, notifications, and customer support.
- Invoicing, payment processing, and refunds.

## Application Showcase

The following screenshots demonstrate selected customer-facing application screens.

| Welcome Screen | Travel Services |
|---|---|
| <img src="assets/screenshots/start.webp" width="240" alt="TripDone welcome screen"/> | <img src="assets/screenshots/services.webp" width="240" alt="TripDone travel services"/> |

| Restaurant Booking | Car Rental Booking |
|---|---|
| <img src="assets/screenshots/restaurants.webp" width="240" alt="Restaurant discovery and booking"/> | <img src="assets/screenshots/rent%20form.webp" width="240" alt="Car rental booking form"/> |

## Platform Capabilities

### Customer Application & APIs

- Customer authentication and profile management.
- Browsing travel services and destinations.
- Restaurant discovery and reservation workflows.
- Car rental requests and scheduling.
- Airport, visa, marine, and VIP service requests.
- eSIM package discovery and ordering.
- Dynamic order information and document submission.
- Invoices, payment status tracking, and refunds.
- Order-related chat and notifications.

### Administrative Management

- Customer, user, role, and permission management.
- Service catalogs, destinations, countries, cities, and airports.
- Management of different service categories and their pricing.
- Order lifecycle and booking management.
- eSIM packages and provider synchronization.
- Invoice and payment monitoring.
- Reports, analytics, and operational dashboards.

## Backend Engineering Contributions

The backend was built with Laravel and organized around reusable services and domain-specific business logic.

Key engineering areas included:

- Designing RESTful APIs for customer-facing applications.
- Supporting multiple service types through a unified order structure.
- Implementing service-specific validation and data handling.
- Integrating external payment and eSIM providers.
- Building invoice calculation and payment lifecycle handling.
- Implementing background jobs and queue-based processing.
- Managing authentication and API access control.
- Separating business logic through Services, Factories, and Strategy-based calculators.

## Key Technical Challenges & Solutions

### 1. Handling Multiple Service Types

Different services such as restaurants, car rentals, airport transfers, visas, marine trips, and eSIM require different fields, validation rules, and workflows.

The system uses a shared order structure while keeping service-specific request data and processing logic separate. This makes it possible to support different booking experiences without forcing every service into the same data model.

### 2. Flexible Invoice Calculation

Each service can have its own pricing rules and additional charges.

Factory and Strategy patterns were used to separate invoice calculation logic for services such as:

- Visa bookings.
- Restaurant reservations.
- Car rentals.
- eSIM packages.
- Airport services.

This keeps pricing logic isolated and makes it easier to extend the platform with additional service categories.

### 3. Payment Lifecycle & Transaction Handling

Payment operations can have different states, including successful, pending, failed, and refunded.

The payment verification process was separated from order completion to ensure that invoices, transactions, and related notifications are updated according to the payment result.

The integration also includes payment status checks, logging, error handling, and safeguards against duplicate provider requests.

### 4. External Provider Integrations

The platform integrates with external services, including:

- **TAP Payments:** Payment processing, refunds, and transaction status verification.
- **Tajawal / eSIM API:** Synchronizing supported countries and packages, managing pricing, and creating eSIM orders.

Provider integrations were organized into dedicated service layers to isolate external API communication from the core application logic.

### 5. eSIM Package Synchronization

eSIM package availability and provider data can change over time.

A synchronization process was implemented to retrieve countries and packages, update pricing and fees, track provider availability, and deactivate outdated packages instead of unexpectedly deleting them.

### 6. Authentication & API Security

The platform uses multiple security mechanisms depending on the integration and use case:

- Laravel Sanctum for customer API authentication.
- Firebase Authentication and Firebase App Check integrations.
- Protected routes and request throttling.
- Middleware for API access control and localization.

### 7. Background Processing & Notifications

Laravel Jobs and Queues are used for asynchronous operations such as payment follow-ups and notification delivery.

Redis supports queue and caching operations, while Pusher and Firebase integrations provide real-time and push notification capabilities.

## Technical Architecture

The application follows Laravel's MVC architecture, with dedicated services for business operations and external integrations.

```mermaid
flowchart TD
    A[Customer Mobile Application] --> B[RESTful API]
    C[Admin Dashboard] --> D[Laravel Web Application]

    B --> E[Authentication & Middleware]
    E --> F[Controllers & Validation]
    D --> F

    F --> G[Business Services]
    G --> H[Order Management]
    G --> I[Invoice & Payment Calculators]
    G --> J[External Provider Services]

    H --> K[(MySQL)]
    I --> K
    J --> L[TAP Payments]
    J --> M[Tajawal eSIM API]

    G --> N[Laravel Jobs & Queues]
    N --> O[(Redis)]
    N --> P[Firebase / Pusher]
```

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | PHP 8.1+, Laravel 10 |
| API & Authentication | REST APIs, Laravel Sanctum, Firebase Authentication, Firebase App Check |
| Database | MySQL 8, Eloquent ORM, Migrations |
| Caching & Queues | Redis, Laravel Queues, Jobs |
| Architecture & Design | MVC, Service Layer, Factory Pattern, Strategy Pattern |
| Payments | TAP Payments |
| External Integrations | Tajawal eSIM API, Firebase, Firestore, Pusher, SMTP |
| Admin & Frontend | Blade, JavaScript, Bootstrap, Axios, Vite |
| Media & Documents | Spatie Media Library, DomPDF, mPDF |
| Monitoring & Reporting | Laravel Telescope, Laravel Charts |
| Testing | PHPUnit, Feature Tests, Browser Tests |
| Infrastructure | Docker, Docker Compose, Apache, Supervisor |

## Engineering Highlights

- Designed APIs for a multi-service booking platform.
- Implemented reusable service-specific business logic.
- Integrated payment gateways and external service providers.
- Built flexible invoice calculation strategies.
- Handled payment states, verification, and refunds.
- Implemented eSIM package synchronization.
- Used asynchronous jobs for background operations.
- Applied authentication, authorization, and request protection.
- Worked with Docker-based development environments.
- Added automated tests for important application workflows.

## Repository Information

This repository is intended to showcase the TripDone project through its documentation, architecture overview, technical challenges, and application screenshots.

The production application source code is not included in this repository.

---

**TripDone** — A multi-service travel booking platform powered by Laravel.