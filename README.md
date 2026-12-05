# Clinic Management API

A Spring Boot backend for managing clinic appointments, doctor schedules, and patient records. The API supports registration with email verification, JWT authentication, and appointment notifications over WebSocket.

## Features

- Register users, verify their email with a one-time code, and issue and refresh JWTs.
- Find available doctor time slots and create, confirm, reschedule, or cancel appointments.
- Manage doctor profiles, specialisations, services, and schedules.
- Track patient history, measurements, medication, and lab analyses.
- Authenticate STOMP connections for real-time notifications.

The project uses **Java 21**, **Spring Boot 3.5.0**, **Spring Security**, **Spring Data JPA**, **MySQL**, and the **Maven Wrapper**. The repository also includes a Dockerfile and a Compose configuration for the application and MySQL 8.

## Run locally

1. Install JDK 21 and start a local MySQL server. Create a database named `doclib` and a development account with access to it.
2. Save your local settings in a file outside the repository. Set the JDBC connection, a development JWT signing secret, and the SMTP settings for the email verification flow. Replace every example value before running the application.

   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/doclib
       username: YOUR_LOCAL_DB_USER
       password: YOUR_LOCAL_DB_PASSWORD
     security:
       jwt:
         secret-key: YOUR_LOCAL_JWT_SIGNING_SECRET
     mail:
       host: YOUR_SMTP_HOST
       port: 587
       username: YOUR_SMTP_USER
       password: YOUR_SMTP_PASSWORD
   ```

3. From the repository root, point Spring Boot at that configuration file and start the application.

   ```bash
   export SPRING_CONFIG_ADDITIONAL_LOCATION='file:/path/to/clinic-local.yaml'
   sh ./mvnw spring-boot:run
   ```

   ```powershell
   $env:SPRING_CONFIG_ADDITIONAL_LOCATION = 'file:C:/path/to/clinic-local.yaml'
   .\mvnw.cmd spring-boot:run
   ```

The API listens on `http://localhost:8080`. Use synthetic patient records and a development mail account for local testing.

## API examples

| Request | Purpose |
| --- | --- |
| `POST /auth/register` | Register a user and start email verification |
| `POST /auth/verify-otp` | Verify the one-time email code |
| `POST /auth/login` | Sign in and receive tokens |
| `POST /auth/refresh` | Refresh tokens |
| `GET /doctors/{id}` | View a doctor profile |
| `GET /appointments/doctor/{doctorId}/available-slots` | View available appointment times |
| `POST /appointments/{id}` | Create an appointment |
| `PUT /appointments/{id}/reschedule/{appointmentId}` | Reschedule an appointment |
| `GET /patients/{id}` | View a patient record |

See the [full API documentation](./Full_API_Documentation.pdf) for additional routes and request and response examples.

### WebSocket authentication

The WebSocket endpoint is `/ws`. Send `Authorization: Bearer <token>` during the handshake or on the STOMP `CONNECT` frame. The broker supports `/queue` and `/topic` destinations, and application messages use `/app`.

## Source layout

| Directory | Contents |
| --- | --- |
| [`controllers`](./src/main/java/com/example/DocLib/controllers) | HTTP endpoints |
| [`services`](./src/main/java/com/example/DocLib/services) | Clinic and notification workflows |
| [`repositories`](./src/main/java/com/example/DocLib/repositories) | Database access |
| [`security`](./src/main/java/com/example/DocLib/security) | JWT and WebSocket authentication |
