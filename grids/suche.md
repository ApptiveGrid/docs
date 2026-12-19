---
url: https://docs.apptivegrid.de/grids/suche.md
description: >-
  Einträge, Grids und Seiten in ApptiveGrid finden, über die Suche und über
  Filter.
---

# Suche

Mit der Suche kommen Sie ohne Umweg zu dem, was Sie brauchen: einem Kunden, einer Auftragsnummer, einem Grid oder einer Seite. Sie tippen einen Begriff, wählen einen Treffer und sind dort.

## Suche

In einem Space steht die Suche in der Kopfleiste (**Space durchsuchen**, Feld *Suchen…*). Mit **Strg+K** oder **⌘K** öffnen Sie sie von überall im Space.

Die Suche findet *Tabellen, Seiten und Einträge*:

| Treffer | Was passiert bei der Auswahl |
|---|---|
| **Tabellen und Seiten**, deren Name den Begriff enthält | Das Grid oder die Seite öffnet sich |
| **Einträge**, gruppiert nach ihrem Grid | Der Eintrag öffnet sich in der [Detailansicht](/grids/eintraege#in-der-detailansicht), die aktuelle Seite bleibt dahinter stehen |

Mit den Pfeiltasten wählen Sie einen Treffer, mit Enter öffnen Sie ihn. Hat ein Grid mehr Treffer, als die Übersicht zeigt, führt **Alle {Anzahl} in {Grid} anzeigen** zur vollständigen Liste dieses Grids. Dort lädt **Mehr laden ({angezeigt} von {gesamt})** weitere nach.

Ohne Treffer erscheint *Keine Ergebnisse für „{Begriff}“*.

## Suchen oder filtern?

Beides führt zu Einträgen, aber sie leisten Unterschiedliches:

| | Suche | [Filter](/ansichten/filtern-sortieren-gruppieren) |
|---|---|---|
| Zweck | Etwas Bestimmtes finden | Eine Teilmenge dauerhaft zeigen |
| Dauer | Einmalig | Teil der Ansicht |
| Gilt für | Sie | alle, die die Ansicht sehen |
| Genauigkeit | Freitext | Bedingung je Feld |

::: tip Faustregel
**Suche**, wenn Sie einen konkreten Eintrag suchen und dessen Namen oder einen Wert kennen.
**Filter**, wenn Sie regelmäßig mit derselben Teilmenge arbeiten.

Brauchen Sie eine Teilmenge nur kurz, ohne die Ansicht für andere zu verändern, nehmen Sie den **temporären Filter**. Die Anwendung erklärt ihn so: *Temporäre Filter gelten zusätzlich zum gespeicherten Ansichtsfilter und werden nicht gespeichert.*
:::

## Innerhalb einer Ansicht suchen

Die Werkzeugleiste einer Ansicht hat eine eigene Schaltfläche **Suchen**. Sie öffnet dieselbe Suche, eingegrenzt auf die Einträge dieser Ansicht. Der gespeicherte Filter der Ansicht gilt dabei weiter, Sie suchen also innerhalb der bereits eingegrenzten Menge. Von dort wechseln Sie mit einem Schritt zurück zur Suche im ganzen Space.

::: tip Zweistufig vorgehen
Erst über den Filter grob eingrenzen, dann in der Ansicht suchen. Bei großen Grids ist das schneller und präziser als eine Freitextsuche über alles.
:::

## Suche in Portalen

Bei einer in eine [Seite](/seiten/was-sind-seiten) eingebetteten Ansicht steuern Sie über die Blockeinstellung **Suche anzeigen**, ob Besucher suchen dürfen. Ebenso **Filter anzeigen**.

::: tip Für Portale mit vielen Einträgen einschalten
In einem Portal mit vielen Einträgen finden Besucher mit einem Suchfeld deutlich schneller, was sie brauchen. Beide Optionen ändern nichts an den Zugriffsrechten: Sie erlauben nur, die ohnehin sichtbaren Daten zu durchsuchen.
:::

→ [Ansichten und Auswertungen einbetten](/seiten/auswertungen)

## Einen Eintrag über sein Feld finden

Bei Feldern vom Typ **Eintrag verknüpfen** und **Mehrere Einträge verknüpfen** gibt es eine eigene Suche in der Auswahl der Einträge. Ohne Treffer erscheint *Kein Eintrag passt zu deiner Suche.*

::: warning Die Zielansicht bestimmt die Auswahl
Die Auswahl zeigt die Einträge der **Ansicht**, die bei der Verknüpfung hinterlegt ist. Ist diese gefiltert, stehen nur die Einträge zur Wahl, die der Filter durchlässt.

Wenn ein bekannter Eintrag nicht erscheint, prüfen Sie zuerst den Filter der Zielansicht. → [Grids verknüpfen](/grids/verknuepfungen)
:::

## Spaces durchsuchen

Die Space-Übersicht hat eine eigene Suche (*Spaces suchen*), die Space-Namen durchsucht, nicht deren Inhalte. Passt kein Name, erscheint *Kein Space passt zu "{Begriff}".*

→ [Space anlegen](/spaces/space-anlegen)

## Weiter

* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
* [Einträge anlegen und bearbeiten](/grids/eintraege)
* [Grids verknüpfen](/grids/verknuepfungen)
