---
url: https://docs.apptivegrid.de/spaces/space-loeschen.md
description: >-
  Einen Space löschen oder eine Freigabe verlassen, und was vorher zu prüfen
  ist.
---

# Space löschen

Ein abgeschlossenes Projekt oder ein Test-Space lässt sich mit wenigen Klicks entfernen. So bleibt Ihre Space-Übersicht aufgeräumt.

::: danger Ein gelöschter Space nimmt alles mit
Die Anwendung weist vor dem Löschen darauf hin:

> *Alle Grids, Ansichten, Formulare und Einträge in diesem Space werden gelöscht. Das lässt sich nicht rückgängig machen.*

Prüfen Sie deshalb die Punkte unten, bevor Sie löschen.
:::

## Vorher prüfen

### 1 · Daten sichern

Ziehen Sie von jedem Grid, dessen Daten Sie behalten wollen, einen [CSV-Export](/grids/csv-export). Eine CSV-Datei enthält die Einträge eines Grids. Ansichten, Formulare, Flows und Seiten gehören nicht dazu.

::: tip Aufbau behalten
Möchten Sie den Aufbau weiterverwenden, [duplizieren](/spaces/space-anlegen#space-duplizieren) Sie den Space vorher. Ohne **Einträge mitkopieren** entsteht eine leere Kopie als Ausgangspunkt für das nächste Projekt.
:::

### 2 · Externe Links prüfen

Öffnen Sie in den [Space-Einstellungen](/spaces/einstellungen) den Reiter **Links**. Dort sehen Sie, welche Zugänge nach außen offen sind.

Mit dem Space enden auch seine Links:

| Link-Typ | Folge |
|---|---|
| Formularlinks | Verteilte Formulare lassen sich nicht mehr öffnen |
| Ansichtslinks | Geteilte Ansichten zeigen keine Daten mehr |
| Portale | Eingebettete Seiten auf Ihrer Website bleiben leer |

::: warning Gedruckte QR-Codes und eingebettete Portale
Ein QR-Code auf einem Aushang oder ein in Ihre Website eingebettetes Portal bleibt im Umlauf. Prüfen Sie vor dem Löschen, wo solche Links verwendet werden, und ersetzen Sie sie rechtzeitig.
:::

→ [Externe Links im Überblick](/zusammenarbeit/externe-links)

### 3 · Personen informieren

Im Reiter **Freigaben** der Space-Einstellungen sehen Sie, wer Zugriff hat. Geben Sie diesen Personen vorher Bescheid. Nach dem Löschen sehen sie beim Öffnen den Hinweis [„Dieser geteilte Space ist nicht mehr verfügbar“](#was-eingeladene-personen-sehen).

## Löschen

Es gibt zwei Wege.

**Über das Menü des Space:**

1. Öffnen Sie das Menü (…) des Space, in der Space-Übersicht oder im Space selbst.
2. Wählen Sie **Löschen**.
3. Bestätigen Sie im Dialog *Space „{Name}“ löschen?* mit **Space löschen**.

**Über die Einstellungen:**

1. Öffnen Sie die [Space-Einstellungen](/spaces/einstellungen), Reiter **Allgemein**.
2. Gehen Sie zum Abschnitt **Gefahrenzone**.
3. Klicken Sie auf **Space löschen** und bestätigen Sie den Dialog.

Danach gelangen Sie zurück zur Space-Übersicht.

## Wer löschen darf

Nur der **Eigentümer** kann einen Space löschen. Für alle anderen [Rollen](/zusammenarbeit/rollen) erscheinen der Menüpunkt **Löschen** und die **Gefahrenzone** nicht.

Ist ein Space mit Ihnen geteilt, können Sie stattdessen die [Freigabe verlassen](#freigabe-verlassen).

## Alternativen zum Löschen

::: tip Oft ist Behalten die bessere Wahl
| Statt zu löschen … | Vorgehen |
|---|---|
| Space wird gerade nicht gebraucht | Umbenennen, etwa mit dem Zusatz „Archiv“, und in der Übersicht mit **Nach hinten** ans Ende stellen |
| Niemand soll mehr hineinschreiben | Unter **Freigaben** alle Rollen auf **Leser** setzen |
| Nur die Links sollen weg | Einzelne Links im Reiter **Links** entfernen, Space behalten |

Die Daten bleiben so verfügbar, falls doch noch etwas gebraucht wird. Zu den Plätzen sagt die Anwendung: *Plätze für Personen mit Bearbeitungsrechten. Leserechte sind kostenfrei.*
:::

## Freigabe verlassen

Einen Space, der mit Ihnen geteilt wurde, entfernen Sie aus Ihrer eigenen Liste, ohne dass sich für andere etwas ändert.

1. Öffnen Sie in der Space-Übersicht das Menü (…) des geteilten Space.
2. Wählen Sie **Freigabe verlassen**.
3. Bestätigen Sie im Dialog *„{Name}“ verlassen?* mit **Freigabe verlassen**.

Der Dialog erklärt die Folgen:

> *Der Space verschwindet aus deiner Liste. Der Space des Besitzers und seine Daten werden nicht gelöscht; du kannst ihn nur wieder öffnen, wenn du erneut eingeladen wirst.*

## Was eingeladene Personen sehen

Öffnet jemand einen geteilten Space, den der Eigentümer gelöscht hat oder zu dem der Zugriff entfernt wurde, erscheint:

> **Dieser geteilte Space ist nicht mehr verfügbar**
>
> *Die Person, die den Space geteilt hat, hat ihn gelöscht, oder dein Zugriff wurde entfernt. Die Freigabe bleibt in deiner Liste, bis du sie verlässt.*

Von dort führt **Freigabe verlassen** zum Aufräumen der eigenen Liste und **Zurück zu den Spaces** zur Übersicht.

## Weiter

* [CSV-Export](/grids/csv-export)
* [Externe Links im Überblick](/zusammenarbeit/externe-links)
* [Sitzplätze](/zusammenarbeit/sitzplaetze)
