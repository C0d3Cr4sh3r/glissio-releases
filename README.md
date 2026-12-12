# Glissio – Releases

Glissio ist eine selbst gehostete Galerie-Software zur Bildabnahme (Ordner, Sterne und Farben, Kommentare mit Markierungen, Auswahl senden, Freigabe-Links mit Passwort, Wasserzeichen, Cloud-Import). Ein Produkt von [ArcanePixels](https://arcanepixels.de).

Dieses Repository enthält nur die fertigen Versionen und die Installationsdateien, keinen Quellcode. Das Docker-Image liegt unter `ghcr.io/c0d3cr4sh3r/glissio`.

## Installation

Voraussetzung: ein Server mit Docker und Docker Compose, eine Domain, die auf den Server zeigt, und die Ports 80 und 443.

1. Lade diese drei Dateien in einen Ordner auf dem Server: `docker-compose.yml`, `Caddyfile`, `.env.example`.
2. Kopiere `.env.example` nach `.env` und fülle sie aus. **Pflicht** ist `WATCHTOWER_TOKEN` (siehe Hinweis in der Datei). Trage auch Impressum und Datenschutz (`LEGAL_*`) und `PUBLIC_URL` ein.
3. Ersetze in der `Caddyfile` `your-domain.example.com` durch deine Domain.
4. Starte:

```bash
docker compose up -d
```

5. Öffne `https://deine-domain/dashboard/` und lege den Besitzer-Zugang an.

Deine Bilder und Einstellungen liegen im Docker-Volume `glissio-data`. Sichere es regelmäßig.

## Aktualisieren

Im Dashboard unter *Einstellungen → Server → Version & Updates* zeigt Glissio an, wenn es eine neue Version gibt. Ein Klick auf **Jetzt aktualisieren** lädt sie und startet Glissio neu (dauert meist unter einer Minute, Bilder und Einstellungen bleiben erhalten).

Von Hand geht es auch:

```bash
docker compose pull && docker compose up -d
```

Glissio fragt dafür einmal pro Stunde bei GitHub nach dem neuesten Release in diesem Repository. Es werden keine Daten deiner Installation oder deiner Kunden übertragen.

## Hinweise

- Die Datenschutzerklärung und das Impressum in Glissio sind ein Entwurf auf Basis des Codes und keine Rechtsberatung. Prüfe sie für deinen Betrieb.
- Der Watchtower-Container hat Zugriff auf den Docker-Socket des Servers. Lass den Update-Knopf nur zu, wenn du das willst, oder entferne den Block `watchtower` und die Zeile `WATCHTOWER_*` und aktualisiere von Hand.
