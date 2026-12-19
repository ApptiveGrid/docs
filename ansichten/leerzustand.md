---
url: https://docs.apptivegrid.de/ansichten/leerzustand.md
description: >-
  Icon, Titel und Untertitel ändern, die eine Ansicht zeigt, solange sie keine
  Einträge hat.
---

# Leerzustand anpassen

Eine Ansicht ohne Einträge muss nicht leer wirken. Mit einem eigenen Icon, Titel und Untertitel erklären Sie, was hier erscheinen wird oder dass gerade nichts zu tun ist.

Ohne eigene Angaben zeigt die Ansicht einen Standardtext. In der Tabelle lautet er:

> **Noch keine Einträge**
> *Dieses Grid hat Spalten, aber noch nichts drin. Lege den ersten Eintrag hier an, über ein Formular oder die API.*

Galerie, Liste und Zeitleiste zeigen *Keine Einträge*.

## Ändern

Öffnen Sie in der Werkzeugleiste **…** → **Leerer Zustand…**. Der Dialog erklärt: *Das zeigt diese Ansicht, solange sie keine Zeilen hat. Leere Teile behalten den Standard.*

| Feld | Wirkung |
|---|---|
| **Icon** | Das Symbol über dem Text. **Icon wählen…** öffnet die Auswahl, **Standard-Icon verwenden** stellt das Symbol des Ansichtstyps wieder her. |
| **Titel** | Die Überschrift |
| **Untertitel** | Der erklärende Text darunter |

Sie können auch nur einen Teil ändern, etwa nur den Titel.

Die Einstellung gilt **je Ansicht**. Andere Ansichten desselben Grids bleiben unberührt. Den Leerzustand sehen alle, die die Ansicht öffnen.

Einen eigenen Leerzustand gibt es für **Tabelle**, **Galerie**, **Liste** und **Zeitleiste**. Kanban, Kalender und Karte zeigen auch ohne Einträge ihre Spalten, ihr Kalenderblatt oder ihre Karte.

## Wann sich das lohnt

::: tip Besonders in geteilten Ansichten
„Noch keine Einträge“ ist für Sie verständlich. Wer eine [geteilte Ansicht](/ansichten/ansicht-teilen) oder ein [Portal](/seiten/portal-veroeffentlichen) öffnet, freut sich über eine Erklärung.

Zum Beispiel: „Für diesen Zeitraum liegen keine Buchungen vor.“ oder „Ihre Anfragen erscheinen hier, sobald sie bearbeitet wurden.“
:::

Weitere Fälle:

| Situation | Möglicher Text |
|---|---|
| Aufgabenansicht, alles erledigt | *Alles erledigt, nichts zu tun.* |
| Gefilterte Ansicht „Überfällig“ | *Keine überfälligen Vorgänge.* |
| Neues Grid im Aufbau | *Legen Sie hier den ersten Eintrag an.* |
| Geteilte Ansicht für Kunden | *Sobald Unterlagen vorliegen, erscheinen sie hier.* |

::: tip Ein leerer Zustand kann eine gute Nachricht sein
Bei gefilterten Ansichten bedeutet „keine Einträge“ oft, dass nichts zu tun ist. Formulieren Sie den Text entsprechend.
:::

## Leer heißt nicht immer leer

Bevor Sie den Text anpassen, lohnt ein Blick auf die Ursache:

| Ursache | Erkennbar an |
|---|---|
| Das Grid hat keine Einträge | Auch Ansichten ohne Filter sind leer |
| Der **gespeicherte Filter** der Ansicht lässt gerade keinen Eintrag durch | Die Schaltfläche **Filter** zeigt die Zahl der Bedingungen, **Gespeicherten Filter bearbeiten** zeigt sie im Einzelnen |
| Ein **temporärer Filter** ist aktiv | Die Ansicht meldet *Keine Einträge passen zum Filter* und bietet **Filter löschen** an |

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren#gespeicherter-und-temporarer-filter)

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
* [Portal veröffentlichen](/seiten/portal-veroeffentlichen)
