Welcome to the digital-wallet wiki!

# Smart Wallet System – Documentation

## Overview

The **Smart Wallet System** is a digital wallet application built using **Spring Boot** and a **microservices architecture**. It provides payment, wallet, reporting, and notification services, orchestrated via **Eureka Server** for service discovery and **Apache Kafka** for asynchronous, decoupled communication.
An **API Gateway** routes requests, while **Cloud Config** ensures centralized configuration management.

---

## Architecture Components

### Core Microservices

1. **Wallet Service**

   * Manages wallet accounts and balances.
   * Supports credit, debit, and balance inquiry.
   * Publishes events to Kafka for downstream services.

2. **Payment Service**

   * Handles transactions between users.
   * Validates wallet balances and triggers fund transfers.
   * Sends transaction events to Kafka.

3. **Notification Service**

   * Listens to Kafka events (payment success/failure, wallet updates).
   * Sends SMS/Email/Push notifications to users.

4. **Report Service**

   * Consumes transaction and wallet events.
   * Generates financial and usage reports.
   * Provides reporting APIs for analytics dashboards.

---

### Supporting Services

1. **User Service**

   * Manages user registration, authentication, and profiles.
   * Provides user data to wallet and payment services.

2. **Currency Conversion Service**

   * Provides exchange rates for cross-currency payments.
   * Ensures transactions across different currencies are handled seamlessly.

---

### Infrastructure Services

1. **Eureka Server**

   * Service registry for discovery of all microservices.
   * Enables load balancing and failover.

2. **API Gateway**

   * Single entry point for all client requests.
   * Routes requests to appropriate microservices.
   * Provides rate limiting, security, and request logging.

3. **Cloud Config Server**

   * Centralized configuration management.
   * Provides environment-specific configs to all microservices.

4. **Kafka Messaging System**

   * Ensures asynchronous and decoupled communication.
   * Topics:

     * `payment-events`
     * `wallet-events`
     * `notification-events`
     * `report-events`

5. **Documentation Service**

   * Hosts API documentation (Swagger / OpenAPI).
   * Provides developer reference for all exposed endpoints.

---

## Event Flow

1. **User initiates a payment** → API Gateway → Payment Service.
2. **Payment Service validates & processes** transaction → updates Wallet Service.
3. **Wallet Service publishes wallet update events** → Kafka topics.
4. **Notification Service listens & sends alerts** → user receives SMS/Email.
5. **Report Service consumes events** → updates analytics and reports.

---

## Tech Stack

* **Backend:** Spring Boot, Spring Cloud, Spring Data JPA
* **Service Discovery:** Eureka
* **Messaging:** Apache Kafka
* **Database:** MySQL / PostgreSQL
* **Configuration:** Spring Cloud Config
* **API Gateway:** Spring Cloud Gateway
* **Build/CI/CD:** Maven, Jenkins, Docker, Kubernetes
