---
url: https://docs.apptivegrid.de/apptiveteams/was-ist-apptiveteams.md
description: >-
  Die Mitarbeiter-App, die vollständig über einen ApptiveGrid-Space konfiguriert
  wird.
---

# Was ist ApptiveTeams

**ApptiveTeams** ist eine Mitarbeiter-App für iOS und Android. Mitarbeitende melden sich mit ihrem ApptiveGrid-Konto an und sehen die Inhalte, die Sie in einem **Team Space** pflegen: Formulare, Links, Neuigkeiten und Webinhalte.

Der entscheidende Punkt: Die App wird **vollständig über ApptiveGrid konfiguriert** — ohne eine Zeile Code. Ändern Sie etwas im Team Space, erscheint die Änderung direkt in der App. Ein App-Update über den Store ist dafür nicht nötig.

## Wie die Konfiguration funktioniert

Die App liest bestimmte Grids aus Ihrem Team Space. Welches Grid wofür zuständig ist, entscheidet nicht sein **Name**, sondern sein **Key**.

```
Team Space (Kategorie: apptiveTeams)
├── Grid mit Key „config"    → Logo und Farbe der App
├── Grid mit Key „tabs"      → die Tabs der Navigationsleiste
└── Grid mit Key „settings"  → eigene Einträge im Einstellungs-Bildschirm
```

Dasselbe gilt für die Felder innerhalb dieser Grids. Namen können Sie also frei vergeben — maßgeblich sind allein die Keys.

→ [Den Team Space einrichten](/apptiveteams/team-space)

## Voraussetzungen

* Ein **ApptiveGrid-Konto** für Ihr Unternehmen und für jede Person, die die App nutzen soll.
* Ein **Space mit der Kategorie `apptiveTeams`**. Nur solche Spaces bietet die App zur Auswahl an.
* Alle Mitarbeitenden sind als **Mitglieder** in diesen Space eingeladen. → [Personen einladen](/zusammenarbeit/personen-einladen)
* Die **ApptiveTeams App** aus dem App Store (iOS) oder von Google Play (Android).

::: tip Mit einer Vorlage starten
Einen Team Space von Grund auf aufzubauen, bedeutet, alle Grids, Keys und Felder selbst anzulegen. Für den Einstieg gibt es eine fertige Team-Space-Vorlage — sprechen Sie uns an, dann richten wir sie gemeinsam mit Ihnen ein.
:::

## Erste Schritte

1. **App installieren** — ApptiveTeams aus dem App Store oder von Google Play laden.
2. **Anmelden** — mit dem ApptiveGrid-Konto. Die Anmeldung öffnet den ApptiveGrid-Login im Browser.
3. **Team auswählen** — die App zeigt alle Team Spaces, in denen Sie Mitglied sind. Gibt es genau einen, wird er automatisch geöffnet.
4. **Loslegen** — die App lädt Branding, Tabs und Inhalte aus dem Team Space.

::: tip Änderungen sofort sehen
Über das **Aktualisieren-Symbol** oben rechts lädt die App die Konfiguration neu. Das brauchen Sie beim Einrichten ständig — nach jeder Änderung im Team Space.
:::

Über **Team wechseln** im Einstellungs-Bildschirm wechseln Sie später jederzeit zwischen mehreren Team Spaces.

## Was Sie damit bauen können

| Anwendung | Umsetzung |
|---|---|
| Schnellzugriff auf Formulare | Kachel-Tab mit Links auf ApptiveGrid-Formulare |
| Schwarzes Brett, Neuigkeiten | Karten-Tab mit Bild, Text und Aktions-Button |
| Intranet, Schichtplan | WebView-Tab mit der jeweiligen Adresse |
| Krankmeldung, Urlaubsantrag | Formular-Kachel, die direkt in der App geöffnet wird |

## Weiter

* [Team Space einrichten](/apptiveteams/team-space)
* [Tabs einrichten](/apptiveteams/tabs)
* [Kacheln und Karten](/apptiveteams/kacheln-und-karten)
