---
url: https://docs.apptivegrid.de/grids/felder.md
description: Felder eines Grids anlegen, umbenennen, im Typ ändern und löschen.
---

# Felder anlegen und ändern

Mit Feldern legen Sie fest, welche Angaben ein Grid festhält: den Namen eines Kunden, den Termin einer Veranstaltung, den Status einer Aufgabe. Ein **Feld** ist eine Spalte eines Grids. Anders als Filter oder Sortierung gehört es zum **ganzen Grid**: Name, Typ und Werte sind in allen Ansichten, Formularen und Flows dieselben.

## Feld anlegen

1. Klicken Sie am rechten Ende der Spaltenköpfe auf **+** (**Feld hinzufügen**). Dieselbe Schaltfläche finden Sie im Menü **Felder** der Ansicht.
2. Vergeben Sie einen **Name**.
3. Wählen Sie den **Typ**.
4. Konfigurieren Sie den Typ, falls er Einstellungen hat.
5. Bestätigen Sie mit **Feld hinzufügen**.

Solange Sie keinen eigenen Namen eintippen, schlägt ApptiveGrid einen vor: die Bezeichnung des gewählten Typs, bei einer Verknüpfung den Namen des Zielgrids.

Soll das Feld an einer bestimmten Stelle stehen, öffnen Sie das Menü eines Spaltenkopfs und wählen **Feld links einfügen** oder **Feld rechts einfügen**.

::: tip Neues Feld in anderen Ansichten
Das neue Feld erscheint in der Ansicht, in der Sie es anlegen. In den anderen Ansichten des Grids blenden Sie es bei Bedarf über **Felder** ein, siehe [Spalten verwalten](/ansichten/spalten-verwalten).
:::

→ [Spaltentypen-Referenz](/referenz/spaltentypen)

## Typen mit Einstellungen

Einige Typen fragen direkt unter der Typauswahl weitere Angaben ab:

| Typ | Einstellung |
|---|---|
| **Einzelauswahl**, **Mehrfachauswahl** | **Optionen**, dazu **Auch andere Werte zulassen** |
| **Währung** | **Währung** und **Dezimalstellen** |
| **Eintrag verknüpfen**, **Mehrere Einträge verknüpfen** | **Verknüpfen mit**: die Ansicht, aus der Einträge verknüpft werden |
| **Interne Verknüpfung** | **Erlaubte Ziele**: *Grid*, *Formular*, *Seite*, *Formular-Link* |
| **Button** | keine Auswahl; der Dialog erklärt, was die Zellen aufnehmen |
| **Wert übernehmen** | **Verknüpfungsfeld** und **Feld des verknüpften Grids** |
| **Summe berechnen** | **Verknüpfungsfeld (mehrere Einträge)** und **Feld des verknüpften Grids** |
| **Formel** | **Ausdruck** und **Ergebnistyp** |

Die Währung wählen Sie aus einer durchsuchbaren Liste (*Währung oder Code suchen*).

Mit dem Typ **Button** bekommt jede Zeile eine Schaltfläche, die ein Formular oder einen Flow für genau diesen Eintrag startet, etwa „Freigeben“ an einer Bestellung. Der Dialog erklärt dazu: *Jede Zelle hält einen Formular-Link oder einen Flow-Trigger dieses Spaces. Ein Klick auf den Button führt ihn mit dieser Zeile aus.* → [Flow per Button aus einem Eintrag starten](/grids/flow-button)

Mehr zu den Verknüpfungen unter [Grids verknüpfen](/grids/verknuepfungen), zu den drei rechnenden Typen unter [Berechnete Felder](/grids/berechnete-felder).

### Auswahloptionen

Unter **Optionen** tragen Sie die Auswahlmöglichkeiten ein, eine je Zeile. **Option hinzufügen** ergänzt eine weitere. Mit den Pfeilen neben einer Option schieben Sie sie nach oben oder unten.

**Auch andere Werte zulassen** erlaubt zusätzlich einen frei eingegebenen Wert. Bei der Eingabe erscheint dann das Feld *Sonstige Eingabe*.

Bei längeren Listen müssen Sie beim Ausfüllen nicht scrollen: Die Auswahl bietet dann ein Suchfeld (*Optionen durchsuchen*).

::: tip Reihenfolge bewusst festlegen
Die Optionen erscheinen überall in der Reihenfolge, die Sie hier festlegen. Ordnen Sie sie deshalb entlang Ihres Ablaufs, etwa „Offen", „In Arbeit", „Erledigt", statt alphabetisch. Im [Kanban-Board](/ansichten/kanban) wird jede Option eines Einzelauswahl-Felds eine Spalte.
:::

## Feld bearbeiten

Das Menü im Spaltenkopf bietet:

| Aktion | Wirkung |
|---|---|
| **Feld bearbeiten** | Öffnet den Dialog mit Name, Typ und den erweiterten Einstellungen |
| **Feld links einfügen**, **Feld rechts einfügen** | Legt ein neues Feld neben dieser Spalte an |
| **Nach links**, **Nach rechts** | Verschiebt die Spalte in dieser Ansicht |
| **In dieser Ansicht ausblenden** | Blendet die Spalte aus, die Werte bleiben erhalten |
| **Feld löschen** | Entfernt das Feld mit allen Werten |

Alles Optionale liegt im Dialog unter **Erweiterte Einstellungen**: **Beschreibung**, **Startwert** und **Schlüssel**, beim Bearbeiten zusätzlich die **Technische ID** des Feldes. Die Überschrift des Bereichs zeigt, wie viele dieser Angaben gesetzt sind.

![Der Dialog Feld bearbeiten für eine Einzelauswahl mit ihren Optionen](/screenshots/de/grids/felder/feld-bearbeiten.webp)

### Umbenennen

Ändern Sie im Dialog den **Name** und speichern Sie. Ansichten, Formulare und Flows arbeiten mit dem umbenannten Feld weiter.

Ist der Name im Grid schon vergeben, meldet der Dialog: *Ein Feld mit diesem Namen gibt es schon.* Bei zu langen Namen: *Höchstens {max} Zeichen.*

### Beschreibung

Die **Beschreibung** erklärt, was in das Feld gehört. Der Dialog sagt, wo sie erscheint: *Wird als Tooltip am Spaltennamen angezeigt.*

::: tip Ein Satz spart viele Rückfragen
Gerade bei Feldern, die mehrere Menschen pflegen, hilft eine kurze Erklärung: „Bitte mit Ländervorwahl, z. B. +49…".
:::

### Startwert

Mit einem **Startwert** beginnt jede neue Zeile in diesem Feld mit einem vorgegebenen Wert. So muss niemand bei jeder neuen Aufgabe den Status „Offen“ auswählen oder bei jeder Bestellung die übliche Menge eintippen. Neue Einträge sind sofort vollständig, und Filter wie „Status ist Offen“ greifen vom ersten Moment an.

Sie legen den Startwert im Felddialog unter **Erweiterte Einstellungen** fest, beim Anlegen eines Feldes ebenso wie beim Bearbeiten. Er gilt nur für neue Zeilen. Der Dialog sagt das jeweils dazu:

| Situation | Hinweis im Dialog |
|---|---|
| Neues Feld | *Für neue Zeilen. Bestehende Zeilen bleiben leer.* |
| Bestehendes Feld | *Für neue Zeilen. Bestehende Werte bleiben erhalten.* |

Den Startwert bekommt jede neue Zeile, gleich ob sie in einer Ansicht, über ein Formular oder durch einen Flow entsteht. Legen Sie einen Eintrag selbst an, steht der Startwert schon im Feld, und Sie können ihn für diesen Eintrag ändern oder leeren. Mit **Startwert entfernen** beginnen neue Zeilen wieder leer.

* Berechnete Typen (**Wert übernehmen**, **Summe berechnen**, **Formel**) sowie **Erstellt von** und **Erstellt am** haben keinen Startwert, denn ihren Wert setzt ApptiveGrid selbst.
* Für **Dateien** und **Unterschrift** legen Sie den Startwert fest, sobald das Feld angelegt ist: Öffnen Sie es dazu mit **Feld bearbeiten**.
* Ändern Sie den Typ eines Feldes, übernimmt ApptiveGrid den Startwert mit. Der Dialog erklärt: *Der Startwert wird in den neuen Typ umgewandelt. Du kannst ihn ändern, sobald der Typ gespeichert ist.*

### Feldkey

Ein **Key** ist ein zusätzlicher, lesbarer Bezeichner eines Feldes, unabhängig von seinem Namen. In der Anwendung heißt er **Schlüssel**. Sie tragen ihn im Felddialog unter **Erweiterte Einstellungen** ein. Der Hinweis dort lautet *Für API und Formularlinks.*

Gebraucht wird er dort, wo etwas außerhalb des Grids ein bestimmtes Feld ansprechen soll, ohne sich auf den Namen zu verlassen: in der [Programmierschnittstelle](/integrationen/api-zugangsdaten), beim Vorbelegen von Formularen und in [ApptiveTeams](/apptiveteams/team-space).

Alle Schlüssel eines Grids pflegen Sie in einem Schritt: Öffnen Sie in der Seitenleiste das Menü **…** in der Zeile des Grids und wählen Sie **Feldschlüssel bearbeiten…**. Der Dialog erklärt:

> *Schlüssel sind kurze Kennungen für die API und zum Vorbelegen von Formularen. Lass einen Schlüssel leer, um ihn zu entfernen.*

**Fehlende Schlüssel erzeugen** füllt die leeren Zeilen mit Vorschlägen. Jeder Schlüssel ist im Grid eindeutig, sonst meldet der Dialog: *Ein anderes Feld verwendet diesen Schlüssel.*

Die **Technische ID** im Felddialog ist die feste Kennung des Feldes. Sie lässt sich mit einem Klick kopieren, etwa für eine [Formel](/grids/berechnete-felder#formel), die Felder über ihre ID anspricht.

::: tip Namen sind für Menschen, Keys für Systeme
Weil Name und Key getrennt sind, können Sie eine Spalte jederzeit umbenennen, während eine angebundene App oder Schnittstelle unverändert weiterarbeitet. Vergeben Sie Keys deshalb bewusst und lassen Sie sie danach stabil.
:::

### Typ ändern

Beim Typwechsel wandelt ApptiveGrid die vorhandenen Werte um, wo das möglich ist. Der Hinweis im Dialog lautet:

> *Beim Typwechsel werden die Werte umgewandelt, wo das möglich ist. Gingen dabei Werte verloren, entscheidest du, was mit ihnen passiert.*

Passen Werte nicht zum neuen Typ, fragt ApptiveGrid vor der Änderung nach und nennt die Zahl der betroffenen Werte:

> *{n} Werte passen nicht zum neuen Typ. Was soll mit ihnen passieren?*

Sie wählen dann, wie mit diesen Werten umgegangen wird, je nach Typ etwa **Unpassende Einträge weglassen**, **Zahl am Textanfang behalten** oder **Werte leeren**, und bestätigen mit **Typ ändern**. Wird aus Text eine Zahl oder umgekehrt, legen Sie zusätzlich das **Dezimaltrennzeichen** fest.

::: tip Sicherung bei großen Umstellungen
Stellen Sie eine gefüllte Spalte grundlegend um, ziehen Sie vorher einen [CSV-Export](/grids/csv-export). So bleibt der alte Stand greifbar.
:::

Typische Fälle:

| Änderung | Ergebnis |
|---|---|
| Text → Zahl | Für nicht-numerische Werte fragt ApptiveGrid nach |
| Text → Einzelauswahl | Für Werte ohne passende Option fragt ApptiveGrid nach |
| Zahl → Text | Die Zahlen werden als Text geschrieben |
| Beliebig → Verknüpfung | Die Werte passen in aller Regel nicht; ApptiveGrid fragt nach |

Verwendet ein Filter das Feld, meldet ApptiveGrid:

> *Änderung nicht möglich: Ein Filter verwendet dieses Feld.*

Entfernen Sie den Filter und ändern Sie dann den Typ. Der Filter kann in **jeder** Ansicht des Grids liegen, nicht nur in der geöffneten.

## Feld löschen

Wählen Sie im Menü des Spaltenkopfs **Feld löschen**. ApptiveGrid fragt nach (*Feld „{field}" löschen?*) und erklärt die Folge:

> *Das Feld und alle seine Werte werden aus dem Grid entfernt. Das lässt sich nicht rückgängig machen.*

::: warning Vor dem Löschen prüfen
Schauen Sie nach, ob das Feld noch gebraucht wird:

* in **Filtern, Sortierungen, Gruppierungen** einer Ansicht
* in **Formularen**
* in **Flows**
* in **berechneten Feldern**, die ihren Wert aus diesem Feld beziehen
* in **Seiten**

Greift noch etwas auf das Feld zu, kann ApptiveGrid mit *Löschen nicht möglich* antworten und nennt, wo das Feld referenziert wird. Lösen Sie diesen Bezug zuerst.
:::

## Feld ausblenden statt löschen

::: tip Die sicherere Alternative
Wird ein Feld nicht mehr gebraucht, aber die alten Werte sollen erhalten bleiben, wählen Sie im Menü des Spaltenkopfs **In dieser Ansicht ausblenden**, statt es zu löschen. Die Daten bleiben verfügbar, die Tabelle wird trotzdem übersichtlich.

→ [Spalten verwalten](/ansichten/spalten-verwalten)
:::

## Weiter

* [Spaltentypen-Referenz](/referenz/spaltentypen)
* [Grids verknüpfen](/grids/verknuepfungen)
* [Berechnete Felder](/grids/berechnete-felder)
