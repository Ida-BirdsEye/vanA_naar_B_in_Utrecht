# Utrecht Logistiek Check

Standalone prototype uit de DMI Hackathon Slimme Logistiek (2–3 juli 2026), Challenge #1: Van A naar B in Utrecht.

Een wizard-webapp die bezorgers en ondernemers in 2 minuten vertelt wat de nieuwe Utrechtse logistiekregels voor hen betekenen, wanneer het hen raakt, en wat hun alternatieven zijn.

## Lokaal draaien

```
npm install
npm start
```

Open http://localhost:3000

## Deploy op Railway

1. Push deze map als eigen repository naar GitHub
2. Railway → New Project → Deploy from GitHub repo
3. Railway detecteert Node.js automatisch en draait `npm start` — geen verdere configuratie nodig

## Data

Alle data staat in `data/` als statische bestanden (regellogica, wijken, emissiezones, gewichtszones, laad/losplekken). Vervangen van een bestand door echte brondata vergt geen codewijziging — de property-namen zijn gelijk gehouden aan de echte bronnen.
