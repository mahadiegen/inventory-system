## Mandated
- Every stock change goes through the stock movement service in one
  database transaction.
- Every API endpoint checks the user's role on the server.

## Forbidden
- Never edit a Flyway migration that is already merged. Add a new one.
- Never add a library that is not in technical-environment.md without asking.