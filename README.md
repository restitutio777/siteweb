# siteweb

Leere Installation des Redaktionssystems [Strapi 5](https://docs.strapi.io), angelegt als möglicher Unterbau für eine
Website. **Es gibt noch keine Inhaltstypen, keine Inhalte, keine Website und kein Deployment.** Wofür das Projekt gedacht
ist, steht noch nicht fest.

## Starten

Voraussetzung: Node 20 bis 24.

```bash
npm ci
cp .env.example .env      # danach jeden Wert "tobemodified" durch einen eigenen Zufallswert ersetzen
npm run develop           # http://localhost:1337/admin
```

Ein Zufallswert je Zeile: `openssl rand -base64 32`. Die `.env` kommt nicht ins Git.
Ohne weitere Angaben liegt die Datenbank als SQLite-Datei in `.tmp/data.db`, ebenfalls nicht im Git.

## Bevor daraus etwas wird

- **Entscheiden, ob es Strapi braucht.** Strapi ist ein eigener Server mit Datenbank und läuft nicht auf Vercel. Die anderen
  Projekte kommen ohne aus: mit dem Editor aus `businessfotograf` oder mit Sanity.
- Wenn ja: Inhaltstypen anlegen, Postgres statt SQLite, Hosting (Strapi Cloud oder eigener Server), Speicher für Bilder.
- Die öffentliche Website bekommt SEO, Sitemap und `llms.txt` im eigenen Frontend. Dieses Backend gehört nicht in den
  Suchindex, `public/robots.txt` sperrt es deshalb.
