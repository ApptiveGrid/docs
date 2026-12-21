---
url: https://docs.apptivegrid.de/referenz/filterbedingungen.md
description: Welche Filterbedingungen bei welchem Spaltentyp zur Verfügung stehen.
---

# Filterbedingungen — Referenz

Mit der passenden Bedingung zeigt eine Ansicht genau das, was gerade zählt: die überfälligen Aufgaben, die Aufträge eines Kunden, die eigenen Einträge. Welche Bedingungen ein Filter anbietet, hängt vom **Spaltentyp** des Feldes ab. Diese Referenz ordnet beides einander zu.

Eine Bedingung besteht aus **Spalte**, **Operator** und **Wert**, zum Beispiel `Status` `ist` `Offen`. Sie legen sie im Filter einer Ansicht über **Bedingung hinzufügen** an.

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

***

## Alle Bedingungen

| Operator | Bedeutung |
|---|---|
| **ist** | Der Wert stimmt genau überein |
| **ist nicht** | Alles außer diesem Wert |
| **enthält** | Der Text kommt im Wert vor |
| **enthält nicht** | Der Text kommt im Wert nicht vor |
| **kleiner als** | Zahlenvergleich |
| **größer als** | Zahlenvergleich |
| **vor** | Zeitlicher Vergleich |
| **nach** | Zeitlicher Vergleich |
| **enthält eines von** | Mindestens einer der gewählten Werte ist enthalten |
| **enthält keines von** | Keiner der gewählten Werte ist enthalten |
| **enthält alle von** | Alle gewählten Werte sind enthalten |
| **ist leer** | Kein Wert vorhanden |
| **ist nicht leer** | Irgendein Wert vorhanden |

**ist leer** und **ist nicht leer** brauchen keinen Wert. Alle anderen Operatoren vergleichen mit dem Wert, den Sie in der dritten Auswahl angeben.

## Dieselben Bedingungen als Ausdruck

In [ApptiveScript](/apptivescript/was-ist-apptivescript) heißen die Bedingungen so:

| Operator | Funktion |
|---|---|
| ist · ist nicht | `isEqualTo` · `isNotEqualTo` |
| enthält | `contains` |
| enthält nicht | `contains`, verneint mit `isFalse` |
| kleiner als · größer als | `smallerThan` · `greaterThan` |
| vor · nach | `before` · `after` |
| enthält eines von · keines von · alle von | `includesAnyOf` · `includesNoneOf` · `includesAllOf` |
| ist leer · ist nicht leer | `isEmpty` · `isNotEmpty` |
| alle · mindestens eine Bedingung | `logicalAnd` · `logicalOr` |

Zum Filtern einer Ansicht brauchen Sie das nicht. Die Namen helfen beim Filter des Flow-Schritts **Einträge eines Grids laden**, beim Lesen einer [Formel](/grids/berechnete-felder#formel) und beim Schreiben einer [Bedingung](/apptivescript/bedingungen) für die Sichtbarkeit eines Blocks oder eine Verzweigung im Flow.

***

## Zuordnung nach Spaltentyp

### Text und textartige Typen

**Text**, **Formatierter Text**, **E-Mail**, **Telefon**, **Weblink**

| Operatoren | |
|---|---|
| enthält | enthält nicht |
| ist | ist nicht |
| ist leer | ist nicht leer |

### Zahlen

**Zahl**, **Kommazahl**, **Währung**

| Operatoren | |
|---|---|
| ist | ist nicht |
| kleiner als | größer als |
| ist leer | ist nicht leer |

### Datum

**Datum**, **Datum und Uhrzeit**, **Erstellt am**

| Operatoren | |
|---|---|
| ist | ist nicht |
| vor | nach |
| ist leer | ist nicht leer |

Bei Feldern vom Typ *Datum* wählen Sie unter **Art des Werts**, womit verglichen wird. Bei *Datum und Uhrzeit* und *Erstellt am* geben Sie einen festen Zeitpunkt an.

| Art des Werts | Bedeutung |
|---|---|
| **Genaues Datum** | Ein fester Tag |
| **Heute** | Der Tag, an dem die Ansicht geöffnet wird |
| **Morgen** / **Gestern** | Der Tag danach beziehungsweise davor |
| **Tage her** | Eine **Anzahl Tage** vor heute |
| **Tage ab heute** | Eine **Anzahl Tage** nach heute |

::: tip Relative Filter bleiben aktuell
Ein Filter `Fällig am` *vor* *Heute* zeigt jeden Tag die überfälligen Einträge, ohne dass jemand ihn nachpflegen muss. Ein festes Datum wäre schon morgen nicht mehr richtig.

So richten Sie eine Ansicht einmal ein und können sich danach auf sie verlassen.
:::

### Häkchen

| Operatoren | |
|---|---|
| ist | ist nicht |
| ist leer | ist nicht leer |

### Einzelauswahl

| Operatoren | |
|---|---|
| ist | ist nicht |
| ist leer | ist nicht leer |

### Mehrfachauswahl

| Operatoren | |
|---|---|
| enthält eines von | enthält keines von |
| enthält alle von | |
| ist leer | ist nicht leer |

::: tip Der Unterschied zählt

* **enthält eines von**: mindestens eine der gewählten Optionen ist gesetzt
* **enthält alle von**: alle gewählten Optionen sind gesetzt
* **enthält keines von**: keine davon ist gesetzt

Bei Schlagwörtern ist meist *enthält eines von* gemeint. *enthält alle von* ist enger und liefert entsprechend weniger Treffer.
:::

### Verknüpfungen

**Eintrag verknüpfen**

| Operatoren | |
|---|---|
| ist | ist nicht |
| ist leer | ist nicht leer |

Bei *ist* und *ist nicht* wählen Sie über **Eintrag wählen** einen Eintrag des verknüpften Grids.

**Mehrere Einträge verknüpfen**

| Operatoren | |
|---|---|
| enthält eines von | enthält keines von |
| enthält alle von | |
| ist leer | ist nicht leer |

Die Einträge wählen Sie über **Einträge auswählen** aus dem verknüpften Grid.

::: tip Datenlücken finden
`Kunde` *ist leer* zeigt alle Einträge ohne Zuordnung. Das ist der schnellste Weg zu unvollständigen Datensätzen, besonders nach einem [CSV-Import](/grids/csv-import), bei dem Sie die Verknüpfungen anschließend setzen.
:::

### Personenbezogene Typen

**Benutzer**, **Erstellt von**

| Operatoren | |
|---|---|
| ist | ist nicht |
| ist leer | ist nicht leer |

Als Wert steht neben festen Personen **Angemeldeter Nutzer** bereit, also die Person, die die Ansicht gerade öffnet.

::: tip Eine Ansicht für alle
`Zuständig` *ist* *Angemeldeter Nutzer* ergibt eine Ansicht, die jeder Person ihre eigenen Einträge zeigt. Sie brauchen keine eigene Ansicht pro Teammitglied.
:::

Bei **Erstellt von** stehen als Werte auch *Formular-Link* und *API-Zugangsdaten*, für Einträge, die über ein Formular oder die Programmierschnittstelle entstanden sind.

### Gruppen der Organisation

| Spaltentyp | Operatoren |
|---|---|
| **Gruppe** | *ist*, *ist nicht*, *ist leer*, *ist nicht leer* |
| **Gruppen** | *enthält eines von*, *enthält keines von*, *enthält alle von*, *ist leer*, *ist nicht leer* |

Beim Typ **Gruppen** vergleichen Sie wahlweise mit **Feste Gruppen** oder mit den **Gruppen des angemeldeten Nutzers**. Mit der zweiten Variante zeigt eine gespeicherte Ansicht jeder Person die Einträge ihrer eigenen Teams. → [Gruppen](/zusammenarbeit/gruppen#ansichten-nach-gruppen-filtern)

Gruppen stehen zur Auswahl, wenn Sie sich über die [Adresse Ihrer Organisation](/zusammenarbeit/organisation#die-eigene-adresse-ihrer-organisation) anmelden.

### Weitere Typen

**Dateien**, **Unterschrift**, **Adresse**, **Geolokalisierung**, **Interne Verknüpfung**, **Button**

| Operatoren | |
|---|---|
| ist leer | ist nicht leer |

### Berechnete Typen

**Wert übernehmen**, **Summe berechnen**, **Formel**

Diese Typen filtern Sie wie den Typ ihres Werts:

| Spaltentyp | Gefiltert wie |
|---|---|
| **Wert übernehmen** | das übernommene Feld. Kommt der Wert über *Mehrere Einträge verknüpfen*, gibt es *ist leer* und *ist nicht leer*. |
| **Summe berechnen** | das addierte Zahlenfeld |
| **Formel** | der **Ergebnistyp**. Eine Formel mit Zahl als Ergebnis verhält sich wie eine Zahl. |

::: tip Flows an der Quelle ansetzen
Berechnete Felder lassen sich filtern. Als Bedingung im Flow-Auslöser *Eintrag geändert* wählen Sie dagegen das Feld, aus dem sich der Wert ergibt. → [Auslöser](/flows/trigger#eintrag-wurde-geandert)
:::

***

## Filtergruppen

Mehrere Bedingungen verknüpfen Sie über die Auswahl am Kopf des Filters:

* *Alle Bedingungen müssen zutreffen*
* *Mindestens eine Bedingung muss zutreffen*

Über **Gruppe hinzufügen** bilden Sie Untergruppen mit eigener Verknüpfung, etwa für „A und (B oder C)“.

::: tip Bis zu drei Ebenen
*Gruppen lassen sich bis zu drei Ebenen tief verschachteln.* Brauchen Sie mehr, legen Sie ein Feld vom Typ **Formel** an, das die Bedingung berechnet, und filtern Sie darauf.
:::

Eine Bedingung ohne Wert bleibt stehen, wird aber übersprungen. Der Hinweis dazu lautet:

> *Bedingungen ohne Wert wirken nicht und werden nicht gespeichert.*

***

## Weiter

* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
* [Spaltentypen](/referenz/spaltentypen)
* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
