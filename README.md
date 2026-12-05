# Bookteria

Backend microservices for a book social network, built with Java 21 and Spring Boot.

## Current implementation

- `identity-service`: authentication, users, roles and permissions; port 8080, context path `/identity`.
- `profile-service`: Spring Boot application skeleton; port 8081, context path `/profile`. No API controllers yet.
- `web-app`, `mobile-app` and the other service directories are placeholders with README files.

There is no web frontend in this repository. Opening the service root in a browser does not display a website.

## Requirements

- JDK 21
- MySQL 8 with a database named `bookteria_identity`
- Maven 3.9.5, or the included Maven wrapper

## Run on Windows

Create the MySQL database first:

```sql
CREATE DATABASE IF NOT EXISTS bookteria_identity;
```

Configure environment variables in PowerShell. Replace the password with your local MySQL password. The JWT signing key must contain at least 64 random bytes; the example generates a new local key.

```powershell
$env:DB_URL = 'jdbc:mysql://localhost:3306/bookteria_identity'
$env:DB_USERNAME = 'root'
$env:DB_PASSWORD = '<your-local-mysql-password>'
$keyBytes = New-Object byte[] 64
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($keyBytes)
$rng.Dispose()
$env:JWT_SIGNER_KEY = [Convert]::ToBase64String($keyBytes)

Set-Location identity-service
.\mvnw.cmd spring-boot:run
```

Keep the same signing key between restarts if existing tokens must remain valid. Environment variables must be set in the terminal that starts the service; Spring Boot does not automatically read a `.env` file.

In another PowerShell terminal, start the profile service:

```powershell
Set-Location profile-service
.\mvnw.cmd spring-boot:run
```

On a fresh MySQL database, the identity service creates a local administrator account: `admin` / `admin`. Change this password before shared use.

## Verify the identity API

```powershell
$login = Invoke-RestMethod -Method Post `
  -Uri 'http://localhost:8080/identity/auth/token' `
  -ContentType 'application/json' `
  -Body '{"username":"admin","password":"admin"}'

Invoke-RestMethod -Uri 'http://localhost:8080/identity/users/my-info' `
  -Headers @{ Authorization = "Bearer $($login.result.token)" }
```

## Known test limitation

The identity test suite currently has a failing test caused by a missing `ROLE` table in the H2 test database (`ddl-auto=none`). Runtime login and authenticated user retrieval have been verified with MySQL. To package the current code without running tests, use `.\mvnw.cmd -DskipTests -Dspotless.skip=true package` inside each service directory.
