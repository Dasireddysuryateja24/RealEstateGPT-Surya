# Live Data Provider Guide

## Location and map data

- OpenStreetMap Nominatim: free geocoding for city, locality, address, landmark, and country searches. Public usage limits apply.
- OpenStreetMap/Nominatim: used for place data and map search. Attribution must remain visible in the UI.
- Nominatim/Leaflet: suitable for mapping and nearby place discovery, but not licensed property inventory.

## Property inventory

No live property inventory provider is configured in the public deployment. The app must not invent listings or prices.

A licensed provider should supply active listings, source URLs, photos, amenities, prices/rents, updated timestamps, and price history. Configure server-only provider credentials in Vercel, never in frontend code.

Typical provider classes:
- Enterprise property portals or licensed MLS feeds: paid, require contracts and often rate limits.
- RapidAPI property-search marketplaces: usually paid or usage-limited; API terms and listing rights must be reviewed.
- Government/open housing datasets: often free, but listings and update frequency vary by country.
- MongoDB + an authorized XML/JSON/CSV provider: free database infrastructure may be available, but the source data must be licensed or public.

## Required environment variables

- MONGODB_URI: managed MongoDB connection string.
- MONGODB_DATABASE: database name.
- SECRET_KEY: required outside local development.
- CRON_SECRET: required outside local development.
- GROQ_API_KEY, GEMINI_API_KEY, or OPENAI_API_KEY: optional AI provider credentials.
- TAVILY_API_KEY or BRAVE_SEARCH_API_KEY: optional authorized web discovery providers.
- LOCATION_PROVIDER=osm: free OpenStreetMap fallback.
- GEOAPIFY_API_KEY: optional paid/limited geocoding and places provider.

## Current public behavior

- Place geocoding: live through OpenStreetMap/Nominatim.
- Nearby facilities: live through bounded Nominatim searches.
- Property search: returns no data until a licensed inventory source is configured.
- Prices and listing details: never fabricated.
- AI assistant: answers public guidance without pretending live listings exist.
