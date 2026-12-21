---
url: https://docs.apptivegrid.de/grids/berechnete-felder.md
description: Wert übernehmen, Summe berechnen und Formel. Abgeleitete Werte in ApptiveGrid.
---

# Berechnete Felder

Berechnete Felder halten Angaben aktuell, ohne dass jemand sie pflegt: das Datum der Veranstaltung in jeder Anmeldung, die Summe aller Positionen einer Rechnung, den Bruttobetrag zu einem Nettopreis. Drei Spaltentypen berechnen ihren Wert selbst:

| Typ | Woraus |
|---|---|
| **Wert übernehmen** | einem verknüpften Eintrag |
| **Summe berechnen** | mehreren verknüpften Einträgen |
| **Formel** | einem Ausdruck |

Bei allen dreien steht im Felddialog der Hinweis *Werte dieses Typs berechnet ApptiveGrid.* Die Werte lassen sich deshalb nicht von Hand eintragen und werden in Formularen nicht abgefragt.

::: tip Zwei bauen auf einer Verknüpfung auf
*Wert übernehmen* und *Summe berechnen* lesen aus verknüpften Einträgen. Legen Sie deshalb zuerst die Verknüpfung an, siehe [Grids verknüpfen](/grids/verknuepfungen). Fehlt sie, erinnert der Dialog daran: *Leg zuerst ein Verknüpfungsfeld in diesem Grid an.*
:::

***

## Wert übernehmen

Holt einen Wert aus einem verknüpften Eintrag in das aktuelle Grid.

**Beispiel:** Das Grid „Anmeldungen" verweist über *Eintrag verknüpfen* auf „Veranstaltungen". Mit *Wert übernehmen* holen Sie das Veranstaltungsdatum direkt in die Anmeldung.

**Einstellungen:**

| Einstellung | Bedeutung |
|---|---|
| **Verknüpfungsfeld** | Welches Verknüpfungsfeld des Grids verwendet wird |
| **Feld des verknüpften Grids** | Welches Feld aus dem verknüpften Eintrag geholt wird |

Der Wert wird laufend aus dem verknüpften Eintrag gelesen. Ändert sich das Datum in „Veranstaltungen", zeigen alle Anmeldungen das neue Datum.

::: tip Statt zu kopieren, übernehmen
Wer wiederkehrende Werte in beide Grids schreibt, pflegt sie doppelt. *Wert übernehmen* zeigt die Angabe überall an, gepflegt wird sie nur an einer Stelle.
:::

::: tip Übernommene Werte sind filterbar
Ein über *Eintrag verknüpfen* übernommenes Datum lässt sich filtern wie ein normales Datumsfeld. Damit bauen Sie eine Ansicht „Anmeldungen für kommende Veranstaltungen", ohne das Datum doppelt zu pflegen.
:::

***

## Summe berechnen

Summiert ein Zahlenfeld über alle verknüpften Einträge.

**Beispiel:** Das Grid „Rechnungen" verweist über *Mehrere Einträge verknüpfen* auf „Positionen". Mit *Summe berechnen* steht der Gesamtbetrag automatisch in der Rechnung.

**Einstellungen:**

| Einstellung | Bedeutung |
|---|---|
| **Verknüpfungsfeld (mehrere Einträge)** | Ein Feld vom Typ *Mehrere Einträge verknüpfen* |
| **Feld des verknüpften Grids** | Das zu summierende Feld vom Typ *Zahl*, *Kommazahl* oder *Währung* |

::: tip Summe braucht die Mehrfach-Verknüpfung
Summiert wird über ein Feld vom Typ **Mehrere Einträge verknüpfen**. Für einen einzelnen verknüpften Eintrag ist **Wert übernehmen** der passende Typ.

Hat das verknüpfte Grid kein Zahlenfeld, sagt der Dialog das: *Das verknüpfte Grid hat kein Zahl-, Kommazahl- oder Währungsfeld zum Aufsummieren.* Legen Sie dort zuerst ein solches Feld an.
:::

Typische Anwendungen: Rechnungssummen, Projektaufwände, Bestellwerte.

***

## Formel

Berechnet einen Wert aus einem Ausdruck, zum Beispiel den Bruttobetrag aus einem Nettopreis.

**Einstellungen:**

| Einstellung | Bedeutung |
|---|---|
| **Ausdruck** | Die Berechnung, in ApptiveScript |
| **Ergebnistyp** | Welchen Typ das Ergebnis hat, etwa *Text*, *Zahl*, *Kommazahl*, *Datum*, *Häkchen* oder *Währung* |

Unter dem Eingabefeld steht ein Beispiel: *ApptiveScript, z. B.* `fieldValue('…') * 1.19`. Beim Schreiben unterstützt Sie der Dialog:

* Über **Variable einfügen** neben dem Ausdruck wählen Sie ein Feld des Grids aus, statt seinen Bezeichner zu tippen. Beim Tippen schlägt der Editor außerdem Felder und passende Funktionen vor.
* Felder erscheinen im Ausdruck mit ihrem Namen. Der Schalter **Feld-IDs anzeigen** zeigt stattdessen die Schreibweise `fieldValue('<ID>')`.
* Der **Ergebnistyp** richtet sich nach dem Ausdruck: *Angeboten werden nur die Typen, die zum Ergebnis der Formel passen.* Beim Ergebnistyp *Währung* wählen Sie zusätzlich Währung und Dezimalstellen.
* **Hilfe zu Formeln** öffnet die Dokumentation.

::: tip Das Ergebnis ist ein anzeigbarer Wert
Eine Formelspalte endet auf einem Wert, den eine Spalte darstellen kann, etwa Text, Zahl, Datum oder Wahrheitswert. Liefert ein Ausdruck ein zusammengesetztes Ergebnis, hängen Sie einen Zugriff an, der einen einzelnen Wert herausgreift:

| Der Ausdruck endet auf … | Anhängen |
|---|---|
| `parseJSON()`, eine Sammlung aus Schlüsseln und Werten | `.get('<Schlüssel>')` |
| `match()`, eine Liste aller Treffer | `.at(1)` für den ersten Treffer |

```
fieldValue('antwort').parseJSON().get('a')
fieldValue('kennung').match('[a-z]').at(1)
```

:::

Wie ein Ausdruck aufgebaut ist, steht unter [Schreibweise](/apptivescript/schreibweise); wie Sie andere Felder ansprechen, unter [Werte referenzieren](/apptivescript/werte-referenzieren). Die vollständige Liste der Funktionen führt die [Funktionsreferenz](/referenz/apptivescript-funktionen).

::: tip Schrittweise entwickeln
Fangen Sie mit einem einzelnen Feld an und hängen Sie eine Funktion nach der anderen an. Die angebotenen Ergebnistypen zeigen nach jedem Schritt, was der Ausdruck liefert.
:::

***

![Ein neues Feld vom Typ Formel mit dem Ausdruck Personen mal 45](/screenshots/de/grids/berechnete-felder/berechnetes-feld.webp)

## Berechnete Felder und Flows

Ein berechneter Wert ändert sich, weil sich seine Quelle ändert: eine Position kommt hinzu, ein Datum wird verschoben. Soll ein [Flow](/flows/trigger) darauf reagieren, setzen Sie ihn an dieser Quelle an.

**Beispiel:** Statt „wenn sich die Rechnungssumme ändert" bauen Sie den Flow auf „wenn eine Position hinzukommt", also mit einem Auslöser für neue Einträge im Grid „Positionen".

## Welcher Typ für welche Aufgabe

| Sie wollen … | Typ |
|---|---|
| Eine Angabe aus einem verknüpften Eintrag anzeigen | **Wert übernehmen** |
| Beträge über mehrere verknüpfte Einträge summieren | **Summe berechnen** |
| Werte innerhalb eines Eintrags verrechnen | **Formel** |
| Auf eine Änderung reagieren | [Flow](/flows/trigger), ausgelöst an der Quelle des Werts |
| Kennzahlen über eine ganze Ansicht bilden | [Gruppierung mit Aggregat](/ansichten/filtern-sortieren-gruppieren) |

::: tip Anzeigen oder handeln
Für abgeleitete Werte ist ein berechnetes Feld meist die einfachste Lösung: Es ist ohne weiteres Zutun aktuell und braucht keinen Flow.

Ein Flow lohnt sich, wenn etwas **passieren** soll, nicht wenn etwas nur **angezeigt** werden soll.
:::

## Weiter

* [Grids verknüpfen](/grids/verknuepfungen)
* [Spaltentypen-Referenz](/referenz/spaltentypen)
* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
