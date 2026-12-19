---
url: https://docs.apptivegrid.de/ansichten/timeline.md
description: >-
  Verknüpfte Einträge als Balken auf einem Zeitstrahl darstellen, eine Zeile je
  Raum, Person oder Maschine.
---

# Zeitleiste

Die **Zeitleiste** zeigt, was wann wo belegt ist: eine Zeile je Raum, Person oder Maschine, darin die zugehörigen Buchungen oder Einsätze als Balken auf einem Zeitstrahl. Freie Zeiten und Überschneidungen erkennen Sie auf einen Blick.

**Geeignet für:** Projektplanung, Belegungspläne, Ressourcenübersichten, Personaleinsatz.

::: tip Tarifabhängig
Die Zeitleiste ist tarifabhängig. Der Hinweis der Anwendung lautet: *Die Timeline-Ansicht gehört zum Pro-Plan. Wechsle auf Pro, um sie zu nutzen.* → [Tarif ändern](/spaces/einstellungen#tarif)

Zeilen, die Ihr Tarif nicht einschließt, erscheinen abgeblendet mit einem Schloss (*In deinem Plan gesperrt*). Ein Klick darauf zeigt den Hinweis mit dem Weg zum Tarifwechsel.
:::

## Voraussetzungen

Die Zeitleiste arbeitet mit **zwei verknüpften Grids**. Das macht sie zum passenden Werkzeug für Belegungen.

::: tip Warum zwei Grids
Ein Zeitstrahl braucht **Zeilen** und **Balken**, und das sind zwei verschiedene Dinge: Räume und Buchungen, Mitarbeitende und Einsätze, Maschinen und Aufträge.

Planen Sie Ihr Datenmodell deshalb von Anfang an mit zwei Grids, wenn Sie eine Zeitleiste nutzen möchten.
:::

Zwei Dinge müssen vorhanden sein:

1. **Ein Feld vom Typ _Mehrere Einträge verknüpfen_** im Grid, auf dem die Ansicht liegt. Fehlt es, meldet die Ansicht: *Leg zuerst ein Feld an, das mehrere Einträge verknüpft.*
2. **Ein Datumsfeld im verknüpften Grid** (Typ **Datum** oder **Datum und Uhrzeit**) für den Beginn, am besten ein zweites für das Ende.

→ [Grids verknüpfen](/grids/verknuepfungen)

## Der Aufbau

Ein Beispiel für einen Belegungsplan:

```
Grid „Räume"                    Grid „Buchungen"
├── Name                        ├── Titel
└── Buchungen  ────────────────►├── Von      (Datum)
    (Mehrere Einträge           └── Bis      (Datum)
     verknüpfen)
```

Die Zeitleiste liegt auf **„Räume“**:

* Jeder Raum wird zu einer **Zeile** des Zeitstrahls.
* Die verknüpften **Buchungen** erscheinen als Balken darin.
* Deren Beginn und Ende bestimmen Lage und Länge.

::: tip Das Denkmodell
Das Grid mit der Zeitleiste liefert die **Zeilen**, das verknüpfte Grid die **Balken**.

Bauen Sie das Datenmodell also von der Frage her: *Was soll untereinander stehen?* Räume, Mitarbeitende, Maschinen, Projekte. Das ist das Grid, auf dem die Ansicht liegt.
:::

## Einrichten

1. Legen Sie beide Grids an und verknüpfen Sie sie über ein Feld vom Typ **Mehrere Einträge verknüpfen**.
2. Sorgen Sie dafür, dass das verknüpfte Grid Datumsfelder für Beginn und Ende hat.
3. Klicken Sie in der Seitenleiste unter dem ersten Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Zeitleiste**. Geben Sie einen Namen ein und bestätigen Sie mit **Ansicht anlegen**.
4. Die neue Ansicht meldet *Diese Ansicht ist noch nicht eingerichtet.* Wählen Sie dort zuerst **Verknüpfte Einträge** und danach **Beginn (verknüpftes Grid)**.

Das Ende ergänzen Sie im Menü **…** der Ansicht über **Ansicht einrichten…**. Der Dialog speichert jede Änderung sofort (*Änderungen werden sofort gespeichert.*), mit **Fertig** schließen Sie ihn.

| Einstellung | Bedeutung |
|---|---|
| **Verknüpfte Einträge** | Das Verknüpfungsfeld, aus dem die Balken kommen |
| **Beginn (verknüpftes Grid)** | Datumsfeld im verknüpften Grid |
| **Ende (verknüpftes Grid)** | Zweites Datumsfeld im verknüpften Grid. **Kein Endfeld** zeigt die Balken nur mit ihrem Beginn |

![Die Belegung der Räume als Zeitleiste: eine Zeile je Raum, die Buchungen als Balken](/screenshots/de/ansichten/timeline/zeitleiste.webp)

## In der Zeitleiste arbeiten

| Element | Funktion |
|---|---|
| **Maßstab** | *Tag*, *Woche*, *Monat*, *Jahr* |
| **Heute** und die Pfeile | Springen zum aktuellen Datum und blättern im Zeitraum |
| Monat im Jahresmaßstab | Ein Klick auf einen Monat wechselt in den Monatsmaßstab dieses Monats |
| Linie **Jetzt** | Markiert den aktuellen Zeitpunkt, wenn er im gezeigten Zeitraum liegt |
| Name der Zeile | Ein Klick öffnet den Eintrag der Zeile, etwa den Raum |
| Balken | Ein Klick öffnet den verknüpften Eintrag, etwa die Buchung |

Überschneiden sich Balken einer Zeile, stehen sie untereinander. Doppelbelegungen fallen so sofort auf. Ein verknüpfter Eintrag ohne Bezeichnung erscheint als **Unbenannt**.

**Neu** in der Werkzeugleiste legt eine neue Zeile an, also einen Eintrag im Grid der Ansicht. Über **Felder** legen Sie unter **Felder in Einträgen** fest, welche Felder beim Öffnen eines Eintrags erscheinen. **Filter** und **Sortieren** wirken auf die Zeilen.

::: tip Maßstab nach Planungshorizont

* **Tag** für die Tagesplanung mit Uhrzeiten
* **Woche** für die laufende Einsatzplanung
* **Monat** für Projektphasen
* **Jahr** für Jahresplanung und Auslastung
  :::

## Zeitleiste oder Kalender?

Beide stellen Zeit dar, beantworten aber unterschiedliche Fragen:

| | [Kalender](/ansichten/kalender) | Zeitleiste |
|---|---|---|
| Grundlage | ein Datumsfeld im eigenen Grid | Verknüpfung plus Datumsfelder im verknüpften Grid |
| Aufbau | ein Grid | **zwei Grids** |
| Darstellung | Kalenderblatt | Zeitstrahl mit Zeilen |
| Raster | Tag, Woche, Monat | Tag, Woche, Monat, **Jahr** |
| Stärke | Termine | **Auslastung und Überschneidungen** |

::: tip Wann sich die Zeitleiste lohnt
Wenn Sie nur Termine sehen möchten, nehmen Sie den Kalender. Er ist in einer Minute eingerichtet.

Die Zeitleiste lohnt sich, wenn Sie **nebeneinanderliegende Belegungen** vergleichen möchten: Welcher Raum ist frei? Welche Maschine ist doppelt verplant? Wer hat wann Kapazität?
:::

## Wenn nichts erscheint

| Symptom | Ursache und Lösung |
|---|---|
| *Leg zuerst ein Feld an, das mehrere Einträge verknüpft.* | Im Grid der Ansicht fehlt ein Feld vom Typ **Mehrere Einträge verknüpfen**. Legen Sie es im Grid an |
| *Diese Ansicht ist noch nicht eingerichtet.* | **Verknüpfte Einträge** oder **Beginn (verknüpftes Grid)** ist noch nicht gewählt |
| *Keine verknüpften Einträge mit Datum in diesem Zeitraum.* | Im gezeigten Zeitraum liegen keine Balken. Blättern Sie weiter oder wählen Sie einen größeren **Maßstab** |
| Zeilen ohne Balken | Die Einträge haben keine Verknüpfung, oder das Beginn-Feld der verknüpften Einträge ist leer |
| Abgeblendete Zeilen mit Schloss | Die Zeilen sind in Ihrem Tarif nicht enthalten, siehe Hinweis oben |

::: tip Datenlücken finden
Ein Filter `Von` *ist leer* in einer Tabellenansicht des verknüpften Grids zeigt alle Einträge, die auf der Zeitleiste keinen Balken bekommen. → [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
:::

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Kalender](/ansichten/kalender)
* [Grids verknüpfen](/grids/verknuepfungen)
