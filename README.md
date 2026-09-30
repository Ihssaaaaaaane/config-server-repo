# Microservices Configuration

Shared `.properties` files for a microservices configuration exercise. This repository contains configuration data rather than a runnable application or Config Server implementation.

## Configuration files

| File | Current contents |
| --- | --- |
| `microservice-produits.properties` | JPA SQL logging, H2 console, SQL script encoding, and the custom `mes-configs.limitDeProduits=3` setting |
| `microservice-commandes.properties` | Placeholder |
| `microservice-paiement.properties` | Placeholder |
| `microservice-clientui.properties` | Placeholder |
| `eureka-server.properties` | Placeholder |
| `zuul-server.properties` | Placeholder |

## Usage

A separately configured Spring Cloud Config Server can use this Git repository as its configuration source. Its clients must use application names matching the relevant file names, such as `microservice-produits`.

The server, service applications, and startup instructions are not included here. Configure those in their respective application repositories before attempting to load these properties.

Keep environment-specific credentials outside this repository. The current product-service settings enable development diagnostics, including the H2 console.
