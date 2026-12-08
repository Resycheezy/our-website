# Atheismus verstehen

Eine Website zum Thema Atheismus: was er ist, woher er kommt und wo er heute steht.
Ein Schulprojekt im Fach Religion an der Privatschule Mentor, Schuljahr 2026/27.
Von Leandro und Ruben.

## Inhalt der Website

| Seite | Worum es geht |
|---|---|
| Startseite | Einstieg ins Thema und aktuelle Zahlen für Deutschland und weltweit |
| Geschichte | Zeitleiste von der Antike über die Aufklärung und die Moderne bis heute, mit bekannten Atheisten der Gegenwart |
| Positionen | Atheismus, Agnostizismus, Humanismus und Religion im Vergleich |
| Quellen | Bücher, Internetquellen und Statistiken, auf die sich die Website stützt |
| Konto | Registrieren, einloggen, eigene Daten herunterladen oder das Konto löschen |

## Technik

- **Frontend:** reines HTML, CSS und JavaScript ohne Framework und ohne externe Dienste
  (die Schrift ist lokal eingebunden, es gibt kein CDN)
- **Backend:** Python mit Flask, reines SQL (SQLite lokal, PostgreSQL mit Docker),
  Passwörter mit Argon2 gehasht
- **Betrieb mit Docker:** nginx als Load Balancer vor drei App-Instanzen, dazu PostgreSQL und Redis

## Ordner

```
our-website/
├── frontend/   die Website (HTML, CSS, JavaScript, Schrift, Grafiken)
└── backend/    Flask-API für die Benutzerkonten, Tests und Docker-Setup
```

Genauere Beschreibungen stehen in den READMEs der beiden Ordner:

- [frontend/README.md](frontend/README.md): Aufbau der Seiten, Barrierefreiheit, was wo eingetragen wird
- [backend/README.md](backend/README.md): Aufbau der API und Erklärungen zur Sicherheit
  (SQL-Injection, Passwort-Hashing, CSRF, Rate-Limiting und mehr)
- [backend/API.md](backend/API.md): alle Routen der API

## Lokal starten

**Mit Docker** (am einfachsten, Voraussetzung ist [Docker Desktop](https://www.docker.com/products/docker-desktop/)):

```powershell
cd backend
copy .env.example .env      # danach SECRET_KEY und POSTGRES_PASSWORD in .env ändern
docker compose up --build
```

Danach im Browser `http://localhost:8080` öffnen.

**Ohne Docker:**

1. Backend starten, wie in [backend/README.md](backend/README.md) beschrieben (läuft auf Port 5000)
2. Frontend über einen Webserver öffnen, z. B. mit der VS-Code-Erweiterung „Live Server“ oder mit
   `python -m http.server 5500 -d frontend`
3. Im Browser `http://localhost:5500` öffnen

Ein Doppelklick auf die HTML-Dateien reicht nicht, weil Cookies und JavaScript-Module
über `file://` nicht funktionieren.

## Quellen und Lizenzen

Alle Zahlen und Zitate sind auf der Seite **Quellen** (`frontend/pages/quellen.html`) belegt.
Die Grafiken sind selbst gestaltet. Die Schrift Inter von Rasmus Andersson steht unter der
SIL Open Font License 1.1 (`frontend/fonts/OFL.txt`).
