---
url: https://docs.apptivegrid.de/ansichten/galerie.md
description: Einträge als Karten darstellen, auf Wunsch mit Bild.
---

# Galerie

Die **Galerie** zeigt Einträge als Karten, auf Wunsch mit Bild. So erfassen Sie Produkte, Personen oder Objekte auf einen Blick, statt Zeile für Zeile zu lesen.

**Geeignet für:** Produktkataloge, Personenverzeichnisse, Immobilien, Materialien, Portfolios. Also für alles, wo das Bild mehr sagt als die Tabellenzeile.

## Galerie anlegen

1. Klicken Sie in der Seitenleiste unter dem Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Galerie**.
2. Geben Sie im Dialog **Neue Ansicht** einen Namen ein und bestätigen Sie mit **Ansicht anlegen**.

Die Galerie braucht kein besonderes Feld und zeigt Ihre Einträge sofort. Für Karten mit Bild braucht das Grid ein Feld vom Typ **Dateien**.

![Die Räume als Karten mit Plätzen, Ausstattung, Standort und Buchungen](/screenshots/de/ansichten/galerie/galerie.webp)

## Einstellungen

Öffnen Sie im Menü **…** der Ansicht den Eintrag **Ansicht einrichten…**. Der Dialog speichert jede Änderung sofort (*Änderungen werden sofort gespeichert.*). Mit **Fertig** schließen Sie ihn.

| Einstellung | Auswahl | Wirkung |
|---|---|---|
| **Bild** | *Kein Bild* / *Erstes Bild* | Ob auf der Karte ein Bild erscheint |
| **Kartengröße** | *Klein* / *Mittel* / *Groß* | Größe der Karten und damit ihre Anzahl je Zeile |
| **Felder in dieser Ansicht** | Feldliste | Welche Felder der geteilte Link, der CSV-Export und der Eintragsdialog zeigen |

### Bild

**Erstes Bild** nimmt das erste Bild aus dem **Dateien**-Feld der Ansicht. Alle Karten behalten dann dieselbe Bildfläche. Hat ein Eintrag kein Bild, zeigt die Fläche einen Platzhalter, damit das Raster ruhig bleibt.

**Kein Bild** zeigt reine Textkarten. Das ist sinnvoll, wenn es keine Bilder gibt, die Kartendarstellung aber übersichtlicher ist als eine Tabelle. Eine neue Galerie startet mit dieser Einstellung.

::: tip Bilder gehören nach vorn
Die Galerie nimmt das **erste** Bild des Dateifelds. Wenn Sie steuern möchten, welches das ist, legen Sie ein eigenes Feld „Titelbild“ an, das nur ein Bild enthält.
:::

### Kartengröße

*Klein* zeigt viele Einträge auf einen Blick, *Groß* stellt das Bild in den Vordergrund. *Mittel* liegt dazwischen.

::: tip Größe nach Verwendung wählen
Für ein [Portal](/seiten/portal-veroeffentlichen), das Kunden einen Katalog zeigt, passt meist *Groß*. Für die interne Pflege vieler Einträge ist *Klein* praktischer.
:::

## Welche Felder auf der Karte erscheinen

Über **Felder** in der Werkzeugleiste öffnen Sie die Liste **Felder auf Karten**. Dort wählen Sie, welche Felder auf den Karten erscheinen, und bestimmen ihre Reihenfolge. Die Auswahl gilt erst nach **Speichern**.

Im Abschnitt **Anzeige** stehen drei Schalter:

| Schalter | Wirkung |
|---|---|
| **Feldnamen anzeigen** | Zeigt den Feldnamen zu jedem Wert |
| **Feldtyp-Icons anzeigen** | Zeigt das Symbol des Feldtyps neben dem Feldnamen |
| **URLs als Buttons anzeigen** | Stellt Felder vom Typ **Weblink** als Schaltflächen dar, beschriftet mit dem Feldnamen |

**URLs als Buttons anzeigen** ist praktisch für Felder wie „Zum Shop“, „Datenblatt“ oder „Mehr erfahren“. Ein Klick auf die Schaltfläche öffnet den Link in einem neuen Tab.

::: tip Für Portale aufgeräumte Karten
Ohne Feldnamen und Symbole wirkt eine veröffentlichte Galerie ruhiger. Blenden Sie außerdem alles aus, was nicht auf den ersten Blick gebraucht wird: Eine Karte mit fünfzehn Feldern liest sich wie eine schmale Tabelle.
:::

## In der Galerie arbeiten

* Ein Klick auf eine Karte öffnet den Eintrag mit allen Feldern.
* **Neu** in der Werkzeugleiste öffnet den Dialog **Eintrag erstellen**.
* Bei vielen Einträgen lädt **Mehr laden** am Ende der Galerie die nächsten Karten.

## Filter und Sortierung

**Filter** und **Sortieren** wirken wie in jeder Ansicht. Die Sortierung bestimmt die Reihenfolge der Karten.

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Spalten verwalten](/ansichten/spalten-verwalten)
* [Portal veröffentlichen](/seiten/portal-veroeffentlichen)
