---
url: https://docs.apptivegrid.de/apptiveteams/fehlerbehebung.md
description: Warum Teams, Tabs, Kacheln oder das Branding in der App nicht erscheinen.
---

# Tipps und Fehlerbehebung

ApptiveTeams meldet Konfigurationsfehler nicht, sondern lässt Fehlerhaftes **weg**. Ein fehlender Tab ist deshalb fast immer ein Keys- oder Pflichtfeld-Problem.

## Die App zeigt kein Team an

Vier Ursachen kommen in Frage:

1. Der Space hat nicht die Kategorie `apptiveTeams`. → [Team Space einrichten](/apptiveteams/team-space)
2. Die angemeldete Person ist nicht Mitglied des Space. → [Personen einladen](/zusammenarbeit/personen-einladen)
3. Der Space ist nicht im Plan Pro. Er erscheint dann in der Liste, lässt sich aber nicht öffnen.
4. Das Feld `version` im `config`-Grid ist höher als die installierte App kennt. Die App verlangt dann ein Update.

## Die untere Tab-Leiste erscheint nicht

Die Navigationsleiste wird erst ab **zwei gültigen Tabs** angezeigt. Prüfen Sie, ob mindestens zwei Zeilen im `tabs`-Grid alle Pflichtfelder gefüllt haben — eine Zeile mit fehlendem Icon zählt nicht mit.

## Ein Tab, eine Kachel oder eine Karte fehlt

| Prüfen Sie | Warum |
|---|---|
| Alle Pflichtfelder gefüllt? | Zeilen mit Lücken werden übersprungen |
| Feld-Keys exakt geschrieben? | Groß- und Kleinschreibung zählt |
| Bei Tabs: `type` korrekt? | Gültig sind `TilesGrid`, `CardList`, `WebView` und `TimeTracking` |
| Bei Kacheln/Karten: `actionType` korrekt? | Ein unbekannter Wert macht die Zeile unbrauchbar. Auch `internalFormLink` ist für ältere App-Versionen unbekannt |
| Ist eine gefilterte Ansicht verknüpft? | Dann kann der Filter die Zeile ausblenden |

## Logo oder Farbe werden nicht übernommen

Im `config`-Grid müssen `logo` **und** `primaryColor` gefüllt sein — fehlt eines, wird die ganze Zeile ignoriert und die App startet ohne jedes Branding.

Die Farbe muss ein Hex-Wert wie `#1565C0` sein. Beachten Sie außerdem, dass nur die **erste Zeile** des Grids ausgewertet wird.

## Icons werden nicht angezeigt

Tab- und Kachel-Icons müssen **SVG-Dateien** sein — ein PNG oder JPG wird nicht dargestellt. Da die App die Icons einfärbt, funktionieren einfarbige SVGs ohne eigene Farbflächen am besten.

## Ein WebView-Tab bleibt leer

Manche Websites verbieten die Anzeige in eingebetteten Ansichten. Öffnen Sie die Adresse zum Vergleich im Browser des Geräts. Lässt sie sich dort öffnen, aber nicht in der App, ist die Einbettung durch die Zielseite blockiert — dann bleibt nur eine Kachel mit `externalLink`.

## Änderungen erscheinen nicht in der App

Tippen Sie auf das **Aktualisieren-Symbol** oben rechts oder starten Sie die App neu. Die Konfiguration wird nicht laufend nachgeladen.

## „Erstellt von" zeigt nicht die richtige Person

Die Kachel oder Karte verwendet vermutlich `externalLink`. Nur `internalLink` übergibt die angemeldete Person an das Formular. → [Kacheln und Karten](/apptiveteams/kacheln-und-karten#aktionstypen)

## Weiter

* [Team Space einrichten](/apptiveteams/team-space)
* [Tabs einrichten](/apptiveteams/tabs)
* [Häufige Fehlermeldungen](/fehlerbehebung/haeufige-fehlermeldungen)
