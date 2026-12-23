# Citronix

REST API for managing a lemon farm: farms, fields, trees, harvests and sales. I built it alone in November 2024 as a YouCode project.

> **Project status:** school project, finished, not deployed. It has no user accounts and stores its data in memory.

## Features

| Resource | Endpoints |
| --- | --- |
| Farms | `/api/farms`: list, read, create, update, delete, and search with several criteria (`/search`) |
| Fields | `/api/fields`: list, read, create, update, delete |
| Trees | `/api/trees`: list, read, create, update, delete |
| Harvests | `/api/harvests`: list, read, create, update, delete |
| Harvest details | `/api/harvestDetails`: list, read |
| Sales | `/api/sales`: list, read, create, update, delete |

### Business rules

The API refuses a request that breaks one of these rules:

- The fields of a farm cannot cover more than the farm, and one field cannot take more than half of it.
- A field holds at most 100 trees per hectare.
- Trees can only be planted from March to May.
- A field has one harvest per season.
- A harvest cannot be sold twice.

The yield of a tree depends on its age: 2.5 per season when it is young, 12 from 3 years, 20 after 10 years, and nothing after 20 years.

## Architecture

A layered Spring Boot application: controllers, services, repositories and entities. DTOs separate the API from the database, MapStruct converts between them, and one handler formats the errors.

UML: [class diagram](<UML/class diagram.pdf>)

## Tech stack

Java 8, Spring Boot 2.7, Spring Data JPA, H2, MapStruct, Lombok, Swagger, JUnit and Mockito.

## Getting started

You need Java 8 or later and Maven.

```bash
git clone https://github.com/Benfill/Citronix.git
cd Citronix
mvn spring-boot:run
```

The API listens on <http://localhost:8080>. Swagger UI is at <http://localhost:8080/swagger-ui/index.html>.

There is no database to install: the application uses H2 in memory, so the data is lost when it stops. The PostgreSQL driver is included, but no PostgreSQL configuration is provided.

Example:

```bash
curl -X POST http://localhost:8080/api/farms \
  -H "Content-Type: application/json" \
  -d '{"name":"Ferme Atlas","location":"Meknes","totalArea":10,"establishmentDate":"2020-03-01"}'
```

## Tests

```bash
mvn test
```

The project has 5 tests: 4 unit tests and 1 startup test. All passed on 23 December 2026.

## Known limits

- No authentication.
- Some read endpoints, such as `GET /api/fields`, answer with the status 302 instead of 200.

## Author

[Anass Benfillous](https://github.com/Benfill)
