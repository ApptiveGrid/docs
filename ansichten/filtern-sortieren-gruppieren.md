---
url: https://docs.apptivegrid.de/ansichten/filtern-sortieren-gruppieren.md
description: >-
  Einträge in einer Ansicht filtern, sortieren und gruppieren, temporär für sich
  selbst oder gespeichert für alle.
---

# Filtern, Sortieren, Gruppieren

Mit diesen drei Werkzeugen sehen Sie genau die Einträge, die Sie gerade brauchen, in der Reihenfolge, die zur Aufgabe passt. Sie probieren alles zuerst **temporär** aus, ohne die Ansicht für andere zu verändern. Was sich bewährt, speichern Sie in der Ansicht.

Alle drei gelten **nur für die aktuelle Ansicht**. Andere Ansichten desselben Grids bleiben unberührt.

| Werkzeug | Verfügbar in |
|---|---|
| **Filter** | allen Ansichtstypen |
| **Sortieren** | Tabelle, Kalender, Galerie, Liste, Zeitleiste |
| **Gruppieren** | Tabelle |

## Filtern

Ein Filter legt fest, welche Einträge sichtbar sind.

### Einen Filter anlegen

1. Klicken Sie in der Werkzeugleiste auf **Filter**.
2. Wählen Sie **Bedingung hinzufügen**.
3. Wählen Sie **Spalte**, **Operator** und **Wert**.

Beispiel: `Status` `ist` `Offen`.

Der Filter wirkt sofort, während Sie tippen. Die Schaltfläche **Filter** zeigt die Zahl der wirksamen Bedingungen. **Filter löschen** entfernt alle Bedingungen auf einmal.

![Der Filter einer Tabelle mit der Bedingung Status ist Bestätigt](/screenshots/de/ansichten/filtern-sortieren-gruppieren/filter.webp)

### Verfügbare Bedingungen

Welche Bedingungen zur Auswahl stehen, hängt vom Feldtyp ab:

| Bedingung | Verfügbar bei |
|---|---|
| ist / ist nicht | Text, Zahlen, Datum, Häkchen, Einzelauswahl, Eintrag verknüpfen, Benutzer, Gruppe |
| enthält / enthält nicht | textartigen Typen |
| kleiner als / größer als | Zahl, Kommazahl, Währung |
| vor / nach | Datum, Datum und Uhrzeit, Erstellt am |
| enthält eines von / enthält keines von / enthält alle von | Mehrfachauswahl, Mehrere Einträge verknüpfen, Gruppen |
| ist leer / ist nicht leer | allen Typen |

Die vollständige Zuordnung steht unter [Filterbedingungen](/referenz/filterbedingungen).

### Relative Werte

Bei Feldern vom Typ **Datum** wählen Sie unter **Art des Werts**, womit verglichen wird:

| Art des Werts | Bedeutung |
|---|---|
| **Genaues Datum** | ein festes Datum |
| **Heute**, **Morgen**, **Gestern** | der jeweilige Tag, bezogen auf den Tag, an dem die Ansicht geöffnet wird |
| **Tage her** | eine **Anzahl Tage** vor heute |
| **Tage ab heute** | eine **Anzahl Tage** nach heute |

So bleibt eine Ansicht wie „Diese Woche fällig“ jeden Tag aktuell, ohne dass jemand das Datum nachzieht.

Bei Feldern vom Typ **Benutzer** und **Erstellt von** vergleicht der Filter mit **Angemeldeter Nutzer**, also mit der Person, die die Ansicht gerade öffnet.

::: tip Persönliche Ansichten ohne Kopien
Die Bedingung `Zuständig` `ist` `Angemeldeter Nutzer` erzeugt eine Ansicht, die jeder Person ihre eigenen Einträge zeigt. Sie brauchen also keine Ansicht pro Teammitglied.
:::

Für Felder vom Typ **Gruppen** gibt es entsprechend **Gruppen des angemeldeten Nutzers**. → [Gruppen](/zusammenarbeit/gruppen#ansichten-nach-gruppen-filtern)

### Filtergruppen

Mehrere Bedingungen verknüpfen Sie über die Auswahl am Kopf des Filters:

* *Alle Bedingungen müssen zutreffen*
* *Mindestens eine Bedingung muss zutreffen*

Über **Gruppe hinzufügen** bilden Sie Untergruppen mit eigener Verknüpfung und damit Ausdrücke wie „A und (B oder C)“.

::: tip Bis zu drei Ebenen
*Gruppen lassen sich bis zu drei Ebenen tief verschachteln.* Das reicht auch für Regeln wie „A und (B oder (C und D))“.
:::

### Unvollständige Bedingungen

Eine Bedingung, der noch der Wert fehlt, bleibt im Filter stehen und wird übersprungen. Die übrigen Bedingungen wirken weiter. Der Hinweis dazu lautet:

> *Bedingungen ohne Wert wirken nicht und werden nicht gespeichert.*

### Gespeicherter und temporärer Filter

Es gibt zwei Arten:

| Art | Verhalten |
|---|---|
| **Gespeicherter Filter** | Teil der Ansicht. Gilt für alle, die diese Ansicht sehen, auch über geteilte Links. |
| **Temporärer Filter** | Gilt nur für Sie und zusätzlich zum gespeicherten Filter. Er wird nicht in der Ansicht gespeichert. |

Was Sie unter **Filter** eingeben, ist zunächst ein temporärer Filter. Der Hinweis im Filter lautet: *Temporäre Filter gelten zusätzlich zum gespeicherten Ansichtsfilter und werden nicht gespeichert.*

Der temporäre Filter steht in der Adresse der Seite. Er bleibt deshalb erhalten, wenn Sie die Seite neu laden oder die Adresse als Lesezeichen ablegen. Wechseln Sie in eine andere Ansicht, beginnt diese ohne temporären Filter.

Mit **Filter in der Ansicht speichern** wird aus dem temporären Filter der gespeicherte. Hat die Ansicht schon einen gespeicherten Filter, fragt ApptiveGrid nach:

| Auswahl | Wirkung |
|---|---|
| **Zum gespeicherten Filter hinzufügen** | Einträge müssen den gespeicherten Filter und die neuen Bedingungen erfüllen, so wie gerade angezeigt |
| **Gespeicherten Filter ersetzen** | es gelten nur die neuen Bedingungen |

Über **Gespeicherten Filter bearbeiten** laden Sie den gespeicherten Filter zum Ändern, über **Gespeicherten Filter entfernen** nehmen Sie ihn zurück.

Speichern kann, wer die Ansicht ändern darf. Mit der Rolle Leser filtern und sortieren Sie temporär.

::: tip Erst temporär probieren
Wenn Sie in einer Ansicht arbeiten, die auch Kolleginnen und Kollegen nutzen, bleiben Sie beim temporären Filter. Ein gespeicherter Filter ändert die Ansicht für alle.
:::

### Neue Einträge und der Filter

Legen Sie in einer gefilterten Tabelle einen Eintrag an, bleibt er sichtbar, auch wenn er nicht zum Filter passt. So können Sie ihn in Ruhe ausfüllen. Die Tabelle kennzeichnet ihn mit dem Hinweis *Nicht im aktuellen Filter* und zählt ihn in der Fußzeile gesondert, etwa *7 von 7 Einträgen + 1 neu*.

Der Eintrag ist in jedem Fall gespeichert. Sie finden ihn in einer Ansicht ohne diesen Filter wieder.

## Sortieren

Die Sortierung legt die Reihenfolge der Einträge fest.

1. Klicken Sie auf **Sortieren**.
2. Wählen Sie **Sortierung hinzufügen**, dann Feld und Richtung (**Aufsteigend** oder **Absteigend**).
3. Fügen Sie bei Bedarf weitere Kriterien hinzu. Bis zu fünf sind möglich.

Die Reihenfolge der Kriterien ist ihre Priorität: *Das erste Kriterium zählt am meisten; spätere ordnen Zeilen, die bis dahin gleich sind.*

Beispiel: zuerst nach `Priorität` absteigend, dann nach `Fällig am` aufsteigend.

::: tip Schneller in der Tabelle
In der Tabelle sortiert ein Klick auf eine Spaltenüberschrift nach dieser Spalte. Mit gedrückter Umschalttaste fügen Sie eine weitere Spalte zur Sortierung hinzu.
:::

Wie beim Filter gibt es eine temporäre und eine gespeicherte Sortierung:

> *Eine temporäre Sortierung ersetzt die gespeicherte, bis du sie entfernst oder in der Ansicht speicherst. Sie bleibt in der Adresse der Seite erhalten.*

**Sortierung in der Ansicht speichern** übernimmt sie für alle. Hat die Ansicht schon eine gespeicherte Sortierung, wählen Sie zwischen **Zur gespeicherten Sortierung hinzufügen** und **Gespeicherte Sortierung ersetzen**. Mit **Gespeicherte Sortierung bearbeiten** und **Gespeicherte Sortierung entfernen** ändern Sie sie später.

Bei einem Feld vom Typ **Geolokalisierung** können Sie unter **Entfernung zu** einen Ort angeben und nach der Entfernung zu ihm sortieren. Diese Sortierung gilt temporär.

In einer **Liste** mit manueller Reihenfolge gilt: *Jede Sortierung schaltet die manuelle Reihenfolge der Zeilen aus.*

## Gruppieren

Die Gruppierung bündelt die Einträge einer **Tabelle** nach den Werten eines Feldes. Jede Gruppe erhält eine Kopfzeile mit dem Wert und der Zahl ihrer Einträge und lässt sich ein- und ausklappen. Einträge ohne Wert stehen in der Gruppe **Kein Wert**.

1. Klicken Sie in der Werkzeugleiste auf **Gruppieren**.
2. Wählen Sie unter **Gruppieren nach** ein Feld.
3. Legen Sie die **Reihenfolge** der Gruppen fest: **Aufsteigend** oder **Absteigend**.

**Gruppierung entfernen** hebt sie wieder auf. Die Gruppierung wird in der Ansicht gespeichert und gilt damit für alle, die sie öffnen.

Besonders geeignet sind Felder vom Typ **Einzelauswahl**, **Häkchen**, **Benutzer** und **Eintrag verknüpfen**.

![Die Anmeldungen, gruppiert nach Status, mit der Anzahl der Zeilen je Gruppe](/screenshots/de/ansichten/filtern-sortieren-gruppieren/gruppiert.webp)

### Aggregate

In der Fußzeile jeder Gruppe können Sie je Spalte eine **Auswertung** einblenden:

| Auswertung | Bedeutung | Verfügbar bei |
|---|---|---|
| **Summe** | Summe aller Werte | Zahl, Kommazahl, Währung |
| **Durchschnitt** | Mittelwert | Zahl, Kommazahl, Währung |
| **Minimum** | kleinster Wert | Zahl, Kommazahl, Währung |
| **Maximum** | größter Wert | Zahl, Kommazahl, Währung |
| **Ausgefüllt** | Anzahl der Einträge mit Wert | allen Typen |
| **Leer** | Anzahl der Einträge ohne Wert | allen Typen |
| **Angehakt** | Anzahl der gesetzten Häkchen | Häkchen |
| **Nicht angehakt** | Anzahl der nicht gesetzten Häkchen | Häkchen |
| **Keine** | keine Auswertung | allen Typen |

Die Auswertung wählen Sie **direkt in der Fußzeile einer Gruppe** unter der jeweiligen Spalte.

::: tip Je Spalte eine eigene Auswertung
Die Einstellung gilt je Spalte. In einer nach Kunde gruppierten Tabelle zeigen Sie also gleichzeitig die **Summe** der Beträge, den **Durchschnitt** der Laufzeiten und unter **Ausgefüllt** die Zahl der Einträge mit Notiz.
:::

::: tip Auswertung ohne Diagramm
Gruppierung mit Summe ist ein schneller Weg zu einer Auswertung: „Umsatz je Kunde“ ist eine Gruppierung nach Kunde mit der Summe des Betragsfeldes.
:::

## Zusammenspiel

Die drei Werkzeuge wirken in dieser Reihenfolge:

1. **Filter** entscheidet, welche Einträge überhaupt dabei sind.
2. **Gruppierung** bündelt die verbleibenden Einträge. Die Tabelle ordnet sie dafür zuerst nach dem Gruppenfeld.
3. **Sortierung** ordnet innerhalb der Gruppen.

Auswertungen beziehen sich immer auf die **gefilterte** Menge.

## Weiter

* [Suche](/grids/suche): der Unterschied zwischen Suchen und Filtern
* [Spalten verwalten](/ansichten/spalten-verwalten)
* [Filterbedingungen](/referenz/filterbedingungen)
* [Ansicht teilen](/ansichten/ansicht-teilen)
