# Stack and architecture

## Shape
```
Expo app (iOS / Android / web)
        │  HTTPS / JSON
Spring Boot API  (modular monolith)
        │
PostgreSQL  (+ pgvector later)      Blob storage (images)
        │
External: Open Food Facts, USDA FDC, LLM provider (server-side only)
```

## Client: Expo
React Native + TypeScript. One codebase for iOS, Android, and web/PWA. Camera for barcode and receipt scanning.

## API: Spring Boot
- Modular monolith. Each feature module (e.g. recipes, pantry, shopping, nutrition, ranking) has its own controller / service / repository layers. Modules talk through service interfaces, not each other's repositories.
- JPA/Hibernate on Postgres.
- All third-party and LLM calls happen here, never from the client (keeps keys off devices).

## Database: PostgreSQL
- Postgres full-text search for recipe search.
- pgvector later for embeddings (fuzzy search, matching ingredients to USDA entries).
- Images go in blob storage, not the DB.

## Where LLMs fit (later, not MVP core)
Rule: LLMs at the edges where messy human input enters; plain code for core logic.

| Use LLM | Plain code |
|---|---|
| Receipt scanning (vision) | "What can I make" (SQL) |
| Recipe import fallback (no JSON-LD) | Shopping list |
| Ingredient-line parsing ("2 heaping cups chopped onion") | Ranking math (Elo / Bradley-Terry) |
| Substitutions (cached, framed as suggestions) | Nutrition math, barcode lookup |

- Hide the provider behind an interface (e.g. `LlmClient`) so switching is one class.
- Use structured output (JSON schema). Cache results (e.g. per ingredient).
- No fine-tuning or RAG for MVP.

LLM research: https://claude.ai/artifact/3PrpSTEV6GpH72wwCDJeZM

## Not using (for now)
Microservices, Kafka, Redis, Elasticsearch, self-hosted GPU models.
