# Decisions log

Newest first. Add an entry when something is decided, in chat or in a coding session. Project context lives in [AGENTS.md](../AGENTS.md).

## Decided
- **2026-12-18: Stack.** Expo (React Native, also web/PWA) + Spring Boot API + PostgreSQL. Chosen on fit and industry norms, not to force in AWS/Docker for learning's sake.
- **2026-12-18: Architecture.** Modular monolith (controller/service/repository). No microservices, Kafka, Redis, or Elasticsearch for MVP. Postgres full-text now, pgvector later. Blob storage for images.
- **2026-12-18: Build core first, LLM later** as a pluggable server-side service.
- **2026-12-18: Recipe import.** schema.org JSON-LD first, LLM fallback.
- **2026-12-18: Data sources.** Open Food Facts (barcodes) + USDA FoodData Central (nutrition). No paid APIs like Edamam.
- **2026-12-18: Budget.** Free if possible, max ~$5/month total.
- **2026-12-18: AI use.** LLMs only where they genuinely help; no gimmicks.
- **2026-12-17: Ranking.** Pairwise ranking within broad categories (mains/food, baked goods & pastries, drinks), not per dish.

## Open
- **LLM provider.** Recommendation: Gemini free tier first (supports images, $0; free-tier prompts may be used by Google), Claude Haiku 5.5 as a paid fallback (well under $1/month), Ollama locally for dev. Awaiting Alex's pick.
- **Hosting** for the API, database, and blob storage.
- **Later ideas:** on-device models, embeddings search, distilling a small model from logged LLM calls.
