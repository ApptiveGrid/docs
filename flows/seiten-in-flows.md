---
url: https://docs.apptivegrid.de/flows/seiten-in-flows.md
description: Seiten als Oberfläche innerhalb eines Flows anzeigen.
---

# Seiten in Flows

Ein Flow kann eine [Seite](/seiten/was-sind-seiten) anzeigen und auf eine Eingabe warten. Damit werden aus Automatisierungen geführte Prozesse mit Menschen darin: Genehmigungen, Rückfragen, mehrstufige Erfassung.

## Die drei beteiligten Schritte

| Schritt | Art | Beschreibung in der Oberfläche |
|---|---|---|
| **Flow-Formular** | Auslöser | *Startet den Flow mit einer Seite* |
| **Flow-Formularseite** | Aktion | *Zeigt eine Seite an, die jemand ausfüllt oder liest* |
| **Link zur Seite erstellen** | Aktion | *Erstellt einen Link zu einer Seite im Flow* |

## Seite als Einstieg

Der Auslöser **Flow-Formular** startet den Flow, sobald jemand die erste Seite abschickt. Wählen Sie diesen Auslöser, legt der Editor direkt dahinter einen Schritt **Flow-Formularseite** an. Dort wählen Sie die Seite.

Der Auslöser zeigt den Link zur ersten Seite und erklärt:

> *Teile diesen Link, um die erste Seite des Flows zu öffnen. Sobald jemand die Seite abschickt, startet der Flow.*

Mit **Link kopieren** übernehmen Sie den Link, mit **Seite öffnen** sehen Sie die Seite an. Der Link steht dort auch als QR-Code. Die Anwendung nennt drei Wege, ihn weiterzugeben:

* *als QR-Code zum Scannen*
* *auf deiner Website oder im Intranet*
* *in einer E-Mail oder Chat-Nachricht*

**Geeignet für:** Störungsmeldungen, Bestellungen, Anträge. Alles, was mit einer Eingabemaske beginnt.

## Seite mitten im Ablauf

Die Aktion **Flow-Formularseite** zeigt eine Seite an und lässt den Lauf dort warten. Er geht weiter, sobald jemand die Seite abschickt.

```
Auslöser: Flow-Formular      →  Antrag erfassen
   ↓
Flow-Formularseite           →  erste Seite: die Angaben
   ↓
Eintrag erstellen            →  Antrag speichern
   ↓
Flow-Formularseite           →  zweite Seite: Zusammenfassung bestätigen
   ↓
E-Mail senden                →  Bestätigung verschicken
```

Wer eine Seite abschickt, sieht direkt die nächste Seite desselben Laufs, sobald der Flow sie erreicht. Folgt für diese Person keine Seite mehr, erscheint: **Danke, du bist fertig**.

Solange ein Lauf an einer Seite wartet, hat er im Reiter [Läufe](/flows/durchlaufhistorie) den Status **Wartet**.

### Einstellungen der Flow-Formularseite

| Einstellung | Bedeutung |
|---|---|
| **Seite** | *Diese Seite sehen Nutzer, sobald der Flow diesen Schritt erreicht.* |
| **Als Formular anzeigen** | *Nutzer füllen die Seite aus und setzen den Flow mit dem Button fort.* |
| **Button-Beschriftung** | Text des Buttons, mit dem die Seite abgeschickt wird |
| **Vorbelegung** | *Werte, mit denen die Eingabefelder der Seite starten. Sie dürfen Ausdrücke enthalten.* |

::: tip Mit Vorbelegung Arbeit abnehmen
Füllen Sie Eingabefelder mit Werten aus vorherigen Schritten vor, etwa mit Name und Betrag aus dem Antrag. Die Person prüft dann nur noch und ergänzt, was fehlt. → [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
:::

## Später weitermachen über einen Link

Soll eine andere Person die Seite ausfüllen, oder dieselbe Person zu einem späteren Zeitpunkt, braucht sie einen Link. **Link zur Seite erstellen** erzeugt ihn. Sie verschicken ihn per E-Mail, und die Person öffnet ihn, wann es passt.

```
Auslöser: Eintrag geändert         (Status ist „Freigabe nötig")
   ↓
Link zur Seite erstellen           →  Link auf die Freigabeseite
   ↓
E-Mail senden                      →  verschickt den Link
   ↓
Flow-Formularseite                 →  Lauf wartet auf die Freigabe
   ↓
Eintrag aktualisieren              →  Status setzen
```

Im Schritt *Link zur Seite erstellen* wählen Sie unter **Verknüpfter Schritt**, welche Seite der Link öffnet:

> *Der Link öffnet die Seite eines Flow-Formular-Schritts, den der Lauf nach diesem Schritt erreicht; ein Formular davor oder auf einem anderen Zweig wird nie erreicht.*

Legen Sie deshalb zuerst die Flow-Formularseite an und wählen Sie sie dann im Link-Schritt aus.

::: tip Der Weg zu echten Genehmigungsprozessen
Diese Kombination macht aus einer Automatisierung einen Prozess, der über Tage funktioniert: Die vorgesetzte Person bekommt eine E-Mail, klickt den Link, sieht die Daten, entscheidet. Danach läuft der Flow weiter.
:::

::: tip Wartende Läufe selbst öffnen
Im Reiter **Läufe** öffnet **Seite öffnen** die Seite, an der ein Lauf wartet. So erledigen Sie einen Schritt selbst, wenn die zuständige Person nicht erreichbar ist. → [Durchlaufhistorie](/flows/durchlaufhistorie#wartende-laufe-fortsetzen-oder-abbrechen)
:::

## Seite vorbereiten

Eine Seite für einen Flow hat eine klare Aufgabe: eine Person durch genau einen Schritt führen.

::: tip Nur zeigen, worum es geht

* **Kontext anzeigen**: Was soll entschieden werden? Zeigen Sie die relevanten Angaben auf der Seite an.
* **Entscheidung erfassen**: Eine Eingabe **Ja / Nein** ist für eine Freigabe klarer als ein Freitextfeld.
* **Rückfragen bedingt einblenden**: Bei Ablehnung ein Begründungsfeld, über [bedingte Sichtbarkeit](/seiten/sichtbarkeit).
* **Eingabeschlüssel vergeben**: Die eingegebenen Werte verwenden Sie später im Flow über den **Eingabeschlüssel** der jeweiligen Eingabe.
  :::

→ [Eingabeblöcke](/seiten/eingabebloecke) · [Daten zwischen Schritten](/flows/daten-zwischen-schritten)

## Seite bearbeiten

In den Einstellungen der Flow-Formularseite stehen unter der gewählten Seite zwei Schaltflächen:

| Schaltfläche | Wirkung |
|---|---|
| **Neue Seite** | Legt eine neue Seite an und wählt sie für den Schritt aus |
| **Seite bearbeiten** | Öffnet die gewählte Seite zum Gestalten |

Umgekehrt zeigen die Seiteneinstellungen unter **Verwendung in Flows**, welche Flows eine Seite anzeigen.

::: warning Vor dem Löschen einer Seite nachsehen
Prüfen Sie vor dem Löschen einer Seite den Abschnitt **Verwendung in Flows**. Ein Flow, der die Seite anzeigt, braucht danach eine andere Seite.
:::

## Testen

Probieren Sie einen Flow mit Seiten einmal vollständig aus, bevor Sie den Link weitergeben: Öffnen Sie die erste Seite über den Link des Auslösers, füllen Sie sie aus und verfolgen Sie den Lauf im Reiter **Läufe**. So fallen auch Dinge in der Seite selbst auf, etwa ein Eingabeschlüssel, der nicht passt, oder ein Pflichtfeld an der falschen Stelle.

→ [Flows testen](/flows/testen)

## Weiter

* [Auslöser](/flows/trigger)
* [Aktionen](/flows/aktionen)
* [Was sind Seiten](/seiten/was-sind-seiten)
