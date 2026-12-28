# Banking Application with Spring Boot and Axon Framework

An event-sourced bank account service built with Spring Boot and Axon Framework. Accounts are modelled as an Axon aggregate, every change is stored as an event in MongoDB, and the full event history of an account can be read back through the API. The code follows the CQRS pattern, with separate command and query controllers and services.

## Features

- Create a bank account with a starting balance, currency, first name and last name. The account ID is a generated UUID.
- Credit and debit money on an account.
- Account status handling driven by events:
  - A new account is `CREATED` and then immediately `ACTIVATED`.
  - A debit that takes the balance below zero puts the account on `HOLD`.
  - A credit that brings a negative balance back to zero or above re-activates the account.
- List every event recorded for an account (event sourcing audit trail).

### Commands and events

| Command | Events produced |
| --- | --- |
| `CreateAccountCommand` | `AccountCreatedEvent`, `AccountActivatedEvent` |
| `CreditMoneyCommand` | `MoneyCreditedEvent` (and `AccountActivatedEvent` when leaving a negative balance) |
| `DebitMoneyCommand` | `MoneyDebitedEvent` (and `AccountHeldEvent` when going negative) |

## Tech stack

- Java 8
- Spring Boot 2.1 (Web, Actuator, Data MongoDB)
- Axon Framework 3.2 (`axon-spring-boot-starter`, `axon-mongo`)
- MongoDB as the event store
- Springfox Swagger annotations
- Maven (wrapper included)

## Project structure

```
src/main/java/com/progressivecoder/es/eventsourcingaxonspringboot/
  aggregates/     AccountAggregate and Status
  commands/       Create, credit and debit commands
  events/         Account and money events
  config/         MongoDB event storage engine configuration
  controllers/    Command and query REST controllers
  services/       Command and query services
  dto/commands/   Request bodies
```

## Getting started

Prerequisites: JDK 8 and a MongoDB instance.

The connection string is set in `src/main/resources/application.properties`:

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/test_db
```

Start MongoDB locally (or change the URI), then run:

```bash
./mvnw spring-boot:run
```

The service starts on `http://localhost:8080`.

## API endpoints

| Method | Path | Body | Description |
| --- | --- | --- | --- |
| POST | `/bank-accounts` | `{"startingBalance", "currency", "firstName", "lastName"}` | Create an account, returns the account ID |
| PUT | `/bank-accounts/credits/{accountNumber}` | `{"creditAmount", "currency"}` | Credit money to an account |
| PUT | `/bank-accounts/debits/{accountNumber}` | `{"debitAmount", "currency"}` | Debit money from an account |
| GET | `/bank-accounts/{accountNumber}/events` | | List all events stored for the account |

Example:

```bash
curl -X POST http://localhost:8080/bank-accounts \
  -H "Content-Type: application/json" \
  -d '{"startingBalance": 100, "currency": "USD", "firstName": "Jane", "lastName": "Doe"}'
```
