# FLOW — centrale beeldbank

Websiteproject: `flow-in-motion` (Vercel).

## Centrale bronnen

- Register: [`beeldbank/register.json`](beeldbank/register.json), branch `main`.
- Media: Vercel Blob, `flow-beeldbank`, store-ID `store_cPAYKZQCn56BQPrK`.
- De koppeling aan het websiteproject is bevestigd via de projectconfiguratie. De opslagdetails en uploadrechten zijn nog niet geverifieerd. De oudere bestanden zijn nog niet naar Blob gekopieerd.

## Werkwijze voor iedere nieuwe chat

1. Lees het huidige register in GitHub. Werk altijd op de meest recente versie.
2. Analyseer de geüploade video's en selecteer alleen sterke fragmenten en stills. Noteer bronbestand, klant, functie, sector, resolutie, begin-/eindtijd of exacte frametijd, beeldkwaliteit, gebruiksrechten, en geschiktheid voor homepage-videocards.
3. Beoordeel de totale mix van bestaande en nieuwe assets: functies, sectoren, leeftijden, mensen en werkomgevingen. Registreer uitsluitend waarneembare kenmerken; verzin geen metadata.
4. Bewaar geselecteerde publiceerbare media in Blob, gebruik stabiele unieke namen (bijvoorbeeld `clips/<asset_id>.mp4` en `stills/<asset_id>.webp`), geen overschrijvingen. Verifieer upload en URL; voeg pas daarna een Blob-URL toe. Gebruik geen publieke opslag voor materiaal waarvan de gebruiksrechten niet zijn bevestigd. Geen secrets in GitHub.
5. Voeg records aan het register toe met unieke asset-ID en SHA-256 van het bestand waar mogelijk. Bewaar oude referenties en onbekende velden als `null`; controleer duplicaten en conflicten. Bij gelijktijdige wijzigingen eerst het register opnieuw ophalen en samenvoegen, niet overschrijven.
6. Rapporteer per batch geselecteerde assets en aanbevolen videocards-mix. Geen wijzigingen aan de live website zonder afzonderlijke opdracht.

## Legacy

De 19 bronreferenties uit de productie-deployment zijn opgenomen. De eerdere inventarisatie van 111 items is als historisch gerapporteerde samenvatting opgenomen en moet nog op bestandsniveau worden gecontroleerd. De aantallen mogen niet bij elkaar worden opgeteld.
