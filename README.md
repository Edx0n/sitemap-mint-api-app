# Sitemap Mint API

![badge0](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![badge1](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white)
![badge2](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
A lightweight, in-memory API service for managing and generating XML sitemaps programmatically.

## Features
- Manage URL entries (Create, Read, Delete).
- Generate valid XML sitemaps dynamically.
- In-memory data persistence.

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
1. Clone the repository.
2. Run `./mvnw spring-boot:run`.
3. Access the API at `http://localhost:8080/api/sitemap`.

## API Reference
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | /api/sitemap | List all entries |
| POST | /api/sitemap | Create new entry |
| DELETE | /api/sitemap/{id} | Remove entry |
| GET | /api/sitemap/xml | Export to XML |

## Project Structure
- src/main/java/dev/edx0n/sitemapmintapi/...

## Available Scripts
- `./mvnw spring-boot:run` to start the server.

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)