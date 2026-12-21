---
url: https://docs.apptivegrid.de/seiten/was-sind-seiten.md
description: >-
  Seiten in ApptiveGrid sind aus Blöcken zusammengesetzte Oberflächen, die Sie
  intern nutzen oder per Link teilen.
---

# Was sind Seiten

Mit einer **Seite** bauen Sie sich die Oberfläche, die zu Ihrer Aufgabe passt: ein Handbuch für das Team, ein Dashboard mit Kennzahlen, eine Eingabemaske oder eine Übersicht für Kunden. Sie schreiben eine Seite wie ein Dokument und setzen sie aus **Blöcken** zusammen: Überschriften, Text, Bilder, Eingabefelder, eingebettete Ansichten, Kennzahlen und Layouts.

Über **Teilen** erzeugen Sie einen Link. Wer ihn hat, öffnet die Seite ohne Anmeldung. Eine so geteilte Seite heißt in dieser Dokumentation **Portal**. Sie können sie auch in Ihre eigene Website einbetten.

## Wofür Seiten gut sind

| Anwendung | Was Sie dafür brauchen |
|---|---|
| Interne Dokumentation, Notizen, Handbücher | Text und Überschriften |
| Dashboard mit Kennzahlen | Zähler, Summenkarte, Ringdiagramm |
| Kundenportal mit Datenübersicht | eingebettete Ansicht |
| Eingabemaske mit eigenem Aufbau | Eingaben, kombiniert mit Text und Layout |
| Einstieg in einen Vorgang | Aktionsbutton oder QR-Code, der einen Link öffnet |
| Oberfläche innerhalb eines Flows | Seite, die ein Flow-Schritt anzeigt |

![Eine Übersichtsseite mit Überschrift, Text, Zähler und eingebettetem Kanban-Board](/screenshots/de/seiten/was-sind-seiten/beispielseite.webp)

## Seite, Formular oder Ansicht?

Drei Werkzeuge, die sich ergänzen. Die Faustregel:

| Sie wollen … | Nehmen Sie |
|---|---|
| Daten erfassen, schnell und ohne Gestaltungsaufwand | [Formular](/formulare/formular-erstellen) |
| Daten anzeigen und bearbeiten, tabellarisch | [Ansicht](/ansichten/was-ist-eine-ansicht) |
| Mehreres kombinieren: Text, Daten, Eingabe, Auswertung | **Seite** |
| Eine Oberfläche mit eigenem Aufbau und Layout | **Seite** |

::: tip Wann eine Seite das Formular ergänzt
Seiten bieten Eingaben für Text, Zahlen, Auswahl, Datum, Dateien und Unterschriften und verbinden sie mit Layout, Text, Bildern und eingebetteten Daten. Wenn Sie eine Eingabemaske frei gestalten möchten, ist eine Seite der nächste Schritt.

Für einfache Erfassung bleibt das Formular der schnellste Weg: Felder auswählen, teilen, fertig.
:::

## Seiten und Blöcke

Eine Seite besteht aus Blöcken. Manche Blöcke enthalten andere Blöcke: **Spalten** stellen Blöcke nebeneinander, **Zeilen** untereinander, **Tabs** und **Schritte** gliedern den Inhalt in Bereiche.

Die Blockauswahl hat fünf Gruppen:

| Gruppe | Inhalt |
|---|---|
| **Grundlagen** | Text, Überschriften, Unterseite, Bild |
| **Layout** | Spalten, Zeilen, Tabs, Schritte |
| **Daten & Karten** | Ansichten, Kennzahlen, Listen, Flow |
| **Speziell** | Einbettung, Video, Aktionsbutton, QR-Code, HTML |
| **Eingaben** | Eingabefelder für Antworten |

→ [Blockübersicht](/seiten/bloecke) · [Blocktypen-Referenz](/referenz/blocktypen)

## Unterseiten

Eine Seite kann **Unterseiten** enthalten. Damit bauen Sie mehrstufige Strukturen: ein Handbuch mit Kapiteln, ein Portal mit mehreren Bereichen. Die Seitenleiste zeigt Seiten und Unterseiten als Baum. Beim Anlegen zeigt die Anwendung den Hinweis *Unterseiten gehen vier Ebenen tief*.

Zwei Layout-Blöcke gliedern den Inhalt innerhalb einer Seite:

* **Tabs**: *Unterseiten als Tabs zeigen*
* **Schritte**: *Unterseiten Schritt für Schritt durchgehen*

Schritte eignen sich für geführte Abläufe: Besucher arbeiten sich mit **Weiter** und **Zurück** durch.

→ [Layout-Blöcke](/seiten/layout-bloecke)

## Bearbeiten und Vorschau

Wer eine Seite bearbeiten darf, schreibt direkt in ihr. Es gibt keinen getrennten Bearbeitungsmodus: Sie öffnen die Seite und tippen los. Auf Geräten mit Touch-Bedienung schalten Sie die Bearbeitung über **Bearbeiten** ein und über **Fertig** wieder aus. Leser sehen die Seite ohne Bearbeitungselemente.

Über **Vorschau** im Seitenkopf prüfen Sie jederzeit das Ergebnis:

> *So sehen Besucher eines Freigabe-Links die Seite.*

Die Vorschau zeigt die Seite wahlweise in der Breite **Desktop** oder **Mobil**. Ein Link muss dafür nicht bestehen. Ein weiterer Klick auf **Vorschau** führt zurück in die Bearbeitung.

::: tip Fertige Seiten sperren
Ist eine Seite fertig, schützt **Seite sperren** im Seitenmenü sie vor versehentlichen Änderungen. Die Seite erscheint dann so, wie Besucher sie sehen. **Seite entsperren** macht sie wieder bearbeitbar. → [Seitenlayout](/seiten/seitenlayout#bearbeitung-und-zugriff)
:::

::: tip „Seite“ hat drei Bedeutungen
Achten Sie beim Lesen der Oberfläche darauf, worum es geht:

1. **Seite**: worum es in diesem Kapitel geht.
2. **Formularseite**: ein Abschnitt in einem mehrseitigen [Formular](/formulare/mehrseitige-formulare).
3. **Flow-Formularseite**: eine Seite, die ein [Flow](/flows/seiten-in-flows) anzeigt, damit jemand sie ausfüllt oder liest. Sie ist eine Seite im Sinne von 1, eingebunden in einen Ablauf.
   :::

## Von der Seite zum Portal

Eine Seite ist zunächst nur für Personen mit Zugriff auf den Space sichtbar. Über **Teilen** im Seitenkopf legen Sie mit **Neuer Link** einen Link an:

> *Wer einen Link hat, kann die Seite ohne Anmeldung öffnen.*

→ [Portal veröffentlichen](/seiten/portal-veroeffentlichen)

## Wo Seiten liegen

Seiten gehören zu einem **Space** und stehen in der Seitenleiste unter **Seiten**. Ob die Navigation zuerst die Grids oder zuerst die Seiten zeigt, legen Sie in den [Space-Einstellungen](/spaces/navigation) fest.

## Weiter

* [Seite erstellen und bearbeiten](/seiten/seite-erstellen)
* [Blockübersicht](/seiten/bloecke)
* [Portal veröffentlichen](/seiten/portal-veroeffentlichen)
