# desafio-financas

Money transfer API based on the [PicPay backend challenge](https://github.com/PicPay/picpay-desafio-backend). Users send money to each other; merchants can receive but not send.

## How a transfer works

`POST /transactions` checks, in this order:

1. payer and payee exist
2. the payer is not a merchant (`LOJISTA`)
3. the payer has enough balance
4. an external authorizer (`util.devi.tools/api/v2/authorize`) approves it. This mock refuses calls at random with HTTP 403, which the API reports as "Erro na autorização do serviço". Retrying usually works.

If all checks pass, both balances change in a single database transaction and a notification for the payee goes to the `email-processed` Kafka topic. A consumer in the same app picks it up and calls the notification mock, retrying with a fixed back-off when the call fails.

## Stack

Java 17, Spring Boot 3.4, Spring Security with JWT, Spring Data JPA, H2, Spring Kafka, Bean Validation.

## Running

You need Java 17 or newer and a Kafka broker on `localhost:9092`. With Docker:

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
./mvnw spring-boot:run
```

The API starts on port 8080 with two seeded users, `teste@hotmail.com` (id 0) and `teste2@hotmail.com` (id 1), both with password `123456`. The H2 console is at `/h2-console` (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password).

## Endpoints

| Method | Path | Auth | What it does |
|---|---|---|---|
| `POST` | `/users` | public | create a user |
| `GET` | `/users` | public | list users and balances |
| `POST` | `/users/login` | public | returns `{"token": "..."}`, valid for 4 hours |
| `POST` | `/transactions` | Bearer token | transfer money |

```bash
curl -X POST localhost:8080/users/login -H "Content-Type: application/json" \
  -d '{"email":"teste@hotmail.com","password":"123456"}'

curl -X POST localhost:8080/transactions -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"amount":10,"payerId":0,"payeeId":1}'
```

A new user needs `fullname`, `document`, `email`, `password`, `amount`, `userType` (`COMUM` or `LOJISTA`) and `role` (`ROLE_CUSTOMER` or `ROLE_ADMINISTRATOR`).

## Known issues

- The seed script inserts users and roles with ids 0 and 1, while the id sequence also starts at 1. Right after startup the first two `POST /users` calls hit a primary key conflict and come back as 403, because Spring Security also guards the `/error` page. The third call works.
- Validation and error messages are in Portuguese.
