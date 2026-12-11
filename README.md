# MITS Student Placement Management Portal

A production-oriented web application for the placement department of **Madanapalle Institute of Technology & Science (MITS)**, Andhra Pradesh, India.

The portal allows students to register, verify their identity, view eligible placement drives, apply to companies, and track application status. Placement officers can manage companies, create drives, configure eligibility criteria, review applicants, and update selection statuses.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, TypeScript, Vite, React Router DOM, Tailwind CSS |
| Backend | Java 17, Spring Boot 3.2, Spring Security, Spring Data JPA, JWT |
| Database | MySQL 8.0, Flyway migrations |
| Build | Maven (backend), npm (frontend) |

---

## Project Structure

```
placement-management-portal/
├── src/                          # React frontend (Vite project root)
│   ├── components/               # Reusable UI components
│   ├── hooks/                    # Custom React hooks (useAuth)
│   ├── layouts/                  # Layout wrappers (Student, Officer, Public)
│   ├── pages/                    # Page components
│   │   ├── public/               # Login, Register, Verification, Unauthorized
│   │   ├── student/              # Dashboard, Profile, Drives, Applications
│   │   └── officer/              # Dashboard, Companies, Drives, Applicants, Reports
│   ├── services/                 # API service layer
│   ├── types/                    # TypeScript type definitions
│   └── utils/                    # Utility functions (formatting, etc.)
├── backend/                      # Java Spring Boot backend
│   ├── pom.xml
│   ├── src/main/java/com/mits/placement/
│   │   ├── config/               # Security configuration
│   │   ├── controller/           # REST controllers
│   │   ├── dto/                  # Data Transfer Objects
│   │   ├── entity/               # JPA entities
│   │   ├── exception/            # Custom exceptions + global handler
│   │   ├── repository/           # Spring Data JPA repositories
│   │   ├── security/             # JWT, UserDetailsService, filters
│   │   ├── service/              # Business logic (AuthService, StudentService, OfficerService)
│   │   └── util/                 # Security utilities
│   ├── src/main/resources/
│   │   ├── application.yml       # Main configuration
│   │   └── db/migration/         # Flyway SQL migrations
│   └── src/test/                 # Automated tests
├── database/migrations/          # Copy of Flyway migrations (reference)
└── docs/                         # Architecture, API, security documentation
```

---

## Quick Start

### Prerequisites

- Java 17 or later
- Maven 3.8+
- MySQL 8.0+
- Node.js 18+ and npm

### 1. Database Setup

```bash
mysql -u root -p
```

```sql
CREATE DATABASE mits_placement CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'mits_user'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON mits_placement.* TO 'mits_user'@'localhost';
FLUSH PRIVILEGES;
```

### 2. Backend Setup

```bash
cd backend

# Copy and edit environment configuration
cp src/main/resources/application.yml.example src/main/resources/application.yml

# Set your database credentials and JWT secret in application.yml
# or via environment variables:
export DB_USERNAME=mits_user
export DB_PASSWORD=your_secure_password
export JWT_SECRET=your-very-long-secure-jwt-secret-key-at-least-256-bits
export CORS_ORIGINS=http://localhost:5173
export SETUP_TOKEN=your-secure-provisioning-token

# Run (Flyway migrations apply automatically)
mvn spring-boot:run
```

The backend starts at `http://localhost:8080`.

### 3. Frontend Setup

```bash
# From the project root
npm install

# Create .env file
echo "VITE_API_BASE_URL=http://localhost:8080/api" > .env

# Start dev server
npm run dev
```

The frontend starts at `http://localhost:5173`.

### 4. First Placement Officer Provisioning

No default users exist. To create the first placement officer:

```bash
curl -X POST http://localhost:8080/api/officer/setup \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Placement Officer Name",
    "email": "officer@mits.ac.in",
    "password": "StrongPassword123",
    "department": "CSE",
    "designation": "Placement Officer",
    "provisioningToken": "your-secure-provisioning-token"
  }'
```

**Important:** Set `SETUP_TOKEN` to a strong random value before first deployment. After creating the first officer, unset or ignore this value.

### 5. Running Tests

```bash
cd backend
mvn test
```

---

## Key Design Decisions

- **No default users or credentials** — all accounts must be created through registration (students) or the provisioning process (officers).
- **Students cannot self-register as placement officers** — the public registration form only creates STUDENT role accounts.
- **BCrypt password hashing** — no passwords are stored in plaintext.
- **JWT-based authentication** — stateless, with 24-hour token expiration.
- **Server-side eligibility engine** — eligibility is evaluated on the backend using verified student data. Frontend requests cannot bypass checks.
- **Audit trail** — all application status changes are recorded with the officer's name, timestamp, and previous/new values.
- **Historical preservation** — archiving a company or drive does not delete application records.

---

## Documentation

- [Architecture](docs/architecture.md)
- [Database Design](docs/database-design.md)
- [API Documentation](docs/api-documentation.md)
- [Security](docs/security.md)
- [Setup Guide](docs/setup-guide.md)

---

## License

This application is built for Madanapalle Institute of Technology & Science.
