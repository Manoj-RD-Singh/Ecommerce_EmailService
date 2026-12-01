# E-Commerce Email Service

> The notification microservice of an e-commerce clone, built with **Spring Boot 3.3**, **Apache Kafka** and **JavaMail**. It listens to a Kafka topic and sends **welcome emails** through the Gmail SMTP server.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.1-brightgreen)
![Kafka](https://img.shields.io/badge/Messaging-Kafka-black)
![JavaMail](https://img.shields.io/badge/Mail-JavaMail%201.5.5-blue)
![Build](https://img.shields.io/badge/Build-Maven-red)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Features](#2-features)
3. [Tech Stack](#3-tech-stack)
4. [System Architecture](#4-system-architecture)
5. [Project Structure](#5-project-structure)
6. [Data Model](#6-data-model)
7. [API Reference (Messaging Contract)](#7-api-reference-messaging-contract)
8. [Flow Diagrams](#8-flow-diagrams)
9. [Design Document](#9-design-document)
10. [Configuration](#10-configuration)
11. [Getting Started](#11-getting-started)
12. [Testing](#12-testing)
13. [Author](#13-author)

---

## 1. Overview

This service is the **email notification** part of the e-commerce platform. It works as an **event consumer**:

- it subscribes to the Kafka topic `sendEmail`,
- it converts each JSON message into an `EmailDto`,
- it sends the email through the **Gmail SMTP server** using JavaMail.

The service has **no REST endpoints** and **no database**. Other services (for example the User Authentication Service, which publishes a message after sign-up) only need to publish a message to the topic. They do not call this service directly, so the sender and the email service are decoupled.

---

## 2. Features

| Area | Capability |
|------|------------|
| Event consumption | `@KafkaListener` on topic `sendEmail` with consumer group `emailService` |
| Message parsing | JSON message to `EmailDto` (`to`, `from`, `subject`, `body`) with Jackson `ObjectMapper` |
| Email sending | JavaMail `MimeMessage` sent over SMTP (`smtp.gmail.com`, port 587, STARTTLS, authentication) |
| Pluggable email provider | `EmailService` interface with one implementation, `GmailServerEmailService` |
| Welcome email | Sends a welcome message to the recipient address in the event |
| Error handling | Consumer logs processing errors; the mail utility prints send errors |
| Asynchronous design | Producers never wait for the email to be sent |

---

## 3. Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 17 |
| Framework | Spring Boot 3.3.1 |
| Messaging | Apache Kafka (`spring-kafka`) |
| Email | JavaMail (`com.sun.mail:javax.mail` 1.5.5) over Gmail SMTP |
| JSON | Jackson `ObjectMapper` |
| Utilities | Lombok, Spring Boot Configuration Processor |
| Testing | JUnit 5, Spring Boot Test, `spring-kafka-test` |
| Build | Maven (wrapper included) |

---

## 4. System Architecture

### 4.1 Where this service fits

```mermaid
flowchart LR
    subgraph Platform["E-Commerce Microservices"]
        UAS["User Authentication Service<br/>(producer)"]
        OTHER["Other services<br/>(can publish to the same topic)"]
        ES["Email Service<br/>(this repo, consumer)"]
    end

    KAFKA{{"Kafka<br/>topic: sendEmail<br/>localhost:9092"}}
    GMAIL["Gmail SMTP server<br/>smtp.gmail.com:587"]
    USER["Customer mailbox"]

    UAS -- "publish EmailDto JSON" --> KAFKA
    OTHER -. "publish" .-> KAFKA
    KAFKA -- "consume (group: emailService)" --> ES
    ES -- "SMTP + STARTTLS" --> GMAIL
    GMAIL --> USER
```

### 4.2 Internal layered architecture

```mermaid
flowchart TB
    subgraph Messaging["Messaging layer"]
        C["SendWelcomeEmailConsumer<br/>@KafkaListener"]
        OM["ObjectMapper"]
    end

    subgraph Service["Service layer"]
        IES{{"EmailService"}}
        GS["GmailServerEmailService<br/>(bean: GmailServerEmailService)"]
    end

    subgraph Util["Utility layer"]
        EU["EmailUtil<br/>builds and sends MimeMessage"]
    end

    DTO["EmailDto<br/>to, from, subject, body"]

    KT{{"Kafka topic sendEmail"}} --> C
    C --> OM
    OM --> DTO
    C --> IES
    IES -.-> GS
    GS --> EU
    EU --> SMTP["Gmail SMTP"]
```

### 4.3 Class diagram

```mermaid
classDiagram
    class SendWelcomeEmailConsumer {
        -EmailService emailService
        -ObjectMapper objectMapper
        +sendWelcomeEmail(String message) void
    }
    class EmailService {
        <<interface>>
        +sendEmail(fromEmail, toEmail, subject, body) void
    }
    class GmailServerEmailService {
        <<GmailServerEmailService>>
        +sendEmail(fromEmail, toEmail, subject, body) void
    }
    class EmailUtil {
        +sendEmail(Session, fromEmail, toEmail, subject, body)$ void
    }
    class EmailDto {
        -String to
        -String from
        -String subject
        -String body
    }

    SendWelcomeEmailConsumer --> EmailService
    SendWelcomeEmailConsumer ..> EmailDto : parses message into
    EmailService <|.. GmailServerEmailService
    GmailServerEmailService ..> EmailUtil : uses
```

### 4.4 Package responsibilities

| Package | Responsibility |
|---------|----------------|
| `consumers` | Kafka listener (`SendWelcomeEmailConsumer`) |
| `dtos` | `EmailDto`, the structure of the Kafka message |
| `services` | `EmailService` interface and `GmailServerEmailService` implementation |
| `utils` | `EmailUtil`, which builds the `MimeMessage` and sends it |

---

## 5. Project Structure

```text
EcommerceEmailService
├── pom.xml
├── mvnw / mvnw.cmd
└── src
    ├── main
    │   ├── java/com/ecommerce/ecommerceemailservice
    │   │   ├── EcommerceEmailServiceApplication.java
    │   │   ├── consumers
    │   │   │   └── SendWelcomeEmailConsumer.java
    │   │   ├── dtos
    │   │   │   └── EmailDto.java
    │   │   ├── services
    │   │   │   ├── EmailService.java
    │   │   │   └── GmailServerEmailService.java
    │   │   └── utils
    │   │       └── EmailUtil.java
    │   └── resources
    │       └── application.properties
    └── test/java/com/ecommerce/ecommerceemailservice
        └── EcommerceEmailServiceApplicationTests.java
```

---

## 6. Data Model

This service does **not use a database**. The only data structure is the message it receives.

### 6.1 `EmailDto`

```mermaid
classDiagram
    class EmailDto {
        -String to
        -String from
        -String subject
        -String body
    }
```

| Field | Type | Meaning |
|-------|------|---------|
| `to` | `String` | Recipient email address |
| `from` | `String` | Sender email address (also used as the reply-to address) |
| `subject` | `String` | Subject carried in the message |
| `body` | `String` | Body carried in the message |

### 6.2 Email message built by `EmailUtil`

| Part of the email | Value |
|-------------------|-------|
| `From` | `from` address with the display name `NoReply-JD` |
| `Reply-To` | the `from` address |
| `To` | the `to` address |
| `Subject` | Subject text (UTF-8) |
| `Body` | Body text (UTF-8) |
| `Sent date` | Current date and time |
| Headers | `Content-type: text/HTML; charset=UTF-8`, `format: flowed`, `Content-Transfer-Encoding: 8bit` |

`GmailServerEmailService` passes the fixed texts `Welcome to Ecommerce - Subject` and `Welcome to Ecommerce - Body` to `EmailUtil` as the subject and body of the welcome email.

---

## 7. API Reference (Messaging Contract)

The service exposes **no HTTP endpoints**. Its interface is the Kafka topic it listens to.

### 7.1 Listener summary

| Item | Value |
|------|-------|
| Topic | `sendEmail` |
| Consumer group | `emailService` |
| Broker | Spring Boot default (`localhost:9092`) |
| Message format | JSON string |
| Value type | `String` (parsed into `EmailDto` by the listener) |
| Listener method | `SendWelcomeEmailConsumer.sendWelcomeEmail(String message)` |

### 7.2 Message format

```json
{
  "to": "customer@example.com",
  "from": "no-reply@example.com",
  "subject": "Welcome",
  "body": "Welcome to Ecommerce"
}
```

### 7.3 Producer side

The User Authentication Service publishes this message to `sendEmail` when a user signs up. Any other producer that sends the same JSON structure to the same topic triggers the same email flow.

### 7.4 Publish a test message

With the Kafka console producer:

```bash
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic sendEmail
> {"to":"customer@example.com","from":"no-reply@example.com","subject":"Welcome","body":"Welcome to Ecommerce"}
```

---

## 8. Flow Diagrams

### 8.1 Welcome email sequence

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer (for example User Authentication Service)
    participant K as Kafka (topic sendEmail)
    participant C as SendWelcomeEmailConsumer
    participant OM as ObjectMapper
    participant G as GmailServerEmailService
    participant U as EmailUtil
    participant S as Gmail SMTP (smtp.gmail.com:587)
    actor R as Recipient

    P->>K: publish EmailDto JSON
    K->>C: deliver message (group emailService)
    C->>OM: readValue(message, EmailDto.class)
    OM-->>C: EmailDto
    C->>G: sendEmail(from, to, subject, body)
    G->>G: set SMTP properties (host, port 587, auth, STARTTLS)
    G->>G: create Session with Authenticator
    G->>U: sendEmail(session, from, to, welcome subject, welcome body)
    U->>U: build MimeMessage (headers, from, reply-to, subject, text, date, recipient)
    U->>S: Transport.send(message)
    S-->>R: deliver email
```

### 8.2 Consumer processing flowchart

```mermaid
flowchart TD
    A(["Message arrives on topic sendEmail"]) --> B["Read message as String"]
    B --> C["ObjectMapper.readValue to EmailDto"]
    C --> D{"JSON parsed?"}
    D -- No --> E1["Catch exception<br/>log error"]
    D -- Yes --> F["EmailService.sendEmail<br/>from, to, subject, body"]
    F --> G["Build SMTP session<br/>Gmail host, port 587, STARTTLS"]
    G --> H["EmailUtil builds MimeMessage"]
    H --> I{"Transport.send succeeds?"}
    I -- No --> E2["Catch exception<br/>print stack trace"]
    I -- Yes --> OK(["Print 'EMail Sent Successfully'"])
```

### 8.3 End-to-end: sign-up to welcome email

```mermaid
flowchart LR
    S1["1. User signs up<br/>User Authentication Service"] --> S2["2. Service publishes<br/>EmailDto to sendEmail"]
    S2 --> S3["3. Sign-up request<br/>continues without waiting"]
    S2 --> S4["4. Email Service consumes<br/>the message"]
    S4 --> S5["5. Email is sent through<br/>Gmail SMTP"]
    S5 --> S6["6. Customer receives<br/>the welcome email"]
```

### 8.4 SMTP session setup

```mermaid
flowchart TD
    A["GmailServerEmailService.sendEmail"] --> B["Properties<br/>mail.smtp.host = smtp.gmail.com"]
    B --> C["mail.smtp.port = 587"]
    C --> D["mail.smtp.auth = true"]
    D --> E["mail.smtp.starttls.enable = true"]
    E --> F["Authenticator returns<br/>PasswordAuthentication (Gmail login)"]
    F --> G["Session.getInstance(props, auth)"]
    G --> H["EmailUtil.sendEmail(session, ...)"]
```

---

## 9. Design Document

### 9.1 Goals

- Send customer emails without making the calling service wait for the SMTP server.
- Decouple producers from the email provider using Kafka as the integration point.
- Keep the provider replaceable behind the `EmailService` interface.

### 9.2 Scope of this version

- The service reacts to messages on the `sendEmail` topic; it has no REST API.
- It sends one kind of email, a welcome email, using the SMTP settings for Gmail.
- It keeps no database or message history.
- `GmailServerEmailService` is the only `EmailService` implementation.

### 9.3 Key design decisions

| # | Decision | Rationale | Trade-off |
|---|----------|-----------|-----------|
| 1 | **Event-driven design with Kafka** | The sign-up flow publishes an event and carries on, while emails are sent separately | Needs a running Kafka broker |
| 2 | **Separate microservice for email** | Email logic lives in one place and can scale on its own | One more service to run |
| 3 | **`EmailService` interface** | The mail provider can change without touching the consumer | One extra abstraction layer |
| 4 | **Named bean** (`GmailServerEmailService`) with `@Qualifier` | Explicit choice of implementation when several exist | Bean name is referenced as a string |
| 5 | **JSON string messages** | Simple, language-neutral format that any producer can send | Parsing happens inside the listener |
| 6 | **DTO for the message** (`EmailDto`) | A typed view of the message | The structure must match the producer's JSON |
| 7 | **Utility class for message building** (`EmailUtil`) | MIME message code is kept apart from the service class | Static helper method |
| 8 | **JavaMail over Gmail SMTP** | Simple way to send real emails during development | Depends on a Gmail account and its SMTP limits |
| 9 | **Fixed consumer group** (`emailService`) | Several instances share the topic's messages | Consumers in the same group split the partitions |

### 9.4 Messaging design

| Aspect | Detail |
|--------|--------|
| Pattern | Publish / subscribe through a Kafka topic |
| Topic | `sendEmail` |
| Consumer group | `emailService` |
| Delivery | Each message goes to one consumer instance within the group |
| Serialisation | Plain `String` values (Spring Boot's default `StringDeserializer`) |
| Broker address | Spring Boot default `localhost:9092`, since no `spring.kafka.*` property is set |

### 9.5 Extending the provider layer

```mermaid
flowchart LR
    C["SendWelcomeEmailConsumer"] --> I{{"EmailService<br/>sendEmail"}}
    I --> G["GmailServerEmailService<br/>(current)"]
    I --> X["Any further provider<br/>implements the same method"]
```

### 9.6 Non-functional considerations

| Concern | Current state |
|---------|---------------|
| Scalability | Several instances in the same consumer group share the topic |
| Availability | Depends on Kafka and the Gmail SMTP server being reachable |
| Latency | Email sending happens outside the producer's request |
| Observability | SLF4J error log in the consumer; console messages in the mail classes |
| Testability | Interface-based service; a context-load test (`EcommerceEmailServiceApplicationTests`) with `spring-kafka-test` on the classpath |

---

## 10. Configuration

`src/main/resources/application.properties`

| Property | Purpose | Value |
|----------|---------|-------|
| `spring.application.name` | Service name | `EcommerceEmailService` |

Everything else uses defaults or is set in code:

| Item | Where | Value |
|------|-------|-------|
| Kafka broker | Spring Boot default | `localhost:9092` |
| Topic | `@KafkaListener` in `SendWelcomeEmailConsumer` | `sendEmail` |
| Consumer group | `@KafkaListener` in `SendWelcomeEmailConsumer` | `emailService` |
| Message deserialisation | Spring Boot default | `String` |
| SMTP host | `GmailServerEmailService` | `smtp.gmail.com` |
| SMTP port | `GmailServerEmailService` | `587` |
| SMTP authentication | `GmailServerEmailService` | `true` |
| STARTTLS | `GmailServerEmailService` | `true` |
| SMTP login | `GmailServerEmailService` | Gmail account login set in the class |
| Sender display name | `EmailUtil` | `NoReply-JD` |
| HTTP port | Spring Boot default (web starter on the classpath) | `8080` |

---

## 11. Getting Started

### 11.1 Prerequisites

- Java 17+
- Maven 3.8+ (or the included `./mvnw`)
- Apache Kafka broker on `localhost:9092`
- A Gmail account whose login is set in `GmailServerEmailService` (Gmail's SMTP server needs a valid account; accounts with 2-step verification use an app password)
- The topic `sendEmail` (created automatically by the broker when auto-creation is on, or created manually)

### 11.2 Start Kafka

One way to run a local broker is Docker:

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
```

Create the topic if needed:

```bash
kafka-topics.sh --create --topic sendEmail --bootstrap-server localhost:9092
```

### 11.3 Build and run

```bash
# 1. Clone
git clone https://github.com/Manoj-RD-Singh/<repository-name>.git
cd <repository-name>

# 2. Run
./mvnw spring-boot:run

# or build a jar
./mvnw clean package
java -jar target/EcommerceEmailService-0.0.1-SNAPSHOT.jar
```

When the application starts, the listener joins the consumer group `emailService` and waits for messages.

---

## 12. Testing

### 12.1 Automated tests

| Test class | Style | What it covers |
|------------|-------|----------------|
| `EcommerceEmailServiceApplicationTests` | Context test (`@SpringBootTest`) | The application context loads |

```bash
./mvnw test
```

### 12.2 Manual test, option A: publish a message directly

1. Start Kafka and this service.
2. Publish the JSON message from section 7.4 to the `sendEmail` topic.
3. The console shows `TLSEmail Start`, `Message is ready` and `EMail Sent Successfully!!`.
4. The recipient mailbox receives the welcome email.

### 12.3 Manual test, option B: trigger it from the User Authentication Service

1. Start Kafka, the User Authentication Service and this service.
2. Call `POST /auth/signUp` on the User Authentication Service with a new email and password.
3. The sign-up service publishes the event, this service consumes it and sends the welcome email.

### 12.4 Test flow

```mermaid
flowchart LR
    T1["Start Kafka"] --> T2["Start Email Service"]
    T2 --> T3["Publish message to sendEmail<br/>(console producer or sign-up API)"]
    T3 --> T4["Listener receives the message"]
    T4 --> T5["Console shows 'EMail Sent Successfully'"]
    T5 --> T6["Check the recipient mailbox"]
```

---

## 13. Author

**Manoj Singh** · [GitHub: Manoj-RD-Singh](https://github.com/Manoj-RD-Singh)

Part of the *E-Commerce Clone* microservices project. Works together with the **User Authentication Service**, which publishes the sign-up event.
