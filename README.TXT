# Library Management System

A desktop library management application developed in Java. It consists of a JavaFX frontend and a Spring Boot REST API connected to an Oracle Database.

The application provides separate functionality for administrators, librarians and readers, covering book management, loans, user accounts and library finances.

## Features

- **Book Catalog** - Browse, add, edit and remove books, including their titles, authors, ISBNs, categories and availability status.
- **Loan Management** - Register book loans, process returns, track due dates and extend eligible loans.
- **User Accounts** - Register and manage user accounts, update profile information and change passwords.
- **Role-Based Access** - Separate permissions and functionality for administrators, librarians and readers.
- **Staff Management** - Manage library employees and their employment information.
- **Financial Management** - Record income and expenses, edit transactions, filter entries by date and view financial summaries.
- **Overdue Penalties** - Automatically calculate penalties for overdue loans according to configurable rules.
- **System Settings** - Configure loan duration, borrowing limits and daily penalty rates.
- **Activity Logging** - Record important operations performed within the application.

## Architecture

The application consists of two independent modules:

- **Frontend** - A JavaFX desktop application providing the graphical user interface and communicating with the backend through HTTP requests.
- **Backend** - A Spring Boot REST API responsible for business logic, authentication, authorization and database operations.

The backend uses Spring Data JPA and Hibernate to communicate with the Oracle Database.

## Technologies

- Java 17
- JavaFX 17
- Spring Boot 3.5
- Spring Security
- Spring Data JPA
- Hibernate
- Oracle Database
- JDBC
- JWT
- BCrypt
- Maven
- Docker Compose
- JUnit 5

## Running the Application

The Oracle Database can be started using Docker Compose:

```bash
docker compose up -d
```

Start the backend by running `BackendApplication.java` from the `backend` module.

Once the backend is running, start the desktop application by running `HelloApplication.java` from the `frontend` module.

The application connects to the backend through its local REST API.
