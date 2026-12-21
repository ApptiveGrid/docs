---
url: https://docs.apptivegrid.de/erste-schritte/schnellstart.md
description: >-
  Ein durchgehendes Beispiel. Vom leeren Space über Grid, Einträge und Formular
  bis zur Übersicht für Ihr Team.
---

# In 15 Minuten zur ersten Anwendung

Diese Anleitung baut eine vollständige, kleine Anwendung: eine **Veranstaltungsanmeldung**. Am Ende können sich Menschen über einen Link anmelden, und Sie sehen den Stand auf einen Blick.

Sie lernen dabei die Bausteine kennen, mit denen Sie später jede eigene Anwendung bauen: Space, Grid, Einträge, Formular und Ansicht. Den Abschluss bildet der Ausblick auf die automatische Bestätigung per Flow.

***

## 1 · Space und Grid anlegen (2 Minuten)

1. Klicken Sie in der Space-Übersicht auf **Neuer Space** und wählen Sie unter *Selbst erstellen* die Schaltfläche **Leer starten**. Ist es Ihr erster Space, steht **Leer starten** direkt auf der Übersicht.
2. Tragen Sie als **Name** `Veranstaltungen` ein und bestätigen Sie mit **Space anlegen**.
3. Der neue Space öffnet sich mit dem Hinweis *Dieser Space ist leer*. Klicken Sie auf **Neues Grid**, nennen Sie es `Anmeldungen` und bestätigen Sie mit **Grid anlegen**.

![Der Dialog Neuer Space mit dem Namen Veranstaltungen und der Schaltfläche Space anlegen](/screenshots/de/erste-schritte/schnellstart/schritt-1-space-anlegen.webp)

Das Grid öffnet sich in seiner ersten Ansicht, einer **Tabelle**.

::: tip Lieber mit einer fertigen Lösung starten?
Im Dialog **Neuer Space** führt **Vorlagen ansehen** zu fertigen Spaces, die Sie anpassen können. → [Mit einer Vorlage starten](/erste-schritte/vorlagen)
:::

→ [Space anlegen](/spaces/space-anlegen) · [Ihr erstes Grid](/grids/grid-anlegen)

## 2 · Felder anlegen (3 Minuten)

Das erste Feld soll `Name` heißen. Zeigt das neue Grid bereits ein Feld, öffnen Sie dessen Menü, wählen **Feld bearbeiten** und benennen es um.

Legen Sie dann über **Feld hinzufügen** am rechten Ende der Spaltenköpfe diese Felder an:

| Name | Typ |
|---|---|
| `E-Mail` | E-Mail |
| `Personen` | Zahl |
| `Status` | Einzelauswahl mit den Optionen `Neu`, `Bestätigt`, `Abgesagt` |

Den Typ wählen Sie beim Anlegen des Feldes aus. Bei der Einzelauswahl tragen Sie die Optionen über **Option hinzufügen** ein.

![Die Auswahl des Spaltentyps beim Anlegen eines Feldes](/screenshots/de/erste-schritte/schnellstart/schritt-2-spaltentyp-waehlen.webp)

Danach steht das Grid mit seinen Feldern:

![Das Grid Anmeldungen mit den Feldern Name, E-Mail, Personen und Status](/screenshots/de/erste-schritte/schnellstart/schritt-2-grid-mit-feldern.webp)

::: tip Der Typ ist die wichtigste Entscheidung
Ein E-Mail-Feld ist auf Adressen ausgelegt, mit einem Zahlenfeld lässt sich rechnen, und eine Einzelauswahl wird später zu den Spalten eines Kanban-Boards. Wählen Sie den Typ deshalb passend zum Inhalt.

→ [Spaltentypen-Referenz](/referenz/spaltentypen)
:::

## 3 · Erste Einträge erfassen (2 Minuten)

Tragen Sie zwei oder drei Testanmeldungen ein, damit Sie in den nächsten Schritten etwas sehen.

1. Klicken Sie unter der Tabelle auf **Eintrag hinzufügen**.
2. Schreiben Sie die Werte direkt in die Zellen, zum Beispiel `Kim Beispiel`, `kim@example.com`, `2` und den Status `Neu`.
3. **Öffnen** an einer Zeile zeigt den Eintrag mit allen Feldern auf einen Blick.

→ [Einträge](/grids/eintraege)

## 4 · Formular erstellen (3 Minuten)

Über ein Formular tragen sich die Gäste selbst ein. Sie tippen keine Anmeldung mehr ab.

1. Klicken Sie in der Seitenleiste unter dem Grid `Anmeldungen` auf **Ansicht oder Formular hinzufügen** und wählen Sie **Formular hinzufügen**. Nennen Sie es `Anmeldung` und bestätigen Sie mit **Formular anlegen**.
2. Das Formular öffnet sich im Editor. Es enthält zunächst alle Felder des Grids.
3. Entfernen Sie im Reiter **Felder** das Feld `Status`.
4. Wählen Sie `Name` aus und schalten Sie **Pflichtfeld** ein. Wiederholen Sie das für `E-Mail`.
5. Tragen Sie im Reiter **Einstellungen** einen **Titel** ein, etwa `Anmeldung zum Sommerfest`.
6. Sichern Sie mit **Speichern**.

Die **Vorschau** neben den Reitern zeigt das Formular so, wie es Ihre Gäste sehen. Sie sendet keine Antworten.

::: tip Status gehört nicht ins Formular
Der Status ist eine interne Angabe, die Sie vergeben, nicht die anmeldende Person. Was das Formular nicht abfragt, füllen Sie später im Grid aus.
:::

→ [Formular erstellen](/formulare/formular-erstellen)

## 5 · Formular teilen (1 Minute)

1. Klicken Sie im Editor oder im geöffneten Formular auf **Teilen**.
2. Geben Sie dem Link einen Namen, etwa `Sommerfest`, und bestätigen Sie mit **Erstellen**.
3. Geben Sie den Link mit **Link kopieren** weiter oder nutzen Sie den **QR-Code**, zum Beispiel für einen Aushang.
4. Testen Sie das Formular selbst über **Formular öffnen**.

::: danger Der Link ist öffentlich
*Wer einen Link hat, kann das Formular ohne Anmeldung öffnen und absenden.* Für ein Sommerfest ist das gewollt. Bei internen oder sensiblen Formularen beschränken Sie den Zugriff, bevor Sie den Link weitergeben.

→ [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
:::

Senden Sie das Formular einmal mit Ihrer eigenen Adresse ab. Der Eintrag erscheint im Grid.

::: tip Tarifabhängig
Wie viele Formulare und Links Sie anlegen können, hängt von Ihrem Tarif ab. Die Anwendung weist an der jeweiligen Stelle darauf hin.
:::

→ [Formular teilen](/formulare/formular-teilen)

## 6 · Überblick schaffen (3 Minuten)

Legen Sie zwei zusätzliche [Ansichten](/ansichten/was-ist-eine-ansicht) auf dasselbe Grid. Jede beantwortet eine andere Frage.

**Kanban „Nach Status"** zeigt, wo jede Anmeldung steht.

1. Klicken Sie in der Seitenleiste unter dem Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Kanban**.
2. Tragen Sie als **Name** `Nach Status` ein und bestätigen Sie mit **Ansicht anlegen**.
3. Wählen Sie als **Statusfeld** das Feld `Status`. Jede Option wird zu einer Spalte: `Neu`, `Bestätigt`, `Abgesagt`. Die Karten ziehen Sie von einer Spalte in die nächste.
4. Öffnen Sie im Menü der Ansicht **Ansicht einrichten…** und wählen Sie bei **Summe pro Spalte** das Feld `Personen`. So wissen Sie, wie viele Menschen bestätigt sind.

**Tabelle „Offen"** zeigt nur, was noch zu tun ist.

1. Legen Sie auf demselben Weg eine weitere Ansicht vom Typ **Tabelle** mit dem Namen `Offen` an.
2. Öffnen Sie **Filter**, wählen Sie **Bedingung hinzufügen** und filtern Sie das Feld `Status` auf den Wert `Neu`.
3. Sichern Sie mit **Filter in der Ansicht speichern**.

::: tip Alle Ansichten zeigen dieselben Daten
Sie legen keine Kopien an. Ändern Sie einen Eintrag im Kanban-Board, gilt die Änderung für alle Ansichten.
:::

→ [Kanban](/ansichten/kanban) · [Filtern, sortieren, gruppieren](/ansichten/filtern-sortieren-gruppieren)

## 7 · Ausblick: Bestätigung automatisieren

Mit einem Flow erhält jede Person nach der Anmeldung automatisch eine E-Mail. Sie legen ihn im Bereich **Flows** des Space über **Neuer Flow** an. Der passende Auslöser heißt **Eintrag per Formular**, die passende Aktion **E-Mail senden**. Mit **Flow testen** probieren Sie den Ablauf aus, bevor er für alle gilt.

→ [Ersten Flow bauen](/flows/ersten-flow-bauen)

***

## Was Sie jetzt haben

```
Space „Veranstaltungen"
│
└── Grid „Anmeldungen"
    ├── Ansicht „Tabelle"             (Tabelle)
    ├── Ansicht „Offen"               (Tabelle, gefiltert)
    ├── Ansicht „Nach Status"         (Kanban)
    └── Formular „Anmeldung"          → per Link geteilt
```

Eine funktionierende Anwendung: Erfassung über ein Formular und Übersicht für Ihr Team.

## Naheliegende nächste Schritte

| Ziel | Weg |
|---|---|
| Bestätigung automatisch versenden | [Ersten Flow bauen](/flows/ersten-flow-bauen) |
| Anmeldungen einer Veranstaltung zuordnen | Zweites Grid `Veranstaltungen`, [verknüpfen](/grids/verknuepfungen) |
| Teilnehmerliste veröffentlichen | [Seite mit eingebetteter Ansicht](/seiten/auswertungen) |
| Kollegen mitarbeiten lassen | [Personen einladen](/zusammenarbeit/personen-einladen) |
| Auf Änderungen reagieren, etwa Absagen | [Auslöser eines Flows](/flows/trigger) |
| Bestätigung erst nach Prüfung | [Seiten in Flows](/flows/seiten-in-flows) |

## Weiter

* [Was ist ApptiveGrid](/erste-schritte/was-ist-apptivegrid): die Begriffe im Zusammenhang
* [Die Oberfläche im Überblick](/erste-schritte/oberflaeche)
* [Mit einer Vorlage starten](/erste-schritte/vorlagen)
