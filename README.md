# Mixtape – Homepage

Neue Website der A-cappella-Band Mixtape. Gebaut mit [Astro](https://astro.build), Inhalte gepflegt mit [Sveltia CMS](https://sveltiacms.app).

- **Vorschau:** https://sir-toby.github.io/mixtape-homepage/ (noindex)
- **Design-Prototypen:** https://sir-toby.github.io/mixtape-homepage/prototypen/
- **CMS:** https://sir-toby.github.io/mixtape-homepage/admin/

## Inhalte bearbeiten (CMS)

1. `/admin/` öffnen.
2. Anmelden mit **„Sign In Using Access Token“**: einen [Fine-grained Personal Access Token](https://github.com/settings/personal-access-tokens/new) anlegen, nur für das Repo `sir-toby/mixtape-homepage`, Berechtigung *Contents: Read and write*. Der Token bleibt im Browser gespeichert.
   Alternativ lokal: im Chrome/Edge „Work with Local Repository“ wählen und den Repo-Ordner öffnen (Änderungen dann selbst committen).
3. Termine, Mitglieder, Seiten oder Einstellungen ändern und speichern. Jedes Speichern ist ein Commit auf `main`; nach ca. 2 Minuten ist die Seite neu gebaut.

„Sign In with GitHub“ braucht einen kleinen OAuth-Dienst ([sveltia-cms-auth](https://github.com/sveltia/sveltia-cms-auth), z. B. als Cloudflare Worker) und ist noch nicht eingerichtet.

## Entwicklung

```sh
npm install
npm run dev        # http://localhost:4321
npm run build      # statische Seite nach dist/
npm run preview    # dist/ ansehen (inkl. /admin/)
```

Node.js ≥ 22.23. Mehr zur Struktur in [AGENTS.md](AGENTS.md).

## Deployment

`.github/workflows/deploy.yml` baut bei jedem Push auf `main`, täglich um 03:17 UTC (damit vergangene Termine in den Rückblick wandern) und manuell.

| Repo-Variable `DEPLOY_TARGET` | Ziel |
|---|---|
| nicht gesetzt / `github-pages` | GitHub Pages unter `/mixtape-homepage/`, mit `noindex` |
| `all-inkl` | eigene Domain bei all-inkl per FTPS |

GitHub Pages muss unter *Settings → Pages* auf **Source: GitHub Actions** stehen (nicht „Deploy from a branch“), sonst läuft zusätzlich ein Jekyll-Build, der den Rohcode veröffentlichen könnte.

### Umzug zu all-inkl

Den all-inkl-Teil macht, wer Zugang zum KAS hat: Anleitung ohne Fachbegriffe in [docs/umzug-all-inkl.md](docs/umzug-all-inkl.md). Diese Person legt einen FTP-Benutzer mit dem Verzeichnis `/mixtape-neu/` an und schickt Server, Benutzername und Passwort.

Dann im Repo:

1. Unter *Settings → Secrets and variables → Actions*:
   - Secrets: `FTP_HOST` (z. B. `w0123456.kasserver.com`), `FTP_USER`, `FTP_PASSWORD`
   - Variablen: `DEPLOY_TARGET=all-inkl`, `FTP_DIR=/site`, `SITE_URL=https://mixtape-vocal.de`
2. *Actions → Deploy → Run workflow*. Die Seite landet in `/mixtape-neu/site/` (`FTP_DIR` ist relativ zum Verzeichnis des FTP-Benutzers).
3. Bescheid geben: Die Domain kann im KAS auf `/mixtape-neu/site/` umgestellt werden.
4. Danach `site_url` in `public/admin/config.yml` anpassen und GitHub Pages abschalten (*Settings → Pages*).

**Achtung:** Der Upload spiegelt `dist/` und löscht alles andere in `FTP_DIR`. Deshalb ein eigener FTP-Benutzer und ein Unterordner statt `/`. Nie auf den Ordner der laufenden WordPress-Seite zeigen lassen.

`public/.htaccess` sorgt dafür, dass bei all-inkl die eigene 404-Seite erscheint.

Die URLs der alten WordPress-Seite (`/wer-wir-sind/`, `/events/<slug>/`, `/newsletter/`, `/impressum/`, `/datenschutzerklaerung/`) bleiben gleich.
