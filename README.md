# SpringMarket (backend)

The REST API of a simple online market: users register, log in, look at products, and place or cancel an order. The interface is in [springmarket-frontend](https://github.com/syrtm/springmarket-frontend).

I built it to learn how authentication works in Spring Security, from the login request to a protected endpoint.

## Endpoints

| Endpoint | Method | Login needed | Purpose |
|---|---|---|---|
| `/auth/register` | POST | No | Create an account |
| `/auth/login` | POST | No | Get a JWT, valid for one hour |
| `/products` | GET | No | List products |
| `/products/{id}` | GET | Yes | Product details |
| `/orders/add` | POST | Yes | Place an order |
| `/orders/getOrder` | GET | Yes | See your order |
| `/orders/cancel` | POST | Yes | Cancel your order |

Send the token as `Authorization: Bearer <token>`.

## Run it

You need Java 21 and PostgreSQL.

1. Create a PostgreSQL database named `springmarket`.
2. Set your own user, password and `jwtSecret` in `src/main/resources/application.properties`.
3. Start the application:
   ```bash
   ./mvnw spring-boot:run
   ```

The API runs on `http://localhost:8083`. On each start the tables are created again and filled with 25 sample products.

## Limits

This is a learning project. There is no real payment, and the card number field is stored as plain text, so never enter a real one.

## Stack

Java 21, Spring Boot 3, Spring Security, JWT, JPA, PostgreSQL.

---

Built by [Selay Yırtımcı](https://syrtm.github.io)
