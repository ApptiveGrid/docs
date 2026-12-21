---
url: https://docs.apptivegrid.de/flows/durchlaufhistorie.md
description: >-
  Die Läufe eines Flows einsehen, wartende Läufe fortsetzen und Fehler
  nachvollziehen.
---

# Durchlaufhistorie

Jede Ausführung eines Flows ist ein **Lauf**. Der Reiter **Läufe** im Flow zeigt, was der Flow getan hat: wann er gestartet ist, wie weit er kam und was jeder Schritt ausgegeben hat. So prüfen Sie nach einer Änderung, ob alles wie gewünscht läuft, und finden die Stelle, an der ein Lauf stehen geblieben ist.

## Die Liste

Ein Flow hat zwei Reiter: **Editor** und **Läufe**. Die Liste der Läufe beginnt mit dem neuesten.

| Spalte | Bedeutung |
|---|---|
| **Status** | Stand des Laufs |
| **Gestartet** | Datum und Uhrzeit des Starts |
| **Dauer** | Wie lange der Lauf gedauert hat |
| **Schritte** | Anzahl der ausgeführten Schritte |

Der Pfeil am Ende einer Zeile öffnet den Lauf (**Lauf öffnen**). Bei vielen Läufen blättern Sie mit **Zurück** und **Weiter**.

Ist ein Flow noch nie gelaufen, steht dort: *Dieser Flow ist noch nicht gelaufen.*

![Die Liste der Läufe eines Flows mit Status, Start, Dauer und Schritten](/screenshots/de/flows/durchlaufhistorie/durchlaeufe.webp)

## Status

| Status | Bedeutung |
|---|---|
| **Angelegt** | Der Lauf ist angelegt und hat noch nicht begonnen |
| **Läuft** | Der Lauf ist gerade in Arbeit |
| **Wartet** | Der Lauf wartet, etwa auf eine Seite, die noch niemand abgeschickt hat |
| **Fertig** | Vollständig durchgelaufen |
| **Fehlgeschlagen** | An einem Schritt abgebrochen |

::: tip „Wartet" gehört zum Ablauf
Dieser Status tritt planmäßig auf, wenn ein Flow auf eine [Seite](/flows/seiten-in-flows) wartet, die noch niemand abgeschickt hat.

Sammeln sich wartende Läufe, prüfen Sie, ob die zugehörigen Links bei den richtigen Personen angekommen sind.
:::

## Einen Lauf ansehen

Ein geöffneter Lauf zeigt oben Status, Startzeit und Dauer. Darunter stehen die Schritte in der Reihenfolge, in der sie gelaufen sind, jeweils mit Name, Art des Schritts, Status und Uhrzeit.

Zu jedem Schritt lassen sich diese Bereiche aufklappen:

| Bereich | Zeigt |
|---|---|
| **Ausgabe** | Was der Schritt an die folgenden Schritte weitergegeben hat. Ohne Ausgabe steht dort: *Dieser Schritt hat keine Ausgabe erzeugt.* |
| **Metadaten** | Zusätzliche Angaben zum Schritt, sofern vorhanden |
| **Ereignisse** | Was während des Schritts geschehen ist |

::: tip Echte Werte statt Vermutungen
Die **Ausgabe** zeigt, was tatsächlich durch den Flow gelaufen ist, nicht die Einstellungen. Das ist der schnellste Weg zu verstehen, warum ein Flow sich so verhalten hat.
:::

## Wartende Läufe fortsetzen oder abbrechen

Ein Lauf, der noch nicht beendet ist, bietet zwei Aktionen:

| Aktion | Wirkung |
|---|---|
| **Seite öffnen** | Öffnet die Seite, an der der Lauf wartet, in einem neuen Tab. Verfügbar, wenn der Flow eine Flow-Formularseite enthält. Die Aktion steht in der Liste der Läufe und im geöffneten Lauf. |
| **Lauf abbrechen** | Beendet einen Lauf mit dem Status *Angelegt* oder *Wartet*. |

Vor dem Abbrechen fragt die Anwendung nach:

> **Diesen Lauf abbrechen?**
>
> *Der Lauf stoppt, wo er steht. Bereits abgeschlossene Schritte werden nicht rückgängig gemacht.*

**Geeignet für:** eine Freigabe selbst erledigen, wenn die zuständige Person nicht erreichbar ist, oder Testläufe aufräumen, die niemand mehr abschließt.

## Läufe im Editor

Auch der Editor zeigt Läufe, direkt auf der Zeichenfläche. Über die Auswahl **Lauf** bestimmen Sie, welcher Lauf zu sehen ist:

| Auswahl | Zeigt |
|---|---|
| **Kein Lauf angezeigt** | Nur den Aufbau des Flows |
| **Letzter Lauf** | Immer den neuesten Lauf |
| **Testlauf** | Den Lauf, den Sie zuletzt über **Flow testen** gestartet haben |
| Ein einzelner Lauf | Einen der früheren Läufe. Jeder Eintrag nennt die Zahl der Schritte und die Schritte, die der Lauf genommen hat. |

**Läufe neu laden** aktualisiert die Auswahl.

Die Schritte des gewählten Laufs tragen eine Markierung. Ein Klick darauf zeigt das **Schritt-Ergebnis** oder, bei einem Fehler, **Schritt fehlgeschlagen** mit der Fehlermeldung. Im Kontextmenü eines Schritts führt **Schritt im Lauf anzeigen** ebenfalls dorthin. Bei einem Schritt, der Einträge lädt, nennt die Markierung die Zahl der gefundenen Einträge.

Wartet der gezeigte Lauf an einer Seite, erscheint neben **Flow testen** die Schaltfläche **Seite öffnen**:

> *Die Seite, an der dieser Lauf wartet. Fülle sie aus und schicke sie ab, dann läuft er weiter.*

::: tip Der gewählte Lauf liefert auch die Werte
Die Variablenauswahl in den Schritt-Einstellungen zeigt die Ausgaben des Laufs, den Sie hier gewählt haben. → [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
:::

## Fehler nachvollziehen

Ein bewährtes Vorgehen:

1. **Wo bricht es ab?** Der Schritt mit dem Status *Fehlgeschlagen* zeigt die Stelle. Die Spalte *Schritte* zeigt, wie weit der Lauf kam.
2. **Was kam an?** Am letzten erfolgreichen Schritt die **Ausgabe** prüfen.
3. **Was wurde erwartet?** Häufig passt ein Format nicht.
4. **Korrigieren und wiederholen.** Im geöffneten Lauf bietet ein fehlgeschlagener Schritt **Erneut ausführen**.

Hat ein Schritt keine Fehlermeldung aufgezeichnet, steht dort: *Der Schritt ist fehlgeschlagen, aber es wurde keine Fehlermeldung aufgezeichnet.*

## Was Endanwender sehen

Wer eine Seite eines Flows ausfüllt, sieht vom Ablauf dahinter nur das Nötige:

| Situation | Anzeige |
|---|---|
| Für diese Person folgt keine weitere Seite | **Danke, du bist fertig** mit dem Text *Für dich gibt es in diesem Flow keine weiteren Schritte.* |
| Das Abschicken gelingt nicht | **Deine Antwort konnte nicht gesendet werden** |

::: tip Diese Meldung ist Ihr Stichwort
Meldet jemand, dass sich eine Seite nicht abschicken lässt, sehen Sie im Reiter **Läufe** des betreffenden Flows nach. Der jüngste Lauf steht ganz oben, mit dem Schritt, an dem er steht.
:::

## Benachrichtigung bei Fehlern

Scheitert ein Lauf, verschickt ApptiveGrid eine E-Mail. Sie nennt den Flow, den Space und die Fehlermeldung des Schritts, an dem der Lauf endete. So erfahren die Verantwortlichen von einem Problem, ohne selbst nachsehen zu müssen.

**Empfänger** sind alle Personen mit der Rolle **Admin** im Space.

Die E-Mail sagt, welcher Fall vorliegt:

| Die E-Mail sagt | Bedeutung |
|---|---|
| Ein Fehler ist aufgetreten | Einzelner fehlgeschlagener Lauf, der Flow läuft weiter |
| Der Flow wurde gestoppt | Der Flow ist ausgeschaltet und läuft erst nach dem Einschalten wieder |

::: warning Wiederholt derselbe Fehler schaltet den Flow aus
Scheitern drei Läufe hintereinander mit derselben Fehlermeldung, schaltet ApptiveGrid den Flow aus. Der [Schalter](/flows/was-ist-ein-flow#ein-und-ausschalten) steht dann auf *aus*, und es starten keine neuen Läufe, bis Sie den Flow wieder einschalten. Ein erfolgreicher Lauf dazwischen beginnt die Zählung neu.

Sehen Sie im Reiter **Läufe** nach, an welchem Schritt die letzten Läufe gescheitert sind, und beheben Sie die Ursache, bevor Sie wieder einschalten.
:::

::: tip Wer die E-Mail bekommt
Personen mit den Rollen **Bearbeiter** oder **Leser** erhalten keine Fehlermeldung. Wer für einen produktiven Flow verantwortlich ist, braucht die Rolle [Admin](/zusammenarbeit/rollen).
:::

## Regelmäßig hineinsehen

Sehen Sie bei produktiven Flows regelmäßig in den Reiter **Läufe**, besonders in den ersten Tagen nach einer Änderung. Ein Flow, der zu oft oder mit unerwarteten Werten durchläuft, hat den Status *Fertig* und fällt nur dort auf.

::: tip Viele Läufe sind auch ein Befund
Wächst die Liste schneller als erwartet, lohnt ein Blick auf den Auslöser:

* *Eintrag geändert* ohne Bedingung startet bei jeder Änderung
* Eine Aktion, die in das auslösende Grid schreibt, ist dort ein neues Ereignis
  :::

## Weiter

* [Flows testen](/flows/testen)
* [Auslöser](/flows/trigger)
* [Häufige Fehlermeldungen](/fehlerbehebung/haeufige-fehlermeldungen)
