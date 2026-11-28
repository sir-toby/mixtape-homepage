# Mixtape Homepage

Website der A-cappella-Band **Mixtape** (Nachfolger der WordPress-Seite mixtape-vocal.de). Astro 7, statisch gebaut, Inhalte als Markdown in `src/content/`, gepflegt über Sveltia CMS unter `/admin/` (`public/admin/config.yml`).

## Regeln

- **Vor jeder Änderung `git pull --rebase`.** Das CMS committet direkt auf `main`, das Repo ändert sich also auch ohne lokale Arbeit.
- **Neue Inhaltsfelder** in `src/content.config.ts` **und** in `public/admin/config.yml` eintragen.
- **Lesbare Texte gehören ins CMS**, nicht in die Templates: Überschriften, Untertitel, Bildunterschriften, Hinweise. Im Code bleiben nur Bedienelemente, Screenreader-Beschriftungen und Kassetten-Deko (Liner Notes, Vol. 01, Rec, Eure Feier, Privat).
- **Texte nicht umschreiben.** Die Inhalte stammen von der alten Seite und gehören der Band. Neue kurze Texte (Überschriften, Hinweise) sind ok, bestehende nur auf Wunsch ändern.
- **Interne Links immer über `url()`** aus `src/lib/url.ts`, nie hart `/foo/`: auf GitHub Pages liegt die Seite unter `/mixtape-homepage/`, später unter `/`.
- **Bildpfade im Frontmatter ab Projektwurzel** (`image: /src/assets/events/x.jpg`). Nur so findet das CMS die Bilder in seiner Medienbibliothek.
- Markdown läuft über **Sätteri** (Astro-7-Standard), nicht remark/rehype.
- **Farben nur über die CSS-Variablen** in `src/styles/global.css` (wegen Dark Mode), keine festen `#fff`/`#16171b` für Flächen.
- Wünsche der Band: kein „Side A/B“, die ganze Kassette (`Cassette.astro`) nur sparsam und nicht groß im Seitenkopf, kein einfarbiger Creme-Hintergrund.

## Inhalte und Herkunft

- Termine pflegt die Band von Hand im CMS. Tickets werden nicht über die Seite verkauft.
- Die Datenschutzerklärung ist unverändert von der alten Seite übernommen und muss vor dem Umzug zu all-inkl angepasst werden (Cookies/Consent-Abschnitte passen nicht mehr). Die Band pflegt sie selbst.

## Offen

- Umzug zu all-inkl (Anleitung im README), danach Kalender-Abo-Link und `site_url` im CMS auf die echte Domain.
- Kurzbeschreibung oben in `/llms.txt` (`src/pages/llms.txt.ts`) ist neu formuliert – von der Band gegenlesen lassen.
- Bild-Upload im CMS ist noch nicht getestet.
- Startseite: zweites Polaroid-Foto ist ein Testbild (dasselbe Foto), durch echte Fotos ersetzen.

## Entwickeln

```
npm install
astro dev --background      # http://localhost:4321, stoppen: astro dev stop
npm run build               # nach dist/
SITE_URL=https://sir-toby.github.io BASE_PATH=/mixtape-homepage npm run build   # wie auf GitHub Pages
```

Das CMS unter `/admin/` funktioniert nur im Build/Preview (`astro preview`), nicht im Dev-Server. Der MCP-Server `astro-docs` (`.mcp.json`) durchsucht die Astro-Doku; Astro 7 unterscheidet sich in einigen Punkten von älteren Versionen.
