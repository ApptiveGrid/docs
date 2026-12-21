---
url: https://docs.apptivegrid.de/apptivescript/bedingungen.md
description: >-
  Vergleiche, UND/ODER und Verzweigungen. Ausdrücke, die einen Wahrheitswert
  liefern.
---

# Bedingungen bauen

Mit einer Bedingung entscheidet ApptiveGrid für Sie: Ein Zusatzfeld erscheint nur bei „Sonstiges", ein Flow schreibt nur bei überfälligen Einträgen eine Erinnerung. Eine **Bedingung** ist ein Ausdruck, der am Ende wahr oder falsch
ergibt. Drei Stellen erwarten eine: die [Sichtbarkeit](/seiten/sichtbarkeit) eines Blocks, die Verbindung zwischen zwei
Flow-Schritten und der Filter.

An allen drei Stellen klicken Sie die Bedingung zusammen. Diese Seite zeigt, was dabei entsteht und wie Sie darüber hinausgehen.

## Vergleichen

| Bedingung | Beispiel |
|---|---|
| gleich · ungleich | `fieldValue('status').isEqualTo('Offen')` |
| größer · kleiner | `fieldValue('menge').greaterThan(10)` |
| größer/kleiner oder gleich | `fieldValue('menge').greaterThanOrEqual(10)` |
| enthält | `fieldValue('titel').contains('Rechnung')` |
| beginnt · endet mit | `fieldValue('nummer').beginsWith('RE-')` |
| leer · nicht leer | `fieldValue('auftragsnummer').isNotEmpty()` |
| wahr · falsch | `formValues.get('agb').isTrue()` |
| vor · nach (Datum) | `fieldValue('frist').before(today())` |
| Liste enthält | `fieldValue('tags').includesAnyOf('dringend')` |

Welche Bedingung erlaubt ist, hängt vom Typ des Wertes links ab — die vollständige Liste je Typ steht
in der [Funktionsreferenz](/referenz/apptivescript-funktionen).

## Mehrere Bedingungen verknüpfen

*Und* und *oder* sind Funktionen, die auf einer Bedingung aufsetzen:

```
formValues.get('alter').greaterThan(17).logicalAnd(formValues.get('agb').isTrue())
```

Für mehr als zwei Bedingungen wird weiter angehängt:

```
a.logicalAnd(b).logicalAnd(c)
```

| Gemeint | Schreibweise |
|---|---|
| und | `.logicalAnd(…)` |
| oder | `.logicalOr(…)` |
| nicht | `.isFalse()` |

::: tip UND und ODER mischen
Für eine Mischung setzen Sie die innere Verknüpfung als Argument ein: `a.logicalAnd(b.logicalOr(c))` bedeutet *a und (b oder c)*. In einer Flow-Verbindung bilden Sie das ohne Ausdruck über **Gruppe hinzufügen**. Bei Sichtbarkeitsregeln gilt eine Verknüpfung für alle Regeln eines Blocks; eine Mischung schreiben Sie dort über **Als Ausdruck bearbeiten**.
:::

## Verzweigen mit `if`

`if` ist die einzige Verzweigung der Sprache. Sie sitzt **hinter** der Bedingung und liefert einen von
zwei Werten:

```
fieldValue('menge').smallerThan(5).if('nachbestellen', 'ok')
```

Damit eignet sich `if` für Formel-Felder, etwa für eine Ampel als Text. Für die Sichtbarkeit und für
Flow-Übergänge brauchen Sie es nicht: dort genügt die Bedingung selbst.

## Bedingte Sichtbarkeit von Blöcken

Im Dialog **Sichtbarkeit** (Menü des Blocks, **Anzeigen wenn…**) wählen Sie je Regel **Feld**, **Bedingung** und **Wert**. Daraus entsteht ein Ausdruck über die Eingabeschlüssel der Seite:

| Bedingung | Ausdruck |
|---|---|
| ist leer · ist nicht leer | `formValues.get('key').isEmpty()` · `.isNotEmpty()` |
| ist wahr · ist falsch | `.isTrue()` · `.isFalse()` |
| ist · ist nicht | `.isEqualTo('Wert')` · `.isNotEqualTo('Wert')` |
| enthält | `.contains('Wert')` |
| ist größer als · ist kleiner als | `.greaterThan(5)` · `.smallerThan(5)` |

Welche Bedingungen zur Auswahl stehen, richtet sich nach der Art der Eingabe. Mehrere Regeln verknüpfen Sie mit **alle diese Regeln zutreffen** oder **eine dieser Regeln zutrifft**.

Mit **Als Ausdruck bearbeiten** wechseln Sie zum Ausdruck und schreiben weiter, etwa eine Mischung aus UND und ODER. **Zurück zu den Regeln** führt zur Auswahl zurück, solange sich der Ausdruck als Regeln darstellen lässt. Geht er darüber hinaus, sagt der Dialog: *Dieser Ausdruck geht über die Regeln hinaus; er bleibt, wie er ist.*

::: tip Im Editor durchspielen
Der Dialog zeigt zu den Regeln, was sie gerade bewirken: *Mit den aktuellen Eingaben wird dieser Block gezeigt.* beziehungsweise *… ausgeblendet.* Tragen Sie im Editor testweise Werte ein und öffnen Sie die Regel erneut. So prüfen Sie beide Fälle, ohne die Seite zu veröffentlichen.
:::

::: tip Tarifabhängig
In der Oberfläche heißt es: *Sichtbarkeitsregeln gibt es ab dem Pro-Plan.*
:::

→ [Bedingte Sichtbarkeit](/seiten/sichtbarkeit)

## Flow-Übergänge

Ein Klick auf die Verbindung zwischen zwei Schritten öffnet ihre Einstellungen. Ohne Bedingung steht dort: *Geht immer zum nächsten Schritt weiter.* Mit **Bedingung hinzufügen** legen Sie unter **Nur fortfahren, wenn …** fest, wann der Flow diesen Weg nimmt.

Jede Bedingung ist eine Zeile:

| Angabe | Inhalt |
|---|---|
| **Zu prüfender Wert** | Ein Wert aus einem früheren Schritt. Sie wählen ihn über **Variable einfügen** |
| **Operator** | Der Vergleich, etwa **Ist gleich**, **Enthält**, **Ist größer als**, **Ist vor**, **Ist leer** oder **Hat Einträge** |
| **Wert** | Der Vergleichswert. Unter **Art des Werts** wählen Sie **Fester Wert** oder **Variable oder Ausdruck** |

So bauen Sie mehrere Bedingungen auf:

1. **Weitere Bedingung hinzufügen** ergänzt eine Zeile.
2. Unter **Bedingungen verknüpfen** wählen Sie **Alle Bedingungen müssen zutreffen** oder **Mindestens eine Bedingung muss zutreffen**.
3. **Gruppe hinzufügen** fasst Zeilen zu einer Gruppe mit eigener Verknüpfung zusammen. So mischen Sie UND und ODER, etwa *Status ist Offen* und (*Betrag ist größer als 1000* oder *Priorität ist Hoch*).
4. **Speichern** übernimmt die Bedingung.

::: tip Erst den Wert, dann den Operator
Die Liste der Operatoren richtet sich nach dem **zu prüfenden Wert**. Wählen Sie ihn zuerst, dann bleiben die passenden Vergleiche übrig, bei einem Datum etwa **Ist nach** und **Ist vor**.
:::

Bei einem **festen Wert** setzen Sie **keine** Anführungszeichen: Der Editor ergänzt sie bei Text und Datum selbst. Eine Zeile, in der noch etwas fehlt, kennzeichnet er: *Unvollständig – diese Zeile wird in der Bedingung nicht berücksichtigt.*

### Rückmeldung mit Testdaten

Ist der Flow schon einmal gelaufen, prüft der Editor die Bedingung mit den Daten des letzten Laufs:

| Anzeige | Bedeutung |
|---|---|
| *Trifft mit Testdaten zu* | Mit den Daten des letzten Laufs ginge der Flow diesen Weg |
| *Trifft mit Testdaten nicht zu* | Mit diesen Daten ginge er ihn nicht |
| *Enthält „enthält“ oder „ist leer“: wird erst beim Lauf geprüft.* | Diese Vergleiche wertet der Flow beim Lauf aus. Prüfen Sie sie in einem Testlauf |

→ [Flows testen](/flows/testen)

### Als Skript bearbeiten

**Als Skript bearbeiten** zeigt die Bedingung als Ausdruck. Dort schreiben Sie, was über die Zeilen hinausgeht, und dort gelten die normalen Regeln der Schreibweise, also auch die Anführungszeichen. **Als Bedingungen bearbeiten** führt zu den Zeilen zurück.

Lässt sich ein Ausdruck nicht als Zeilen darstellen, bleibt er als Skript stehen, und der Editor sagt: *Dieses Skript ist keine Bedingung, die der Editor anzeigen kann; es wird so gespeichert, wie es ist.*

→ [Verzweigung, Für jedes Element und Warten](/flows/router-und-parallel)

## Filter

In einer **Ansicht** bauen Sie Filter über die Oberfläche: Feld, Bedingung, Wert.
ApptiveGrid übersetzt das selbst in einen Ausdruck. → [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

In einem **Flow-Schritt mit Filter** bietet **Art des Werts** zusätzlich **Variable oder Ausdruck** an.
Damit vergleichen Sie ein Feld mit einem berechneten Wert, etwa mit dem
Ergebnis eines vorherigen Schritts. Über **Als Skript bearbeiten** schreiben Sie auch hier den ganzen Filter als Ausdruck, **Filter speichern** übernimmt ihn.

::: tip Eine Bedingung ohne Ergebnis filtert aus
Ergibt ein Filterausdruck kein Ergebnis oder etwas anderes als einen Wahrheitswert, gilt der
Eintrag als **nicht zutreffend** und erscheint nicht. Bleibt eine Liste unerwartet leer, lohnt deshalb zuerst ein Blick auf den Ausdruck.
:::

## Typische Bedingungen

| Ziel | Bedingung |
|---|---|
| Zusatzfeld nur bei „Sonstiges" | `formValues.get('kategorie').isEqualTo('Sonstiges')` |
| Bereich ab 18 Jahren | `formValues.get('alter').greaterThan(17)` |
| Nur mit Zustimmung fortfahren | `formValues.get('agb').isTrue()` |
| Zwei Bedingungen gleichzeitig | `formValues.get('alter').greaterThan(17).logicalAnd(formValues.get('agb').isTrue())` |
| Nur bei ausgefülltem Feld | `step('<Schritt-Id>').output.get('email').isNotEmpty()` |
| Überfällige Einträge | `fieldValue('<frist>').before(today())` |
| Alles außer einem Status | `fieldValue('<status>').isNotEqualTo('Erledigt')` |

## Weiter

* [Der Ausdruckseditor](/apptivescript/editor): Werte einfügen, Vorschläge, Beispielergebnis
* [Werte referenzieren](/apptivescript/werte-referenzieren): womit ein Ausdruck anfängt
* [Funktionsreferenz](/referenz/apptivescript-funktionen): alle Funktionen je Typ
* [Filterbedingungen](/referenz/filterbedingungen): die Bedingungen der Oberfläche im Überblick
