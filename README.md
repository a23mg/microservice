# Microservices LAB

A small online shop: an API Gateway in front of Product, Cart and Order services, each with its own
MySQL database. Node.js, Express, MySQL 8.4, JWT, Docker Compose.

## Run

Needs Docker Desktop. Node.js 20+ is needed only for the test script.

```powershell
Copy-Item .env.example .env
```

```powershell
docker compose up -d --build --wait
```

```powershell
node tests/e2e.mjs
```

Expected: `Result: 26 passed, 0 failed`. Everything goes through `http://localhost:8080`.

Stop with `docker compose down`. Add `-v` to also delete the database.

## Demo users

| username | password | role |
|---|---|---|
| alice | alice123 | user |
| bob | bob123 | user |
| admin | admin123 | admin |

Lab only: a real system needs hashed passwords and its own `JWT_SECRET`.

## Submission files

- [API Gateway design](docs/gateway-design.md)
- [Report](docs/report.md)
- [Postman collection](docs/postman/microservices-lab.postman_collection.json): run "Login alice" and
  "Login admin" first; they store the tokens.
- [Test output](docs/evidence/e2e.txt) and [experiment output](docs/evidence/experiments.txt)
