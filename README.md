# FLOW — centrale beeldbank

Websiteproject: `flow-in-motion` (Vercel).

## Centrale bronnen

- Register: [`beeldbank/register.json`](beeldbank/register.json), branch `main`.
- Media: Vercel Blob, `flow-beeldbank`, store-ID `store_cPAYKZQCn56BQPrK`.
- De koppeling aan het websiteproject is bevestigd. De upload naar Vercel Blob is in de praktijk geverifieerd: 40 bestaande mediabestanden zijn gekopieerd en opgenomen in het register, inclusief Blob-URL en SHA-256. De live website is niet aangepast.

## Werkwijze voor iedere nieuwe chat

**Gebruiksrechten nieuwe batches:** de eigenaar van FLOW heeft op 4 december 2026 expliciet bevestigd dat de gebruiksrechten voor publicatie op de FLOW-website zijn geregeld voor alle videobatches die hij voor deze beeldbank uploadt. Registreer voor geselecteerde afgeleiden uit deze batches `rights_status: user_confirmed_for_flow_website`. Deze bevestiging geldt niet automatisch voor de historische collectie of gebruik buiten de FLOW-website.

1. Lees het huidige register in GitHub. Werk altijd op de meest recente versie.
2. Analyseer de geüploade video's en selecteer alleen sterke fragmenten en stills. Noteer bronbestand, klant, functie, sector, resolutie, begin-/eindtijd of exacte frametijd, beeldkwaliteit, gebruiksrechten, en geschiktheid voor homepage-videocards.
3. Beoordeel de totale mix van bestaande en nieuwe assets: functies, sectoren, leeftijden, mensen en werkomgevingen. Registreer uitsluitend waarneembare kenmerken; verzin geen metadata.
4. Bewaar geselecteerde publiceerbare media in Blob, gebruik stabiele unieke namen (bijvoorbeeld `clips/<asset_id>.mp4` en `stills/<asset_id>.webp`), geen overschrijvingen. Verifieer upload en URL; voeg pas daarna een Blob-URL toe. Gebruik geen publieke opslag voor materiaal waarvan de gebruiksrechten niet zijn bevestigd. Geen secrets in GitHub.
5. Voeg records aan het register toe met unieke asset-ID en SHA-256 van het bestand waar mogelijk. Bewaar oude referenties en onbekende velden als `null`; controleer duplicaten en conflicten. Bij gelijktijdige wijzigingen eerst het register opnieuw ophalen en samenvoegen, niet overschrijven.
6. Rapporteer per batch geselecteerde assets en aanbevolen videocards-mix. Geen wijzigingen aan de live website zonder afzonderlijke opdracht.

## Legacy

De 40 lokaal beschikbare mediabestanden uit de geraadpleegde productie-deployments zijn gemigreerd. De eerdere inventarisatie van 111 items is uitsluitend als historische samenvatting bekend. De individuele bronnen daarvan zijn niet volledig teruggevonden en de volledige oude beeldbank kan daarom nog niet als gemigreerd worden beschouwd. De aantallen mogen niet bij elkaar worden opgeteld.

## ZIP-importtool

- Afzonderlijk Vercel-project: `flow-beeldbank-import` — https://flow-beeldbank-import.vercel.app (Vercel Authentication ingeschakeld).
- Broncode: `uploader/deployment-source.json`. De productiewebsite wordt niet aangepast.
- Eenmalige configuratie in Vercel: verbind **de bestaande** Blob-store `flow-beeldbank` met het importproject (production); stel `GITHUB_REGISTER_TOKEN` in met een fine-grained GitHub-token, beperkt tot deze repository met Contents read/write; stel `IMPORT_PASSWORD` in (niet leeg; een sterk wachtwoord blijft aanbevolen). Secrets alleen in Vercel Settings, nooit in GitHub, ZIP of chats. Redeploy na configuratie.
- ZIP-formaat: `batch-metadata.json` met `assets`-array en bijbehorende media op hetzelfde pad. Elk record bevat o.a. `asset_id`, `filename`, `media_type`, `sha256`, `bytes` en `rights_status: user_confirmed_for_flow_website`. De ZIP mag maximaal 100 MB bevatten; elk bestand maximaal 3 MiB. Meerdere ZIP's per import mogelijk.
- De tool controleert bestandstype, SHA-256, grootte en de juiste Blob-store, gebruikt hash-gebaseerde paden zonder overschrijven, downloadt en verifieert de inhoud en voegt records toe met een herlezing en SHA-conflictcontrole. Mislukte imports kunnen veilig opnieuw worden aangeboden. De leescontrole alleen bewijst nog geen GitHub-schrijfrechten; de eerste batch is de end-to-end-test.
- Zolang de configuratie ontbreekt is de import geblokkeerd. Deployment is READY, maar de volledige upload en registratie zijn nog niet getest.
