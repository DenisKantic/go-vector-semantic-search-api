# Semantic Vector Search

A backend-focused semantic search engine built with Go, PostgreSQL, and pgvector.

The project explores how to build a semantic search system that understands the meaning behind text rather than relying exclusively on exact keyword matching.

## Overview

Traditional search systems primarily match words and phrases. Semantic search uses embedding models to transform text into numerical vectors that represent semantic meaning.

This project generates embeddings locally and stores them in PostgreSQL using pgvector. When a user submits a search query, the system generates a query embedding and finds the most semantically similar records.

The initial implementation focuses on searching animal adoption listings.

## Architecture

**Architecture style:** Modular Monolith  
**Application pattern:** Layered Architecture with Clean Architecture principles.

The application runs as one Go service, with responsibilities separated into independent layers.

### Main components

- **Go + Gin:** HTTP API and request handling.
- **PostgreSQL:** Persistent data storage.
- **pgvector:** Vector storage and similarity search.
- **Embedding model:** Local text-to-vector generation.
- **pgx:** PostgreSQL driver.
- **Docker Compose:** Local database environment.
- **golang-migrate:** Database schema migrations.

All components run locally during the initial development phase. No cloud infrastructure or external embedding API is required.

## How It Works

### 1. Indexing

1. An animal listing is submitted.
2. The Go application sends its description to the local embedding model.
3. The model generates a numerical embedding.
4. PostgreSQL stores the animal information and its embedding.

### 2. Semantic Search

1. A user submits a natural-language search query.
2. Go sends the query to the embedding model.
3. The model generates a query embedding.
4. Go passes the vector to PostgreSQL.
5. pgvector calculates vector similarity using cosine distance.
6. The API returns the most relevant results.

## Project Structure

```text
semantic-search/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── config/
│   ├── domain/
│   ├── handler/
│   ├── service/
│   ├── repository/
│   ├── embedding/
│   ├── database/
│   └── router/
├── migrations/
├── tests/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── Dockerfile
├── go.mod
├── go.sum
└── README.md
```

## Initial API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/api/v1/animals` | List animals |
| GET | `/api/v1/animals/:id` | Retrieve an animal |
| GET | `/api/v1/search?q=` | Semantic search |

## Development Roadmap

### Milestone 1 — Project Foundation
- Initialize Go project.
- Configure application structure.
- Configure environment variables.
- Start PostgreSQL with Docker Compose.
- Establish database connectivity.

### Milestone 2 — Database
- Enable pgvector.
- Create database migrations.
- Define the animal domain model.
- Implement repository operations.

### Milestone 3 — Embedding Integration
- Configure a local embedding model.
- Implement an embedding provider interface.
- Generate embeddings from animal descriptions.
- Store embeddings in PostgreSQL.

### Milestone 4 — Semantic Search
- Generate embeddings for search queries.
- Implement cosine similarity search.
- Return the top 5 matching animals.
- Verify search behavior with sample data.

### Milestone 5 — Testing and Evaluation
- Add unit and integration tests.
- Test different natural-language queries.
- Compare expected results against actual results.
- Document limitations and performance.

## Initial Scope

The first version intentionally avoids unnecessary complexity.

Included:
- Local development environment.
- Go REST API.
- PostgreSQL and pgvector.
- Local embedding inference.
- Animal listing data.
- Semantic similarity search.

Deferred:
- Frontend application.
- Authentication and authorization.
- Redis and caching.
- Message queues and asynchronous processing.
- Microservices.
- Kubernetes and cloud deployment.
- Hybrid keyword and vector search.

## Project Goals

The primary goal is to develop practical backend engineering experience in:

- Go application architecture.
- PostgreSQL and database design.
- Vector databases and similarity search.
- Embedding model integration.
- REST API development.
- Testing and software delivery.

This project is designed as a practical exploration of semantic search architecture, not as a production-ready search platform.
