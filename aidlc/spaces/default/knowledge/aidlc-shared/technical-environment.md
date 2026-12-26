# Technical Environment

## Stack
| Area     | Required                                                 |
| -------- | -------------------------------------------------------- |
| Backend  | Java 25, Spring Boot 4.2, Maven wrapper                  |
| Frontend | Angular 22, TypeScript, standalone components            |
| Database | PostgreSQL,            |
| Runs on  | Local Mac for now. No cloud service.                     |

## Structure
- One repository: backend/ and frontend/.
- One backend application, with packages by feature: user, item, stock, sale.
- REST API under /api/v1, documented with OpenAPI.
- All errors use the RFC 9457 problem format.

## Security
- Spring Security with server-side roles. Hiding a button is not security.
- Passwords are stored only as strong one-way hashes.
- Secrets come from environment variables.

## Testing
- Backend: JUnit for rules, integration tests on real PostgreSQL.
- Frontend: the unit test runner that Angular CLI sets up.
- Every acceptance check in the requirement has an automated test.

## Instructions
- Postgres is locally installed user is 'postgres' and pass 'postgres'

## Not allowed
| Not allowed                   | Reason                 | Use instead       |
| ----------------------------- | ---------------------- | ----------------- |
| H2 in tests                   | Differs from PostgreSQL| Real PostgreSQL   |
| Hibernate creating the schema | Changes are not tracked| Flyway migrations |
| double or float for money     | Rounding errors        | BigDecimal        |