# Disaster Coordination & Resource Management System

A backend system built with **Java and Spring Boot** to coordinate relief efforts during disasters. Citizens send aid requests with a map pin, coordinators approve them and pick the nearest warehouse, and warehouse officers prepare and ship the supplies. Everything is exposed through a role-based REST API.

> **Status:** In development

## Features

- **47 REST endpoints** in 5 controllers, one group per role (see [API_DOCUMENTATION.md](API_DOCUMENTATION.md))
- **Login with SMS verification:** TC ID number + phone + password, a 6-digit code is sent by SMS (Twilio) and is valid for 10 minutes. A correct code returns a JWT token. New citizens are registered automatically on their first login.
- **Role-based authorization:** Spring Security with `ADMIN`, `KOORDINATOR`, `DEPO_SORUMLUSU` and `USER` roles; each role can only access its own URL prefix. Sessions are stateless and passwords are hashed with BCrypt.
- **Nearest warehouse suggestion:** for each aid request, warehouses with enough stock are listed and sorted by distance (Haversine formula)
- **Province detection:** the province of a request is found from the map pin with reverse geocoding (OpenStreetMap Nominatim)
- **Aid request workflow:** a citizen creates a request, a coordinator approves or rejects it, the warehouse officer prepares it and ships it (`HAZIRLANIYOR` → `YOLDA` → `TESLIM_EDILDI`)
- **Transfers between warehouses:** requests for extra stock go through admin approval and the same shipment steps
- **Warehouse management:** physical, central and virtual warehouses; coordinators assign officers to virtual warehouses of their province
- **Disaster management:** admins activate and cancel disasters (`DEPREM`, `SEL`, `YANGIN`, `FIRTINA`, `HEYELAN`)
- **Audit log:** Hibernate Envers records who changed a warehouse or material and when
- **Validation and error handling:** Turkish ID number algorithm check, password rules (8-16 characters, upper/lower case, digit, special character), phone format, coordinate limits for Turkey, and 20+ custom exceptions handled in one global exception handler with custom 401/403 responses
- **Business rules:** maximum 3 active pins per user, forced password change flag on first login for staff accounts

## Tech Stack

| Area | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.4.5 (Web, Data JPA, Security, Validation) |
| Database | PostgreSQL |
| Authentication | JWT (JJWT 0.12.6), BCrypt |
| SMS | Twilio SDK |
| Auditing | Hibernate Envers |
| Build tool | Maven (Maven Wrapper included) |

## Project Structure

```
src/main/java/AfetYonetimSistemi
├── Controller   # REST endpoints (Auth, User, Koordinator, DepoGorevlisi, Admin)
├── Service      # Business logic, SMS, geocoding, distance calculation
├── Repository   # Spring Data JPA repositories
├── Entity       # JPA entities
├── DTO          # Request / response objects
├── Model        # Enums (roles, disaster types, shipment status ...)
├── Exception    # Custom exceptions and global exception handler
├── config       # Spring Security configuration
├── filter       # JWT authentication filter
├── Util         # JWT utility
└── Log          # Envers audit revision
```

## API Overview

| Group | Endpoints | Base path | Role |
|---|---|---|---|
| Auth | 3 | `/api/auth` | public |
| User | 6 | `/api/user` | `USER` |
| Coordinator | 17 | `/api/koordinator` | `KOORDINATOR` |
| Warehouse officer | 10 | `/api/depo-gorevlisi` | `DEPO_SORUMLUSU` |
| Admin | 11 | `/api/admin` | `ADMIN` |

Full endpoint list, response models and status codes are in [API_DOCUMENTATION.md](API_DOCUMENTATION.md).

## Getting Started

### Requirements

- JDK 21
- PostgreSQL
- A Twilio account (to send SMS verification codes)

### Run locally

```bash
# 1. Clone the repository
git clone https://github.com/OnurOzdemir-dev/AfetYonetimSistemi.git
cd AfetYonetimSistemi

# 2. Create a PostgreSQL database (for example: projedb)

# 3. Copy the example configuration and fill in your own values
cp src/main/resources/application.properties.example src/main/resources/application.properties

# 4. Start the application (use mvnw.cmd on Windows)
./mvnw spring-boot:run
```

`application.properties` is listed in `.gitignore`, so your secrets are not committed. Values to set:

| Property | Description |
|---|---|
| `spring.datasource.*` | PostgreSQL URL, username and password. Tables are created automatically (`ddl-auto=update`). |
| `jwt.secret` | Base64-encoded secret key for signing tokens |
| `jwt.expiration` | Token lifetime in milliseconds (example file: 24 hours) |
| `app.gecici-sifre` | Temporary password for staff accounts created by an admin |
| `twilio.account-sid`, `twilio.auth-token`, `twilio.phone-number` | Twilio credentials for SMS |

## Authentication Flow

1. `POST /api/auth/login` with TC number, phone number and password
2. A 6-digit code is sent to the phone by SMS
3. `POST /api/auth/verify` with the code returns a JWT token, the role and a first-login flag
4. Send `Authorization: Bearer <token>` with every other request

The API is designed to work with a separate frontend; CORS is configured for `http://localhost:3000`.

## Author

**Onur Özdemir** - Computer Engineering student, Munzur University
[LinkedIn](https://www.linkedin.com/in/onur-%C3%B6zdemir-b991b929a) · [GitHub](https://github.com/OnurOzdemir-dev)
