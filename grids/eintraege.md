---
url: https://docs.apptivegrid.de/grids/eintraege.md
description: Einträge in einem Grid erfassen, ändern, teilen und drucken.
---

# Einträge anlegen und bearbeiten

Ein **Eintrag** ist eine Zeile in einem Grid: ein Kunde, ein Auftrag, ein Gerät. Sie erfassen Einträge direkt in der Tabelle oder in einer übersichtlichen Detailansicht, in der alle Felder untereinander stehen.

## Anlegen

Mehrere Wege führen zu einem neuen Eintrag:

| Weg | Wann sinnvoll |
|---|---|
| **Neu** in der Werkzeugleiste der Ansicht | Wenn mehrere Felder zu füllen sind. Der Dialog **Eintrag erstellen** zeigt die Felder untereinander, angelegt wird erst mit **Eintrag erstellen**. |
| **Eintrag hinzufügen** am unteren Rand der Tabelle | Für schnelle Ergänzungen. Es entsteht sofort eine leere Zeile, die Sie direkt ausfüllen. |
| Über ein [Formular](/formulare/formular-erstellen) | Wenn andere Personen Daten liefern |
| Über einen [Flow](/flows/aktionen) | Wenn Einträge automatisch entstehen |
| Über den [CSV-Import](/grids/csv-import) | Wenn die Daten bereits in einer Datei vorliegen |

::: tip Schneller mit der Tastatur
Im Dialog **Eintrag erstellen** gilt: *Strg/⌘+Enter erstellt den Eintrag*.
:::

Ein Eintrag, den Sie in der Tabelle anlegen, bleibt dort sichtbar, auch wenn er nicht zum Filter der Ansicht passt. So können Sie ihn in Ruhe ausfüllen. Die Tabelle kennzeichnet ihn mit *Nicht im aktuellen Filter*.

::: warning Neue Einträge lösen Flows aus
Hängt ein Flow mit dem Auslöser *Neuer Eintrag* an diesem Grid, startet er bei **jedem** neuen Eintrag, unabhängig davon, auf welchem Weg er entstanden ist.

Das gilt auch beim [CSV-Import](/grids/csv-import): Jede importierte Zeile ist ein neuer Eintrag.
:::

## Bearbeiten

### In der Tabelle

Ein Doppelklick auf eine Zelle macht sie bearbeitbar. Mit der Tastatur geht es ebenso. Die Tabelle nennt die Tasten am unteren Rand:

> *Enter oder F2 bearbeitet, Escape bricht ab, Tab und Enter speichern*

In Text- und Zahlenfeldern können Sie auch einfach lostippen. Änderungen werden sofort gespeichert, einen eigenen Speichern-Knopf braucht es in der Tabelle nicht.

Für längere Texte öffnet **Umschalt+Enter** ein größeres Eingabefeld. Dort fügt Enter eine Zeile ein, Strg+Enter oder ⌘+Enter speichert.

::: tip Frühere Werte zurückholen
Haben Sie eine Zelle überschrieben, zeigt der [Versionsverlauf](/grids/versionsverlauf) den früheren Wert und stellt ihn auf Wunsch wieder her.
:::

### In der Detailansicht

Die Detailansicht zeigt einen Eintrag mit seinen Feldern untereinander. Sie öffnen sie über **Öffnen**, das erscheint, wenn Sie mit der Maus über eine Zeile fahren, oder über das Zeilenmenü (…) mit **Zeile bearbeiten**.

Der Titel ist der Name des Eintrags. Änderungen übernehmen Sie hier mit **Speichern**, mit **Abbrechen** schließen Sie ohne zu speichern. Berechnete Felder wie Formeln sehen Sie mit ihrem aktuellen Wert.

| Funktion | So geht es |
|---|---|
| Durch Einträge blättern | **Vorheriger Eintrag** und **Nächster Eintrag** unten links, oder Alt+Bild auf und Alt+Bild ab. Die Anzeige *{Position} von {Gesamt}* zeigt, wo Sie stehen. |
| Mehr Platz | **Vollbild** |
| Tabelle im Blick behalten | **Als Seitenleiste anzeigen** legt den Eintrag an den rechten Rand, die Ansicht dahinter bleibt bedienbar. **Als Dialog anzeigen** wechselt zurück. Die Seitenleiste gibt es in ausreichend breiten Fenstern. |
| Verlauf einsehen | **Verlauf**, siehe [Versionsverlauf](/grids/versionsverlauf) |
| Teilen, drucken, Link kopieren, löschen | Menü **Weitere Aktionen für diesen Eintrag** |

Wechseln Sie zu einem anderen Eintrag, obwohl Änderungen noch nicht gespeichert sind, fragt ApptiveGrid nach (*Nicht gespeicherte Änderungen*). Zur Wahl stehen **Weiter bearbeiten**, **Änderungen verwerfen** und **Speichern und weiter**.

::: tip Die Detailansicht zeigt die Felder der Ansicht
Felder, die in der Ansicht ausgeblendet sind, erscheinen auch in der Detailansicht nicht. Sie sind weiterhin vorhanden. Um ein solches Feld zu bearbeiten, blenden Sie es über **Felder** wieder ein oder wechseln Sie in eine Ansicht, die es zeigt. → [Spalten verwalten](/ansichten/spalten-verwalten)
:::

![Ein Eintrag in der Detailansicht mit allen Feldern](/screenshots/de/grids/eintraege/eintrag-oeffnen.webp)

### Direkt aus einem Feld handeln

In der Detailansicht bieten einige Felder neben ihrem Namen passende Aktionen an:

| Feldtyp | Aktion |
|---|---|
| E-Mail | E-Mail schreiben |
| Telefon | Anrufen |
| Weblink | Link öffnen, QR-Code anzeigen |
| Adresse, Geolokalisierung | In Karte anzeigen |
| alle genannten | Wert kopieren |

So rufen Sie etwa einen Ansprechpartner direkt aus dem Eintrag an oder öffnen die Lieferadresse in der Kartenanwendung Ihres Geräts.

## Layout des Eintrags anpassen

Ein Eintrag zeigt seine Felder zunächst in der Reihenfolge der Tabelle. Mit einem eigenen Layout ordnen Sie sie so an, wie Ihr Team arbeitet: im Grid „Aufträge“ etwa oben Kunde und Ansprechpartner in zwei Spalten, darunter eine Überschrift „Termin“ mit Datum und Status, am Ende ein kurzer Text mit Hinweisen zur Erfassung. Wer einen Eintrag öffnet, findet so sofort, was er braucht. Die Anwendung beschreibt es so:

> *Ordne an, wie ein Eintrag aussieht: Abschnitte, Text, Spalten und die Felder. Änderungen werden direkt gespeichert.*

Das Layout gilt für die Einträge des Grids in der Detailansicht und beim Anlegen im Dialog **Eintrag erstellen**. Felder, die eine Ansicht ausblendet, bleiben dort auch im eigenen Layout ausgeblendet.

::: tip Wer das Layout anpasst
Den Menüpunkt **Layout des Eintrags anpassen…** sehen der Eigentümer und Admins des Spaces. Leser und Bearbeiter arbeiten mit dem Layout, ändern es aber nicht. → [Rollen](/zusammenarbeit/rollen)
:::

### Layout öffnen

1. Öffnen Sie einen Eintrag in der Detailansicht und wählen Sie im Menü **Weitere Aktionen für diesen Eintrag** den Punkt **Layout des Eintrags anpassen…**. Denselben Punkt finden Sie im Menü (…) des Grids in der Seitenleiste.
2. Beim ersten Mal fragt ApptiveGrid nach (*Layout des Eintrags anpassen?*) und erklärt: *Das Layout folgt dann nicht mehr den Feldern. Ein Feld, das du später anlegst, erscheint im Eintrag erst, wenn du es über „Feld hinzufügen“ unter dem Eintrag ins Layout nimmst.* Bestätigen Sie mit **Anpassen**.
3. Am rechten Rand öffnet sich **Layout des Eintrags**. Mit **Fertig** schließen Sie es wieder. Gespeichert ist da bereits alles.

### Layout gestalten

Sie gestalten das Layout mit demselben Editor wie eine [Seite](/seiten/seite-erstellen):

| Ziel | So geht es |
|---|---|
| Felder anordnen | Felder an die gewünschte Stelle ziehen, auch nebeneinander in [Spalten](/seiten/layout-bloecke) |
| Gliedern und erklären | Überschriften, Text und Spalten über das „+“ neben einem Block einfügen → [Blockübersicht](/seiten/bloecke) |
| Ein Feld wieder aufnehmen | In der Blockauswahl stehen die Felder, die im Layout fehlen, ganz oben in der Gruppe **Felder** |
| Beschriftung ändern | direkt in der Beschriftung über dem Feld tippen |
| Pflichtfeld festlegen | **Pflichtfeld** im Menü des Blocks, wie bei den [Eingabeblöcken](/seiten/eingabebloecke#gemeinsame-einstellungen) |
| Ergebnis prüfen | **Vorschau**, wahlweise **Desktop** oder **Mobil** |
| Mehr Platz | **Vollbild** |

Werte tragen Sie hier nicht ein. Das Layout beschreibt nur, wie jeder Eintrag aussieht.

::: tip Pflichtfelder im Layout
Markieren Sie im Layout ein Feld als **Pflichtfeld**, speichert die Detailansicht einen Eintrag erst, wenn dieses Feld ausgefüllt ist. Sonst erscheint *Dieses Feld ist erforderlich.* So fehlt etwa bei keinem Auftrag mehr der Termin.
:::

### Neue Felder ins Layout nehmen

Ein angepasstes Layout folgt nicht mehr automatisch den Feldern. Ein Feld, das Sie später anlegen, nehmen Sie selbst auf. Dafür öffnet **Feld hinzufügen** unter dem Eintrag ein Menü:

| Eintrag | Wirkung |
|---|---|
| **Nicht im Layout** | listet die Felder, die im Layout fehlen. Ein Klick setzt das Feld ans Ende des Layouts. Fehlt keines, steht dort *Alle Felder sind im Layout.* |
| **Neues Feld…** | legt ein neues Feld an und nimmt es gleich ins Layout auf |
| **Layout des Eintrags anpassen…** | öffnet das Layout, um das Feld an die passende Stelle zu ziehen |

### Auf Standard zurücksetzen

Im **Layout-Menü** (…) oben im Layout wählen Sie **Auf Standard zurücksetzen**. ApptiveGrid fragt nach (*Layout des Eintrags zurücksetzen?*): *Dein Layout wird gelöscht. Einträge zeigen wieder alle Felder in der Reihenfolge der Tabelle.* Mit **Zurücksetzen** bestätigen Sie.

## Änderung planen

Manche Änderungen sollen erst später gelten: ein neuer Preis ab dem Monatsersten, ein Statuswechsel zum Projektstart, eine neue Zuständigkeit ab nächster Woche. Statt sich den Termin zu merken, tragen Sie die Werte schon heute ein und lassen ApptiveGrid sie zum gewünschten Zeitpunkt speichern.

1. Öffnen Sie den Eintrag in der Detailansicht und ändern Sie die gewünschten Felder.

2. Öffnen Sie das Menü neben **Speichern** (**Weitere Optionen**) und wählen Sie **Änderung planen…**.

3. Legen Sie unter **Wann?** den Zeitpunkt fest. Zur Wahl stehen Vorgaben und ein eigener Zeitpunkt:

   | Vorgabe | Bedeutung |
   |---|---|
   | **Morgen** | der folgende Tag |
   | **Nächster Montag** | der Beginn der kommenden Woche |
   | **1. des nächsten Monats** | der Monatswechsel |
   | **Eigener Zeitpunkt** | Datum und Uhrzeit frei wählen. Der Zeitpunkt muss in der Zukunft liegen. |

4. Prüfen Sie unter **Diese Felder werden geändert**, was geplant wird, und bestätigen Sie mit **Planen**.

Der Dialog fasst es so zusammen:

> *Die Änderungen werden zur gewählten Zeit gespeichert. Bis dahin bleibt der Eintrag, wie er ist.*

### Geplante Änderungen einsehen und zurücknehmen

Ein Eintrag mit geplanten Änderungen zeigt in der Detailansicht über den Feldern einen Hinweis, etwa *2 geplante Änderungen*. Aufgeklappt nennt er je Änderung den Zeitpunkt, wer sie geplant hat und welche Felder welchen Wert erhalten.

Mit **Zurücknehmen** heben Sie eine geplante Änderung wieder auf. ApptiveGrid fragt nach (*Diese Änderung zurücknehmen?*) und erklärt: *Die geplante Änderung wird nicht gespeichert. Der Eintrag bleibt, wie er ist.*

Einen Überblick über alle geplanten Änderungen eines Grids erhalten Sie im Menü der Ansicht (…) unter **Geplante Änderungen**. Für den ganzen Space gibt es den Reiter **Geplante Änderungen** in den [Space-Einstellungen](/spaces/einstellungen#geplante-anderungen).

::: warning Tarifabhängig
Die Anwendung weist darauf hin: *Geplante Änderungen gehören zum Pro-Plan. Wechsle auf Pro, um Änderungen zu einem späteren Zeitpunkt zu speichern.*
:::

## Emoticon-Kurzbefehle

In Textfeldern und in Feldern vom Typ **Formatierter Text** werden einige Zeichenfolgen beim Tippen automatisch durch ein Symbol ersetzt:

| Eingabe | Wird zu |
|---|---|
| `(/)` | ✅ |
| `(x)` oder `(×)` | ❌ |
| `(!)` | ❗ |
| `(?)` | ❓ |
| `(Y)` oder `(y)` | 👍 |
| `(N)` oder `(n)` | 👎 |

Die Ersetzung greift nur, wenn der Kurzbefehl **am Anfang oder nach einem Leerzeichen** steht und ein Leerzeichen, ein Zeilenumbruch oder das Ende der Eingabe folgt. Text wie `Version(x)` bleibt also unverändert.

::: tip Nützlich für Statusspalten
Für kurze Vermerke wie erledigt, offen oder Rückfrage sind die Symbole auf einen Blick erfassbar und brauchen keine eigene Auswahlspalte.

Für auswertbare Zustände ist ein Feld vom Typ **Einzelauswahl** oder **Häkchen** die bessere Wahl: Danach lässt sich filtern und gruppieren.
:::

## Gesperrte und schreibgeschützte Felder

Manche Felder lassen sich nicht bearbeiten:

| Grund | Erkennbar an |
|---|---|
| **Berechneter Typ**: Wert übernehmen, Summe berechnen, Formel | Der Wert wird von ApptiveGrid berechnet und nur angezeigt |
| **Automatisches Feld**: Erstellt am, Erstellt von | Der Wert wird beim Anlegen gesetzt und nur angezeigt |
| **In dieser Ansicht gesperrt** | Hinweis *Spalte ist in dieser Ansicht gesperrt* |
| **Rolle ohne Schreibrecht** | Als Leser sehen Sie die Werte, ohne sie zu ändern. → [Rollen](/zusammenarbeit/rollen) |

## Wenn ein Eintrag verschwindet

Eine Ansicht zeigt nur die Einträge, die zu ihrem Filter passen. Ändern Sie einen Eintrag so, dass er die Bedingung nicht mehr erfüllt, gehört er nicht mehr zu dieser Ansicht.

::: tip Der Eintrag ist nicht weg
Er erfüllt nur die Filterbedingung nicht mehr. In einer ungefilterten Ansicht ist er vorhanden. Das passiert typischerweise, wenn man in einer Ansicht „Offene Aufgaben“ den Status auf `Erledigt` setzt.
:::

## Einen Eintrag teilen

Über **Eintrag teilen** im Zeilenmenü oder in der Detailansicht erzeugen Sie einen Bearbeitungslink, über den eine Person **genau diesen** Eintrag bearbeiten kann. Die Anwendung beschreibt es so:

> *Ein Bearbeitungslink öffnet ein Formular mit den Werten dieses Eintrags. Wer es absendet, ändert den Eintrag.*

1. Wählen Sie unter **Neuer Bearbeitungslink** das Formular und geben Sie dem Link einen Namen.
2. Klicken Sie auf **Bearbeitungslink erstellen**.
3. Geben Sie die Adresse weiter: **Adresse kopieren**, **Öffnen** oder als **QR-Code**.

Voraussetzung ist ein Formular auf diesem Grid. Fehlt es, weist der Dialog darauf hin: *Dieses Grid hat noch kein Formular. Erstelle zuerst ein Formular, dann kannst du Einträge darüber teilen.* Wie viele Links Sie anlegen können, hängt vom Tarif ab.

::: tip Rückmeldungen einholen ohne Zugriff zu geben
So lassen Sie Externe einen einzelnen Datensatz ergänzen oder korrigieren, ohne sie in den [Space einzuladen](/zusammenarbeit/personen-einladen) und ohne dass sie andere Einträge sehen.
:::

→ [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten)

Für Kolleginnen und Kollegen mit Zugriff auf den Space genügt **Link kopieren**: Der Link öffnet den Eintrag direkt in ApptiveGrid.

## Einen Eintrag drucken

**Eintrag drucken** im Zeilenmenü oder in der Detailansicht öffnet den Eintrag in einer Druckansicht in einem neuen Tab. Sie zeigt die Felder der Ansicht untereinander, Bilder und Unterschriften als Bild. Der Druckdialog des Browsers öffnet sich von selbst.

## Grenzen

::: warning Anzahl der Einträge je Grid ist tarifabhängig
Ist die Grenze erreicht, ist **Eintrag hinzufügen** gesperrt, und ApptiveGrid weist darauf hin: *Das Limit an Einträgen pro Grid ist erreicht. Wechsle in einen höheren Plan, um weitere hinzuzufügen.*
:::

## Weiter

* [Suche](/grids/suche): Einträge wiederfinden
* [Einträge löschen](/grids/eintraege-loeschen)
* [Versionsverlauf](/grids/versionsverlauf)
* [Felder anlegen und ändern](/grids/felder)
