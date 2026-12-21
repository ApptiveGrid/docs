---
url: https://docs.apptivegrid.de/grids/verknuepfungen.md
description: >-
  Einträge zwischen Grids verknüpfen und Daten sinnvoll auf mehrere Tabellen
  verteilen.
---

# Grids verknüpfen

Eine **Verknüpfung** verbindet einen Eintrag mit einem oder mehreren Einträgen eines anderen Grids. Damit pflegen Sie jede Angabe an genau einer Stelle und nutzen sie überall, wo sie gebraucht wird.

## Wann sich das lohnt

Wenn sich Werte wiederholen, gehören sie in ein eigenes Grid.

Ein Beispiel: Sie erfassen Anmeldungen zu Veranstaltungen. Ohne Verknüpfung steht in jeder Anmeldung erneut der Veranstaltungsname, das Datum und der Ort. Ändert sich der Ort, müssen Sie ihn überall nachziehen.

Mit Verknüpfung:

```
Grid „Veranstaltungen"        Grid „Anmeldungen"
├── Titel                     ├── Name
├── Datum          ←──────────┤ Veranstaltung   (Eintrag verknüpfen)
├── Ort                       ├── E-Mail
└── Preis                     └── Status
```

Der Ort steht **einmal**. Jede Anmeldung verweist darauf.

::: tip Die Faustregel
Steht ein Wert in mehreren Zeilen identisch da, gehört er in ein eigenes Grid. Das gilt für Kunden, Produkte, Standorte, Projekte, Kategorien.
:::

## Die beiden Verknüpfungstypen

| Spaltentyp | Verweist auf |
|---|---|
| **Eintrag verknüpfen** | genau einen Eintrag |
| **Mehrere Einträge verknüpfen** | beliebig viele Einträge |

**Eintrag verknüpfen** ist der Normalfall: eine Anmeldung gehört zu einer Veranstaltung, eine Rechnung zu einem Kunden.

**Mehrere Einträge verknüpfen** nutzen Sie, wenn mehrere Dinge zusammengehören: ein Projekt hat mehrere Beteiligte, eine Rechnung mehrere Positionen.

## Verknüpfung anlegen

1. Legen Sie im Grid ein neues Feld an (**Feld hinzufügen**).
2. Wählen Sie als **Typ** **Eintrag verknüpfen** oder **Mehrere Einträge verknüpfen**.
3. Wählen Sie unter **Verknüpfen mit** die Ansicht, aus der Einträge verknüpft werden (*Ansicht wählen*). Die Liste zeigt die Ansichten der anderen Grids dieses Space, nach Grid gruppiert.
4. Bestätigen Sie mit **Feld hinzufügen**.

Haben Sie dem Feld noch keinen eigenen Namen gegeben, übernimmt ApptiveGrid den Namen des Zielgrids als Vorschlag.

::: tip Zielgrid gleich mit anlegen
Gibt es das Zielgrid noch nicht, wählen Sie unter der Auswahl **Neues Grid anlegen**, vergeben einen Namen und bestätigen mit **Anlegen**. Das neue Grid steht sofort als Ziel bereit. Die Felder des neuen Grids ergänzen Sie danach.
:::

::: tip Sie wählen eine Ansicht
Die Auswahl erfolgt über eine **Ansicht** des Zielgrids. Legen Sie für die Verknüpfung am besten eine eigene, klar benannte Ansicht an, etwa „Alle Veranstaltungen". So bleibt nachvollziehbar, worauf das Feld verweist.
:::

## Verknüpfung nutzen

Im Eintrag öffnen Sie über **Auswählen** die Liste der Einträge des Zielgrids. Sie suchen den gewünschten Eintrag und wählen ihn aus. Über **Ändern** tauschen Sie die Auswahl später. Passt nichts zur Suche, meldet ApptiveGrid *Kein Eintrag passt zu deiner Suche.*

Bei **Mehrere Einträge verknüpfen** zeigt das Feld, wie viele Einträge verknüpft sind. **Alle entfernen** löst alle Verknüpfungen auf einmal. Die Rückfrage stellt klar: *Es werden nur die Verknüpfungen entfernt. Die Einträge bleiben in ihrem Grid.*

Verknüpfungsfelder lassen sich auch in [Formularen](/formulare/felder-konfigurieren) abfragen.

![Die Auswahl der verknüpften Buchungen eines Raums](/screenshots/de/grids/verknuepfungen/verknuepfung-waehlen.webp)

## Vorhandene Spalten in ein eigenes Grid auslagern

Stehen die wiederholten Werte schon in Ihrem Grid, etwa Veranstaltungsort und Adresse in jeder Anmeldung, wandeln Sie sie in einem Schritt in ein verknüpftes Grid um:

1. Öffnen Sie in der Ansicht das Menü **…** und wählen Sie **Felder in ein neues Grid verschieben…**.
2. Haken Sie unter **Zu verschiebende Felder** die Felder an.
3. Vergeben Sie den **Name des neuen Grids** und bestätigen Sie mit **In neues Grid verschieben**.

Der Dialog beschreibt das Ergebnis:

> *Wähle die Felder aus, die in ein neues Grid verschoben werden sollen. Im ursprünglichen Grid tritt eine Verknüpfung auf das neue Grid an ihre Stelle.*

Das neue Grid erhält je unterschiedlicher Wertekombination einen Eintrag, und jede Zeile des ursprünglichen Grids ist mit ihrem Eintrag verknüpft. Zur Auswahl stehen die Felder, die sich verschieben lassen. Verknüpfungen und berechnete Felder gehören nicht dazu.

## Die Grenze: keine verschachtelten Verknüpfungen

::: warning Verknüpfungen sind einstufig
Verweisen Sie auf ein Grid, das seinerseits schon anderswo verknüpft ist, kann ApptiveGrid melden:

> *Links auf Grids, die bereits an einer anderen Stelle verlinkt sind, sind noch nicht möglich.*

Eine Kette wie `Anmeldung → Veranstaltung → Veranstaltungsort` bauen Sie deshalb auf einem der folgenden Wege.
:::

**So kommen Sie zum Ziel:**

* **Datenmodell flach halten.** Legen Sie Ort und Datum direkt in „Veranstaltungen" ab, statt einen weiteren Verweis zu bauen.
* **Direkt verknüpfen.** Verweisen Sie aus „Anmeldungen" zusätzlich unmittelbar auf „Veranstaltungsorte".
* **Wert übernehmen.** Holen Sie den benötigten Wert über ein [berechnetes Feld](/grids/berechnete-felder) herüber, statt eine weitere Verknüpfung anzulegen.

Planen Sie Ihr Datenmodell von Anfang an mit dieser Eigenschaft. Das spart späteres Umbauen.

## Einträge mit Verknüpfungen löschen

::: warning Verknüpfte Einträge sind geschützt
Wird ein Eintrag anderswo referenziert, meldet ApptiveGrid *Löschen nicht möglich* und dazu:

> *Der Eintrag ist noch an einer anderen Stelle referenziert.*

Oder, wenn die verweisenden Einträge benannt werden können:

> *Der Eintrag wird noch von {names} referenziert.*

Lösen Sie zuerst die Verknüpfungen, die auf diesen Eintrag zeigen. Das ist eine Schutzfunktion: Kein Verweis zeigt ins Leere.
:::

Bei vielen Verweisen hilft eine gefilterte Ansicht im verweisenden Grid, um alle betroffenen Einträge zu finden.

## Filtern nach Verknüpfungen

Verknüpfungsfelder unterstützen die Bedingungen *ist leer* und *ist nicht leer*. Bei **Eintrag verknüpfen** vergleichen Sie zusätzlich mit *ist* und *ist nicht* gegen einen ausgewählten Eintrag. Bei **Mehrere Einträge verknüpfen** kommen *enthält eines von*, *enthält keines von* und *enthält alle von* hinzu.

::: tip Unvollständige Datensätze finden
Ein Filter `Veranstaltung` `ist leer` zeigt alle Anmeldungen ohne zugeordnete Veranstaltung. Das ist der schnellste Weg zu Datenlücken nach einem Import.
:::

## Was danach möglich wird

Auf einer Verknüpfung bauen zwei berechnete Feldtypen auf:

* **Wert übernehmen**: holt einen Wert aus dem verknüpften Eintrag, etwa das Veranstaltungsdatum in die Anmeldung
* **Summe berechnen**: summiert über mehrere verknüpfte Einträge, etwa die Positionen einer Rechnung

→ [Berechnete Felder](/grids/berechnete-felder)

## Weiter

* [Berechnete Felder](/grids/berechnete-felder)
* [Spaltentypen-Referenz](/referenz/spaltentypen)
* [Felder anlegen und ändern](/grids/felder)
* [Flow per Button aus einem Eintrag starten](/grids/flow-button)
