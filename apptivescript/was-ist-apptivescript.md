---
url: https://docs.apptivegrid.de/apptivescript/was-ist-apptivescript.md
description: >-
  Die Ausdruckssprache von ApptiveGrid. Wo sie vorkommt, was sie leistet und
  wofür es andere Werkzeuge gibt.
---

# Was ist ApptiveScript

Mit **ApptiveScript** rechnet ApptiveGrid für Sie: Aus Nettopreis und Menge wird ein Bruttobetrag, ein Zusatzfeld erscheint nur bei Bedarf, ein Flow geht nur bei überfälligen Einträgen weiter. ApptiveScript ist die Ausdruckssprache dafür. Ein Ausdruck ist eine einzelne Rechnung,
Verknüpfung oder Bedingung: Er nimmt Werte, macht etwas daraus und liefert ein Ergebnis.

Sie haben ApptiveScript sehr wahrscheinlich schon benutzt, ohne es zu bemerken.

## Vom Filter zum Ausdruck {#jeder-filter-ist-bereits-ein-ausdruck}

Eine Filterbedingung wie *Status ist Offen* lässt sich auch als Ausdruck schreiben:

```
fieldValue('<Status>').isEqualTo('Offen')
```

Zu den Bedingungen aus dem Filterdialog gibt es jeweils eine Funktion der Sprache:

| Bedingung in der Oberfläche | Funktion |
|---|---|
| ist · ist nicht | `isEqualTo` · `isNotEqualTo` |
| enthält | `contains` |
| größer als · kleiner als | `greaterThan` · `smallerThan` |
| ist leer · ist nicht leer | `isEmpty` · `isNotEmpty` |
| enthält eines von · keines von · alle von | `includesAnyOf` · `includesNoneOf` · `includesAllOf` |
| vor · nach | `before` · `after` |
| UND · ODER | `logicalAnd` · `logicalOr` |

Dasselbe gilt für die relativen Datumswerte: *heute* ist `today()`, *gestern* ist
`today().subtractDays(1)`.

::: tip Die Oberfläche schreibt mit
Wer einen Ausdruck von Hand schreiben will, klickt ihn am schnellsten zuerst zusammen und sieht sich dann an, was dabei herauskommt. In einem Flow zeigt **Als Skript bearbeiten** die Bedingungen einer Verbindung als Ausdruck, auf einer Seite zeigt **Als Ausdruck bearbeiten** die Sichtbarkeitsregeln. Auswahl und Ausdruck sind zwei Ansichten auf dieselbe Sache.
:::

## Wo Sie selbst Ausdrücke schreiben können

| Stelle | Wozu | Ergebnis muss sein |
|---|---|---|
| **Formel**-Feld in einem Grid | Werte innerhalb eines Eintrags verrechnen | der gewählte **Ergebnistyp** |
| **Sichtbarkeit** eines Blocks, Tabs oder Schritts einer Seite, über **Als Ausdruck bearbeiten** | Inhalte abhängig von Eingaben zeigen | ein Wahrheitswert |
| **Verbindung zwischen zwei Flow-Schritten**, über **Als Skript bearbeiten** | einen Zweig nur unter Bedingungen fortsetzen | ein Wahrheitswert |
| **Textfelder in Flow-Schritten** | Werte in Betreff, Text oder Adresse einsetzen | Text |
| **Filter in einem Flow-Schritt**, über **Variable oder Ausdruck** | mit einem berechneten Wert vergleichen | der Typ des Feldes |

Die Schreibweise ist überall dieselbe. Unterschiedlich ist nur, **womit ein Ausdruck anfangen darf**.
Das hängt davon ab, welche Werte an dieser Stelle zur Verfügung stehen.
→ [Werte referenzieren](/apptivescript/werte-referenzieren)

## Was ApptiveScript ist und was andere Werkzeuge übernehmen

::: tip Eine Zeile, ein Wert
Ein Ausdruck ist eine Zeile, die einen Wert ergibt. Eigene Variablen, Schleifen und Zwischenschritte gehören nicht zur Sprache. Brauchen Sie mehrere Schritte, ist ein
[Flow](/flows/was-ist-ein-flow) das richtige Werkzeug.
:::

::: tip Der JavaScript-Schritt ist etwas anderes
Im Flow-Schritt **JavaScript** läuft ein Skript mit mehreren Zeilen, Variablen und Rückgabewert. ApptiveScript ist die kleine Sprache für einzelne Ausdrücke in Feldern.
→ [Aktionen](/flows/aktionen)
:::

::: warning Sichtbarkeit ist kein Zugriffsschutz
Eine Sichtbarkeitsregel entscheidet, was **angezeigt** wird. Wer Inhalte nur bestimmten Personen zugänglich machen will, nutzt
[Zugriffsbeschränkungen](/zusammenarbeit/zugriff-beschraenken).
:::

## Wenn etwas nicht stimmt

Kann der Editor einen Ausdruck nicht lesen, zeigt er die Meldung direkt unter dem Feld. → [Schreibweise](/apptivescript/schreibweise#fehlermeldungen-des-editors)

Ein Ausdruck, der lesbar ist, aber mit den vorhandenen Werten kein Ergebnis hat, liefert schlicht nichts. Was dann passiert, hängt von der Stelle ab:

| Stelle | Verhalten bei einem Ausdruck ohne Ergebnis |
|---|---|
| **Filter** | Der Eintrag gilt als *nicht zutreffend* und erscheint nicht |
| **Sichtbarkeit** | Bei einem *leeren Ergebnis* wird der Block ausgeblendet. Lässt sich der Ausdruck nicht auswerten, bleibt der Block sichtbar |
| **Textfeld im Flow** | Es wird nichts eingesetzt, der Text bleibt an dieser Stelle leer |
| **Formel** | Das Feld bleibt leer |

Daraus folgt die wichtigste Regel für die Suche: **Ein Feld, das unerwartet leer bleibt, oder ein Block,
der nie erscheint, weist meist auf einen Namen im Ausdruck hin, den es so nicht gibt**, und nicht auf fehlende Rechte.

Ein Name, den es nicht gibt, führt zu einem leeren Ergebnis. `formValues.get('alter')`
liefert nichts, wenn der Eingabeschlüssel in Wahrheit `age` heißt. Deshalb: IDs und Schlüssel nicht tippen, sondern über **Variable einfügen** auswählen. → [Werte referenzieren](/apptivescript/werte-referenzieren)

## Weiter

* [Schreibweise](/apptivescript/schreibweise): Punkt, Klammern, Anführungszeichen
* [Werte referenzieren](/apptivescript/werte-referenzieren): womit ein Ausdruck anfängt
* [Bedingungen bauen](/apptivescript/bedingungen): Vergleiche, UND/ODER, Verzweigungen
* [Der Ausdruckseditor](/apptivescript/editor): Werte einfügen, Vorschläge, Beispielergebnis
* [Funktionsreferenz](/referenz/apptivescript-funktionen): alle Funktionen je Typ
* [Berechnete Felder](/grids/berechnete-felder) · [Bedingte Sichtbarkeit](/seiten/sichtbarkeit) · [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
