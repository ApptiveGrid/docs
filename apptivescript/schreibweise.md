---
url: https://docs.apptivegrid.de/apptivescript/schreibweise.md
description: Punkt, Klammern, Anführungszeichen. Die Regeln für ApptiveScript-Ausdrücke.
---

# Schreibweise

ApptiveScript kennt wenige Regeln. Diese Seite listet sie vollständig auf.

## Wert, Punkt, Funktion

Jeder Ausdruck beginnt mit einem Wert. Dahinter folgen, jeweils mit einem Punkt getrennt, Funktionen:

```
fieldValue('preis').multiplyBy(1.19)
```

Das Ergebnis einer Funktion ist wieder ein Wert — deshalb lassen sich Funktionen **verketten**. Gelesen
wird von links nach rechts:

```
fieldValue('nachname').concat(fieldValue('vorname'), ', ').isNotEmpty()
```

Welche Funktion erlaubt ist, hängt vom Typ des Wertes links vom Punkt ab. Ein Text kann `contains()`,
eine Zahl kann `round()`. → [Funktionsreferenz](/referenz/apptivescript-funktionen)

Leerzeichen und Zeilenumbrüche zwischen den Teilen sind erlaubt. Für längere Ketten ist das die
lesbarere Form:

```
fieldValue('menge')
  .multiplyBy(fieldValue('einzelpreis'))
  .round(2)
```

## Funktionen haben immer Klammern

Auch dann, wenn sie kein Argument brauchen:

| Richtig | Falsch |
|---|---|
| `today()` | `today` |
| `fieldValue('titel').isEmpty()` | `fieldValue('titel').isEmpty` |

Ausnahme sind **Eigenschaften**. Sie stehen ohne Klammern, weil sie nichts berechnen, sondern nur einen
Teil eines Wertes benennen — in der Funktionsreferenz stehen sie mit vorangestelltem Punkt:

```
loggedInUser().email
```

`true` und `false` sind ebenfalls Eigenschaften und stehen ohne Klammern.

## Text, Zahlen, Wahrheitswerte

| Art | Schreibweise | Beispiel |
|---|---|---|
| Text | **einfache** Anführungszeichen | `'Sonstiges'` |
| Ganze Zahl | ohne Trennzeichen | `42`, `-7` |
| Kommazahl | mit **Punkt** als Dezimaltrennzeichen | `1.19` |
| Wahrheitswert | ohne Klammern, klein geschrieben | `true`, `false` |

::: warning Drei Schreibfehler, die einen Ausdruck kippen

* **Doppelte Anführungszeichen** (`"Sonstiges"`) sind kein gültiger Text. Der Editor meldet einen
  Fehler.
* **Komma als Dezimaltrennzeichen** (`1,19`) wird nicht gelesen. Immer `1.19`.
* **Großschreibung** ist verbindlich: `True` ist nicht `true`, `IsEmpty()` ist nicht `isEmpty()`. Ein
  falsch geschriebener Name gilt als unbekannt — und ein unbekannter Name ist kein Fehler, sondern
  einfach leer.
  :::

::: warning Textwerte ohne Apostroph schreiben
Ein Textwert steht zwischen einfachen Anführungszeichen und enthält selbst weder `'` noch `\`. Der Flow-Editor weist darauf hin:

> *Ein Textwert kann hier kein ' und kein \ enthalten: ApptiveScript kann sie nicht schreiben. Vergleiche mit einem Teil des Textes ohne sie oder nutze einen Ausdruck.*

Für einen Namen wie *Müller's Hof* vergleichen Sie also mit einem Teil des Textes, etwa über `contains('Hof')`.
:::

## Rechnen

Für Zahlen gibt es beide Schreibweisen — Rechenzeichen und Funktionen:

```
(fieldValue('netto') + fieldValue('versand')) * 1.19
fieldValue('netto').plus(fieldValue('versand')).multiplyBy(1.19)
```

| Rechenzeichen | Funktion |
|---|---|
| `+` | `plus()` |
| `-` | `minus()` |
| `*` | `multiplyBy()` |
| `/` | `divideBy()` |

Runde Klammern gruppieren, `(2 + 3) * 4` ergibt 20.

::: tip Im Zweifel die Funktionsschreibweise
Die Auswahl **Variable einfügen** fügt im Reiter **Funktionen** die Funktionen ein, nicht die Rechenzeichen. Ketten aus
Funktionen lassen sich außerdem erweitern, ohne über Vorrangregeln nachzudenken. Die Rechenzeichen sind vor allem
für kurze Formeln bequem.
:::

## Bedingungen verknüpfen

Für *und*, *oder* und *nicht* gibt es Funktionen auf einem Wahrheitswert:

```
formValues.get('alter').greaterThan(17).logicalAnd(formValues.get('agb').isTrue())
```

| Gemeint | Schreibweise |
|---|---|
| und | `bedingung.logicalAnd(andereBedingung)` |
| oder | `bedingung.logicalOr(andereBedingung)` |
| nicht | `bedingung.isFalse()` |
| wenn/sonst | `bedingung.if(dann, sonst)` |

::: tip UND und ODER mischen
Ketten werden von links nach rechts gelesen. Für eine Mischung setzen Sie die innere Verknüpfung als Argument ein:

```
a.logicalAnd(b.logicalOr(c))
```

Das bedeutet: *a und (b oder c)*. In der Bedingung einer Flow-Verbindung bilden Sie dasselbe ohne Ausdruck über **Gruppe hinzufügen**. → [Bedingungen bauen](/apptivescript/bedingungen#flow-ubergange)
:::

## Fehlende Werte

Ein leeres Feld liefert keinen Fehler, sondern einen leeren Wert. Zwei Funktionen fangen das ab:

```
fieldValue('spitzname').ifUndefined('unbekannt')
fieldValue('auftragsnummer').isNotEmpty()
```

`ifUndefined()` gibt es auf jedem Typ. Wichtig ist es überall dort, wo weitergerechnet wird — eine
Multiplikation mit einem leeren Feld ergibt kein Ergebnis, sondern nichts.

## Was es nicht gibt

| | |
|---|---|
| **Kommentare** | `// …` und `/* … */` sind ungültig |
| **Variablen und Zwischenschritte** | ein Ausdruck ist eine Zeile |
| **Mehrere Ergebnisse** | ein Ausdruck liefert genau einen Wert |
| **Deutsche Funktionsnamen** | die Namen sind englisch, auch in der deutschen Oberfläche |

## Fehlermeldungen des Editors

Kann der Editor einen Ausdruck nicht lesen, zeigt er die Meldung in Rot direkt unter dem Feld. Die Meldungen sind englisch:

| Meldung | Bedeutung |
|---|---|
| *ASString class has no function named …* | Diese Funktion gibt es für diesen Typ nicht. Die passenden stehen in der [Funktionsreferenz](/referenz/apptivescript-funktionen) |
| *function needs 1 arguments* | Zu wenige oder zu viele Argumente in den Klammern |
| *Unexpected token …* | Der Ausdruck ist unvollständig, etwa eine fehlende Klammer oder ein Punkt am Ende |
| *No field with id …* | Das Feld, auf das verwiesen wird, gibt es nicht mehr |

Die Meldung verschwindet, sobald der Ausdruck wieder lesbar ist. Beim Schreiben helfen die Vorschläge des Editors: Nach einem Punkt bietet er die Funktionen an, die an dieser Stelle möglich sind. → [Der Ausdruckseditor](/apptivescript/editor)

## Weiter

* [Werte referenzieren](/apptivescript/werte-referenzieren): womit ein Ausdruck anfängt
* [Bedingungen bauen](/apptivescript/bedingungen): Vergleiche, UND/ODER, Verzweigungen
* [Der Ausdruckseditor](/apptivescript/editor): Werte einfügen, Vorschläge, Beispielergebnis
* [Funktionsreferenz](/referenz/apptivescript-funktionen): alle Funktionen je Typ
* [Was ist ApptiveScript](/apptivescript/was-ist-apptivescript)
