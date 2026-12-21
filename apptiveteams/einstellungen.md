---
url: https://docs.apptivegrid.de/apptiveteams/einstellungen.md
description: >-
  Eigene Einträge wie Datenschutz oder Impressum über das Grid „settings"
  hinzufügen.
---

# Einstellungs-Bildschirm ergänzen

Über das Grid mit dem Key `settings` fügen Sie dem Einstellungs-Bildschirm der App eigene Einträge hinzu — etwa Links zu Datenschutz, Impressum oder Ihrem Hilfebereich. Jede Zeile wird zu einem Eintrag, der beim Antippen die hinterlegte Adresse öffnet.

## Die Felder

| Feld-Key | Feldtyp | Pflicht | Beschreibung |
|---|---|---|---|
| `title` | Text | ja | Beschriftung des Eintrags |
| `url` | Weblink | ja | Adresse, die beim Antippen geöffnet wird |

::: warning Der Feld-Key heißt hier `url`, nicht `uri`
In den Grids `tabs` und `TilesGrid` heißt das Adressfeld `uri`. Im `settings`-Grid heißt es `url`. Wer die Felder aus einem anderen Grid kopiert, übernimmt leicht den falschen Key — und der Eintrag erscheint dann nicht.
:::

## Was immer vorhanden ist

Unabhängig von Ihrer Konfiguration enthält der Einstellungs-Bildschirm immer:

* das Profil der angemeldeten Person
* den Schalter **Push-Benachrichtigungen** mit Hinweis, falls die Berechtigung des Geräts fehlt → [Push-Nachrichten und Offline](/apptiveteams/push-und-offline)
* **Abmelden**
* **Team wechseln**
* die App-Version
* die Möglichkeit, das eigene Konto zu löschen

::: tip Der übliche Platz für Pflichtangaben
Datenschutzerklärung und Impressum sind für eine App, die Sie an Ihre Belegschaft ausgeben, in der Regel erforderlich. Der Einstellungs-Bildschirm ist der Ort, an dem Nutzende sie erwarten — und die App-Stores prüfen darauf.
:::

## Weiter

* [Team Space einrichten](/apptiveteams/team-space)
* [Tabs einrichten](/apptiveteams/tabs)
* [Tipps und Fehlerbehebung](/apptiveteams/fehlerbehebung)
