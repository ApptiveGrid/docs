---
url: https://docs.apptivegrid.de/apptiveteams/team-space.md
description: >-
  Space als Team Space kennzeichnen, Keys vergeben und das Branding der App
  festlegen.
---

# Team Space einrichten

Ein **Team Space** ist ein ganz normaler ApptiveGrid-Space — mit zwei Besonderheiten: Er trägt die Kategorie `apptiveTeams`, und seine Konfigurations-Grids sind über **Keys** auffindbar.

## Space als Team Space kennzeichnen

Setzen Sie in den Space-Einstellungen die **Kategorie** auf `apptiveTeams`.

::: warning Ohne diese Kategorie erscheint der Space nicht in der App
Die App bietet ausschließlich Spaces mit der Kategorie `apptiveTeams` zur Auswahl an. Sieht eine Person „kein Team", ist das die erste Sache, die Sie prüfen — die zweite ist, ob sie überhaupt Mitglied des Space ist.
:::

→ [Symbol, Farbe und Kategorie](/spaces/symbol-und-farbe)

## Der Space braucht den Plan Pro

Die App bietet nur Team Spaces im Plan **Pro** zur Auswahl an. Ein Space im Free-Plan erscheint in der Liste, lässt sich aber nicht öffnen; die App zeigt stattdessen einen Hinweis. → [Pläne und Sitzplätze](/zusammenarbeit/sitzplaetze)

## Keys: wie die App ihre Grids findet

Ein **Key** ist ein lesbarer Bezeichner, den Grids und Felder zusätzlich zu ihrem Namen tragen können. Die Oberfläche erklärt ihn so:

> *Ein Key ist ein lesbarer Identifier für dieses Grid. Er kann verwendet werden um ein Grid mit einer App zuverbinden.*

Genau das nutzt ApptiveTeams. Die App sucht nicht nach Grids namens „Konfiguration" oder „Tabs", sondern nach Grids mit den Keys `config`, `tabs` und `settings`. Namen dürfen Sie also frei wählen und jederzeit ändern.

| Was | Wo Sie den Key setzen |
|---|---|
| **Grid** | Menü (⋮) des Grids → **Grid Key verwalten** |
| **Felder** | Menü (…) des Grids in der Seitenleiste → **Feldschlüssel bearbeiten…** |
| Einzelnes Feld | Spaltenmenü → **Key der Spalte ändern** |

::: danger Keys sind exakt zu schreiben
Groß- und Kleinschreibung zählen. `primarycolor` ist nicht `primaryColor`, und ein versehentliches Leerzeichen macht den Key unbrauchbar. Fehlerhafte Keys äußern sich nicht als Fehlermeldung, sondern dadurch, dass Inhalte in der App schlicht fehlen.
:::

## Die drei Konfigurations-Grids

Im Team Space erwartet die App drei Grids:

| Grid-Key | Zweck |
|---|---|
| `config` | Branding der App: Logo, Primärfarbe, Version |
| `tabs` | Die Tabs der unteren Navigationsleiste |
| `settings` | Zusätzliche Einträge im Einstellungs-Bildschirm |

Dazu kommen die **Inhalts-Grids**, die von den Tabs aus verknüpft werden — je ein Grid pro Kachel- oder Karten-Tab. Diese brauchen keinen Grid-Key, da sie über eine Verknüpfung gefunden werden. → [Tabs einrichten](/apptiveteams/tabs)

::: tip Ansichten funktionieren auch
Als Konfigurations-Grid können Sie sowohl ein normales Grid als auch eine **Ansicht** verwenden. Findet die App beides mit demselben Key, gewinnt die Ansicht.

Das ist nützlich: Über eine gefilterte Ansicht blenden Sie Inhalte aus, ohne sie zu löschen — etwa Neuigkeiten mit einem Häkchen `Veröffentlicht`.
:::

## Branding festlegen: das Grid `config`

Das Grid mit dem Key `config` steuert das Erscheinungsbild der App. Ausgewertet wird nur die **erste Zeile**.

| Feld-Key | Feldtyp | Pflicht | Beschreibung |
|---|---|---|---|
| `logo` | Anhang (Bild) | ja | Logo Ihres Unternehmens, erscheint z. B. über der Kachel-Ansicht |
| `primaryColor` | Text | ja | Primärfarbe als Hex-Wert, etwa `#1565C0`. Färbt Icons, Buttons und die aktive Tab-Markierung |
| `version` | Text / Zahl | nein | Version des Team-Space-Schemas. Aktuell `1`; ohne Angabe wird `1` angenommen. Ein höherer Wert als die App kennt, führt zur Meldung „Update erforderlich“ |

::: danger Fehlt Logo oder Farbe, greift gar kein Branding
Die App wertet die Konfigurationszeile nur aus, wenn **beide** Pflichtfelder gefüllt sind. Fehlt eines, wird die ganze Zeile verworfen — die App startet dann ohne Logo *und* ohne Ihre Farbe, nicht etwa nur ohne das fehlende Stück.

Die Farbe muss ein Hex-Wert sein. Ein Farbname wie `blau` funktioniert nicht.
:::

## Weiter

* [Tabs einrichten](/apptiveteams/tabs)
* [Einstellungs-Bildschirm ergänzen](/apptiveteams/einstellungen)
* [Tipps und Fehlerbehebung](/apptiveteams/fehlerbehebung)
