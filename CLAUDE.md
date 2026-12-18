# Culinarium

Personal pantry + recipe app: import recipes, track what's in the pantry, see what you can make, build a shopping list, track macros, and rank recipes Beli-style.

Read these before starting a feature:
- [docs/product.md](docs/product.md): what we're building and the MVP loop
- [docs/architecture.md](docs/architecture.md): stack and how the pieces fit
- [docs/decisions.md](docs/decisions.md): decisions made so far, and what's still open

## Working agreements
- **Alex leads technical direction.** Ask before significant choices: new frameworks or libraries with lock-in, LLM/API providers, paid services, hosting, data model changes that are hard to undo. Small modeling and naming choices don't need sign-off.
- **Speed over perfect code.** Ship working features; refactor when it hurts.
- **Design for current needs.** Small user base. No microservices, Kafka, Redis, or Elasticsearch unless a real need shows up.
- **Budget: free if possible, max ~$5/month total.** Never add a paid API (e.g. Edamam) without asking.
- **LLMs only where they genuinely help** (messy input in, structured data out). No "AI-powered" gimmicks. Core logic is plain, testable code.
- **Don't jump ahead.** Build the feature asked for; note follow-ups instead of building them.
- Planning and decisions happen in the Culinarium project chat on claude.ai. When a decision is made in a coding session, add it to `docs/decisions.md`.

## Stack (summary)
- Client: Expo (React Native + TypeScript), targets iOS/Android and web/PWA
- API: Spring Boot (Java), modular monolith: controller / service / repository per module
- DB: PostgreSQL (full-text search now, pgvector later)
- LLM: server-side only, behind a provider interface, added after core features

## Commands
No code yet. Add build, test, and run commands here once the projects are scaffolded.
