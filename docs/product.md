# Product overview

Culinarium is a personal cooking app, inspired by Pestle (feature parity is fine). It's also a learning and resume project, so the stack and features are chosen to be realistic, not flashy.

## Core features
- **Recipe import from URLs.** Parse the schema.org Recipe JSON-LD most sites embed; LLM fallback for sites without it or pasted text/captions.
- **Pantry.** Track ingredients on hand. Entry by manual add, barcode scan (Open Food Facts), and receipt photo scan (vision LLM).
- **"What can I make?"** Find recipes by ingredients in the pantry (set matching in SQL, not an LLM).
- **Shopping list.** Ingredients of planned recipes minus what's in the pantry, with units merged.
- **Nutrition / macros.** Per recipe, computed from USDA FoodData Central data.
- **Recipe ranking (Beli-style).** Pairwise "which did you like more?" comparisons produce a ranking. Ranking is within broad categories (e.g. mains/food, baked goods & pastries, drinks), not per dish.

## MVP loop
URL import → pantry → "what can I make" → shopping list → ranking.

## Out of scope
- AI-generated recipes or a recipe chatbot
- Retailer purchase-history sync (no such public API exists; Kroger's API is products/cart only)
- Paid data APIs

## Free data sources
- USDA FoodData Central: nutrition
- Open Food Facts: barcode lookup
- TheMealDB: seed recipes for development

Market research: https://claude.ai/artifact/B1YKzK8MFARgzDNnkp13eZ
