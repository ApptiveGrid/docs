---
url: https://docs.apptivegrid.de/zusammenarbeit/externe-links.md
description: >-
  Alle Links eines Space an einer Stelle sehen, kopieren, beschränken,
  umbenennen und löschen.
---

# Externe Links im Überblick

Formulare, Seiten, Ansichten und Flows lassen sich über Links nach außen öffnen. Damit Sie den Überblick behalten, sammelt ApptiveGrid alle Links eines Space an einer Stelle: **Space-Einstellungen → Links**.

> *Alle externen Links dieses Space: Formulare, Seiten, Ansichten und Flows.*

::: tip Eine Seite für alles, was nach außen geht
Links entstehen dort, wo Sie etwas teilen: am Formular, an der Seite, an der Ansicht oder am Auslöser eines Flows. Auf der Seite **Links** laufen sie zusammen. Sie sehen dort auf einen Blick, was geteilt ist und wer es öffnen darf, und können jeden Link direkt verwalten.
:::

Die Seite **Links** sehen Personen mit der Rolle **Admin** und der **Eigentümer**.

## Link-Typen

Die Liste ist nach Typ gegliedert:

| Abschnitt | Bedeutung | Entsteht in |
|---|---|---|
| **Formular-Links** | Link zum Ausfüllen eines Formulars | [Formular teilen](/formulare/formular-teilen) |
| **Bearbeitungslinks** | Link, über den ein vorhandener Eintrag per Formular bearbeitet wird | [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten) |
| **Seiten-Links** | Link auf eine geteilte Seite | [Portal veröffentlichen](/seiten/portal-veroeffentlichen) |
| **Ansichts-Links** | Link auf eine geteilte Ansicht | [Ansicht teilen](/ansichten/ansicht-teilen) |
| **Flow-Auslöser** | Link, der einen Flow startet | [Auslöser](/flows/trigger), [Flow per Webhook starten](/flows/webhook-trigger) |

Jede Zeile zeigt den Namen des Links, das Kennzeichen für den [Zugriff](/zusammenarbeit/zugriff-beschraenken) und die Adresse. Bei Formular-Links und Bearbeitungslinks stehen zusätzlich Grid und Formular dabei. Links ohne Namen erscheinen als **Ohne Namen**.

::: tip Links benennen
Wenn Sie mehrere Links auf dasselbe Formular anlegen, vergeben Sie sprechende Namen wie „Newsletter", „Messestand" oder „Website". So erkennen Sie später jeden Link wieder. Den Namen ändern Sie auf dieser Seite über **Umbenennen**.
:::

## Was Sie mit einem Link tun können

| Aktion | Wirkung | Verfügbar für |
|---|---|---|
| **Link kopieren** | kopiert die Adresse in die Zwischenablage | Formular-, Seiten-, Ansichts-Links, Flow-Auslöser |
| **Öffnen** | öffnet den Link in einem neuen Tab | Formular-, Seiten-, Ansichts-Links, Flow-Auslöser |
| **QR-Code** | zeigt den Link als QR-Code zum Scannen oder Ausdrucken | Formular-, Seiten-, Ansichts-Links, Flow-Auslöser |
| **Einbetten** | liefert den Code, um den Inhalt in eine Website einzubinden | Formular-, Seiten- und Ansichts-Links |
| **Vorausfüllen…** | erstellt eine Adresse, die Felder des Formulars vorbelegt | Formular-Links |
| **Zugriff** | legt fest, wer den Link öffnen darf | alle Links |
| **Umbenennen** | ändert den Namen des Links | alle Links |
| **Löschen** | entfernt den Link | alle Links |

Zum QR-Code sagt die Anwendung: *Scanne den Code, um den Link auf dem Handy zu öffnen, oder drucke ihn aus.* Über **PNG herunterladen** speichern Sie ihn als Bild. Für **SVG herunterladen** gilt: *Der Download des QR-Codes als SVG gehört zum Plus-Plan und höher.*

→ [Vorausgefüllte Links](/formulare/vorausgefuellte-links) · [Portal einbetten](/seiten/portal-einbetten)

### Bearbeitungslinks

Ein Bearbeitungslink hat keine eigene Adresse, denn jeder Eintrag bekommt seine eigene. Die Seite erklärt den Weg:

> *Bearbeitungslinks bekommen ihre Adresse pro Eintrag: Öffne einen Eintrag im Grid und wähle „Eintrag teilen“.*

Zugriff, Name und Löschen verwalten Sie auch für Bearbeitungslinks hier.

## Zugriff beschränken

Soll ein Link bestehen bleiben, aber nicht mehr allen offenstehen, wählen Sie **Zugriff**. Der Dialog **Wer darf diesen Link öffnen?** bietet für jeden Link dieselben vier Optionen:

| Option | Kennzeichen am Link |
|---|---|
| **Alle** | *Alle* |
| **Nur angemeldete Nutzer** | *Angemeldete Nutzer* |
| **Nur Mitglieder dieses Spaces** | *Space-Mitglieder* |
| **Benutzername und Passwort** | *Passwort* |

→ [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

## Link löschen

Wählen Sie **Löschen** und bestätigen Sie mit **Link löschen**. Die Anwendung fragt vorher nach und weist auf die Folgen hin:

> *Alles, was diesen Link nutzt, funktioniert nicht mehr. Das lässt sich nicht rückgängig machen.*

::: warning Gedruckte Codes und eingebettete Inhalte
Ein QR-Code auf einem Aushang oder ein in eine Website eingebettetes Formular führt nach dem Löschen nicht mehr zum Ziel. Prüfen Sie vorher, wo ein Link im Umlauf ist. Für gedrucktes Material lohnt sich ein eigener, dauerhaft bestehender Link mit sprechendem Namen.
:::

## Regelmäßig prüfen

Ein Link bleibt bestehen, bis Sie ihn löschen oder seinen Zugriff ändern. Eine kurze Durchsicht der Liste hält Ihren Space aufgeräumt.

| Anlass | Worauf achten |
|---|---|
| **Projekt abgeschlossen** | Seiten- und Formular-Links des Projekts |
| **Kampagne beendet** | die zugehörigen benannten Formular-Links |
| **Personalwechsel** | Links mit der Einstellung *Alle* und Zugangsdaten, die die Person kannte |
| **Fremdsystem abgeschaltet** | die zugehörigen *Flow-Auslöser* |
| **Regelmäßig, etwa quartalsweise** | alles |

::: tip Nach einem Personalwechsel
Das Entfernen einer Person aus dem Space beendet ihre Freigabe. Links sind davon unabhängig. Für Links mit **Benutzername und Passwort** vergeben Sie über **Zugriff** neue Zugangsdaten.

→ [Personen einladen](/zusammenarbeit/personen-einladen)
:::

## Gut zu wissen

* **Die Liste gilt für einen Space.** Arbeiten Sie mit mehreren Spaces, hat jeder seine eigene Seite **Links**.
* **Space duplizieren.** In der Kopie eines Space werden die Links neu erstellt. Die Kopie hat also eigene Adressen. Die Links des ursprünglichen Space bleiben unverändert.

## Anzahl der Links

::: tip Tarifabhängig
Wie viele Links Sie je Formular, Seite oder Eintrag anlegen können, hängt vom Plan ab. Ist die Grenze erreicht, zeigt die Anwendung einen Hinweis mit dem Weg zu einem höheren Plan.
:::

## Weiter

* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
* [Space-Einstellungen](/spaces/einstellungen)
* [Personen einladen](/zusammenarbeit/personen-einladen)
