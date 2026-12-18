# Culinarium project reference

Product, stack, and domain context for Culinarium.
General agent rules live in [AGENTS.md](../AGENTS.md).

## What it is
A personal cooking app, inspired by Pestle (feature parity is fine).
It is also a learning and resume project, so choices should be realistic and industry-normal, not flashy.

Features:
- **Recipe import from URLs** (and later pasted text or captions)
- **Pantry**: ingredients on hand, added manually, by barcode, or by receipt photo
- **"What can I make?"**: recipes ranked by how much of them the pantry covers
- **Shopping list**: planned recipes minus pantry
- **Nutrition / macros** per recipe and serving
- **Beli-style ranking**: pairwise "which did you like more?" within broad categories

MVP loop: URL import → pantry → "what can I make" → shopping list → ranking.

Out of scope: AI-generated recipes or chatbots, retailer purchase-history sync (no public API exists), paid data APIs.

## Project agreements
- **Alex leads technical direction.**
  Ask before significant choices: frameworks or libraries with lock-in, LLM/API providers, paid services, hosting, hard-to-undo data model changes.
  Small modeling and naming choices don't need sign-off.
- **Design for current needs.**
  Small user base.
  No microservices, Kafka, Redis, or Elasticsearch unless a real need shows up.
- **Budget: free if possible, max ~$5/month total.**
  Never add a paid API (e.g. Edamam) without asking.
- **LLMs only where they genuinely help** (messy input in, structured data out).
  Core logic is plain, testable code.
- **Don't jump ahead.**
  Build the feature asked for, and list follow-ups instead of building them.

## Stack
- **Client:** Expo (React Native + TypeScript).
  One codebase for iOS, Android, and web/PWA.
  Camera for barcode and receipt scans.
- **API:** Spring Boot (Java), JPA/Hibernate.
  Modular monolith: each module (recipes, pantry, shopping, nutrition, ranking) has controller / service / repository layers.
  Modules call each other through services, never each other's repositories.
- **DB:** PostgreSQL.
  Full-text search now, pgvector later for embeddings.
- **Images:** blob storage, not the DB.
- **External calls are server-side only** (keeps keys off devices): Open Food Facts, USDA FoodData Central, LLM provider.
- **Hosting:** not decided yet.

## Repo layout (proposed)
```
AGENTS.md          general agent instructions
CLAUDE.md          imports AGENTS.md for Claude Code
docs/project.md    this file
app/               Expo client
api/               Spring Boot service
```

## Domain workflows and heuristics
These describe intended behavior.
Where marked *proposed*, confirm with Alex before treating it as final.

### Ingredients (the core data model)
Everything (pantry matching, shopping list, nutrition) depends on normalizing an ingredient line like "2 heaping cups chopped onion, divided" into `{quantity, unit, ingredient, preparation, note}`.
The `ingredient` is linked to a canonical ingredient record.
Keep the raw line too.
Canonical ingredients map once to a USDA FDC entry and are cached.

### Recipe import
1. Fetch the page server-side and parse schema.org `Recipe` JSON-LD (most recipe sites embed it).
2. If it is missing or incomplete, fall back to an LLM extraction with a JSON schema (later).
3. Parse ingredient lines into structured ingredients (library or LLM), and keep the raw text.
4. Save the source URL.
   Never scrape behind logins.

### "What can I make?"
Plain SQL set matching, no LLM.
For each recipe, count required ingredients present in the pantry.
Sort by coverage: fully makeable first, then fewest missing.
*Proposed:* treat staples (salt, pepper, water, oil) as always available.

### Shopping list
Sum ingredients across planned recipes, subtract the pantry, and merge same-ingredient quantities after unit conversion.
If units can't be converted (e.g. "1 clove" vs "50 g"), list both rather than guess.

### Nutrition
Macros = Σ (quantity converted to grams × USDA nutrients per 100 g), divided by servings.
Unknown weights (e.g. "1 onion") use a per-ingredient typical-weight table.
Show an "approximate" flag when anything was estimated.

### Pantry entry
- **Barcode:** look up in Open Food Facts and map the product to a canonical ingredient.
- **Receipt photo:** a vision LLM turns "GV WHL MLK 1GL" lines into structured items, and the user confirms before saving (later).
- The pantry tracks presence first.
  Quantities are optional.

### Ranking (Beli-style)
Decided: rank only within broad categories (e.g. mains/food, baked goods & pastries, drinks), never per dish.
*Proposed mechanics:*
1. After cooking, the user puts the recipe in a bucket: liked / fine / didn't like.
2. Insert it into that bucket's ordered list with a binary search of pairwise questions ("Which did you like more?"), so about log₂(n) comparisons.
3. Display a 0-10 score from position.
   Each bucket maps to a score band (e.g. liked 6.7-10, fine 3.4-6.6, didn't like 0-3.3), spread evenly by rank.

Ranking is per user.
Plain code, no LLM.

### LLM use (later, not MVP core)
Only for receipt scanning, recipe-import fallback, ingredient-line parsing, and substitutions (cached, framed as suggestions).
Put the provider behind an interface (e.g. `LlmClient`) so switching is one class.
Use structured JSON output and cache results.
No fine-tuning or RAG for MVP.

## Open questions
- **LLM provider:** not chosen.
  Recommendation so far: Gemini free tier first, Claude Haiku as a paid fallback, Ollama locally for dev.
- **Hosting** for the API, database, and blob storage.
- **Later ideas:** on-device models, embeddings search, distilling a small model from logged LLM calls.

## Commands
No code yet.
Add build, test, and run commands here once `app/` and `api/` are scaffolded.

## References
- Market research: https://claude.ai/artifact/B1YKzK8MFARgzDNnkp13eZ
- LLM research: https://claude.ai/artifact/3PrpSTEV6GpH72wwCDJeZM
