# Medical Appointment System

A full-stack clinic and hospital management application with dedicated portals for patients, doctors, staff, and administrators. This repository contains the Next.js frontend and works with the companion Spring Boot backend.

- **Frontend repository:** [medical-appointment-frontend](https://github.com/it25101958/medical-appointment-frontend)
- **Backend repository:** [medical-appointment-backend](https://github.com/it25101958/medical-appointment-backend)

## Project Overview

The system brings appointment scheduling, clinical records, laboratory work, room allocation, billing, payments, and feedback into one application.

### Main features

- Public clinic website with service, review, and contact sections
- Patient registration, email verification, login, and password recovery
- JWT authentication and role-based access control
- Separate dashboards for patients, doctors, staff, and administrators
- User and profile management
- Doctor directory and appointment availability
- Appointment booking, rescheduling, status tracking, and cancellation
- Prescription and medication management
- Laboratory, test, order, and result management
- Room and doctor schedule management
- Billing and payment tracking
- Patient feedback submission and moderation
- Responsive design, dark mode, validation, notifications, search, tables, and pagination

## System Architecture

```text
Browser
   |
   v
Next.js frontend (http://localhost:3000)
   |
   | INTERNAL_BACKEND_URL
   v
Spring Boot REST API (http://localhost:8080/api/v1)
   |
   v
MySQL (clinic_management_system)
```

The frontend calls the backend from Next.js server actions and stores the authenticated session token in an HTTP-only cookie. The backend provides a stateless REST API secured with Spring Security and JWT.

## Technology Stack

| Area | Frontend | Backend |
| --- | --- | --- |
| Language | TypeScript | Java 25 |
| Framework | Next.js 16 (App Router), React 19 | Spring Boot 4.0.4 |
| Styling/UI | Tailwind CSS 4, Radix UI, shadcn/ui | - |
| Validation | Zod, TanStack Form | Jakarta Bean Validation |
| Persistence | - | Spring Data JPA, Hibernate |
| Database | - | MySQL |
| Security | HTTP-only auth cookie | Spring Security, JWT, BCrypt |
| Email | - | Spring Mail (SMTP) |
| Build tools | npm | Maven Wrapper |

## Prerequisites

Install the following before starting:

- [Git](https://git-scm.com/)
- [Node.js 20.9 or later](https://nodejs.org/) and npm
- [JDK 25](https://jdk.java.net/25/)
- [MySQL Server](https://dev.mysql.com/downloads/mysql/)
- An SMTP account for registration verification and password-recovery emails

Maven does not need to be installed separately because the backend includes the Maven Wrapper.

Verify the main tools:

```bash
git --version
node --version
npm --version
java --version
mysql --version
```

## Installation

The recommended layout keeps the frontend and backend next to each other:

```text
Project/
|-- medical-appointment-backend/
`-- medical-appointment-frontend/
```

### 1. Clone both repositories

```bash
mkdir Project
cd Project
git clone https://github.com/it25101958/medical-appointment-backend.git
git clone https://github.com/it25101958/medical-appointment-frontend.git
```

### 2. Configure MySQL

Start MySQL and create the application database:

```sql
CREATE DATABASE clinic_management_system;
```

The backend connection URL also uses `createDatabaseIfNotExist=true`, so a MySQL user with database-creation permission can create it automatically.

### 3. Configure the backend

Inside `medical-appointment-backend`, create this file:

```text
src/main/resources/application.properties
```

Add the following configuration and replace the placeholder values:

```properties
spring.application.name=medical-appointment-backend

spring.datasource.url=jdbc:mysql://localhost:3306/clinic_management_system?allowPublicKeyRetrieval=true&useSSL=false&createDatabaseIfNotExist=true
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_email_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

jwt.secret=replace_with_a_long_random_secret_of_at_least_32_bytes
jwt.expiration-ms=10600000
```

For Gmail, enable two-step verification and use a Google App Password instead of the account password. SMTP is required for email verification and password-reset messages.

The backend ignores `application.properties` so local credentials are not committed. In a deployed environment, use environment variables such as `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`, and `JWT_SECRET`.

### 4. Start the backend

Open a terminal in `medical-appointment-backend`.

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

macOS or Linux:

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

The API should start at [http://localhost:8080](http://localhost:8080), with application endpoints under `http://localhost:8080/api/v1`.

Keep this terminal running.

### 5. Configure the frontend

Open another terminal in `medical-appointment-frontend` and install the exact dependency versions from `package-lock.json`:

```bash
npm ci
```

Create a `.env.local` file in the frontend root:

```env
INTERNAL_BACKEND_URL=http://localhost:8080/api/v1
```

Do not add a trailing slash to this URL. Environment files are ignored by Git.

### 6. Start the frontend

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

## Development Accounts

On first startup, the backend seeds sample data and development accounts:

| Role | Email | Password |
| --- | --- | --- |
| Super administrator | `superadmin@hospital.com` | `Password@123` |
| Doctor | `doctor@hospital.com` | `Password@123` |
| Staff | `staff@hospital.com` | `Password@123` |
| Patient | `patient@hospital.com` | `Password@123` |

These accounts are for local development only. Remove or disable the backend data initializer and replace all default credentials before a production deployment.

## Available Commands

### Frontend

Run these commands from `medical-appointment-frontend`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Run ESLint |
| `npm run build` | Create an optimized production build |
| `npm run start` | Start the previously built production server |

### Backend

Run these commands from `medical-appointment-backend`.

Windows:

```powershell
.\mvnw.cmd test
.\mvnw.cmd clean package
```

macOS or Linux:

```bash
./mvnw test
./mvnw clean package
```

MySQL must be running and the backend configuration must be valid when tests load the Spring application context.

## Frontend Project Structure

```text
src/
|-- app/          Next.js routes, layouts, and pages
|-- components/   Shared UI, layout, and navigation components
|-- features/     Domain modules and role-specific screens
`-- lib/          API client, validation helpers, types, and utilities
```

Feature modules include authentication, appointments, billing, doctors, feedback, laboratories, lab orders and results, medications, payments, prescriptions, profiles, rooms, and schedules.

## API Overview

The backend uses the `/api/v1` prefix. Its main resources are:

| Resource | Endpoint |
| --- | --- |
| Authentication | `/api/v1/auth` |
| Users | `/api/v1/users` |
| Doctors | `/api/v1/doctor` |
| Appointments | `/api/v1/appointment` |
| Rooms and schedules | `/api/v1/room`, `/api/v1/room-schedule` |
| Prescriptions and medications | `/api/v1/prescription`, `/api/v1/medication` |
| Laboratories and tests | `/api/v1/laboratory`, `/api/v1/lab-test` |
| Lab orders and results | `/api/v1/lab-order`, `/api/v1/lab-results` |
| Billing and payments | `/api/v1/billing`, `/api/v1/payment` |
| Feedback | `/api/v1/feedback` |

## Troubleshooting

- **The frontend reports that `INTERNAL_BACKEND_URL` is missing:** create `.env.local` in the frontend root, then restart `npm run dev`.
- **The frontend cannot reach the API:** confirm that the backend is running on port 8080 and that `INTERNAL_BACKEND_URL` includes `/api/v1`.
- **MySQL connection fails:** confirm that MySQL is running and check the database name, username, password, and user permissions.
- **Email sending fails:** verify the SMTP username and App Password. For Gmail, do not use the normal account password.
- **A port is already in use:** stop the process using port 3000 or 8080, or configure another port. If the frontend origin changes, update the allowed origin in the backend `SecurityConfig.java`.
- **Authentication returns `401 Unauthorized`:** log in again and confirm that both applications are using the expected backend URL.
- **Java or Maven compilation fails:** confirm that `java --version` reports JDK 25 and run the included Maven Wrapper rather than a different system Maven version.

## Group Members

- IT25101952 - Lekamwasam N. L. P. M.
- IT25101953 - Nanayakkara Y. S.
- IT25101955 - Wijesekara M. G. N. L.
- IT25101958 - Chamila A. L. G.
- IT25101973 - Patabendi M. K. K.
- IT25101986 - Thashmina P. G. D.

## License

This project is available under the [MIT License](LICENSE).
