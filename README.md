# MicroserviceSpringCloud

This codebase demonstrates a Spring Boot microservices architecture with four main services:

## Services

### 1. Currency Exchange Service
- Provides currency exchange rates between different currencies.
- Exposes REST endpoints via `CurrencyExchangeController`.
- Stores exchange data using `CurrencyExchangeRepository`.

### 2. Currency Conversion Service
- Converts amounts between currencies using exchange rates from the Currency Exchange Service.
- Exposes REST endpoints via `CurrencyConversionController`.
- Uses `CurrencyConversion` bean for conversion logic.

### 3. Limits Service
- Provides configuration limits (e.g., minimum and maximum values) for other services.
- Exposes REST endpoints via `LimitsController`.
- Uses `Limits` bean for limit values.

### 4. Spring Cloud Config Server
- Centralized configuration server for all microservices.
- Uses `@EnableConfigServer` to serve configuration properties to other services.

## Structure
- Each service is a standalone Spring Boot application with its own `pom.xml`.
- Communication between services is typically via REST APIs.

## Usage
- Start each service independently.
- Services can be extended or integrated with additional Spring Cloud features (e.g., Eureka, Feign).

---
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
