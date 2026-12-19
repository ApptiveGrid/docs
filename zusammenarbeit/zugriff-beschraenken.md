---
url: https://docs.apptivegrid.de/zusammenarbeit/zugriff-beschraenken.md
description: >-
  Für Formular-, Seiten-, Ansichts- und Flow-Links festlegen, wer sie öffnen
  darf.
---

# Zugriff auf geteilte Inhalte

Mit einem Link holen Sie Menschen ins Boot, die nicht in Ihrem Space arbeiten: Kundinnen füllen ein Formular aus, Partner sehen eine Ansicht, das Team öffnet eine Seite. Für jeden Link legen Sie fest, wer ihn öffnen darf: alle, nur angemeldete Personen, nur die Mitglieder Ihres Space oder nur, wer Benutzername und Passwort kennt.

::: warning Ein neuer Link steht allen offen
Ohne weitere Einstellung gilt für einen Link die Option **Alle**: *Jeder, der den Link hat, kann ihn öffnen.* Das gilt auch, wenn der Link weitergeleitet oder in einen Chat kopiert wird.

Für Inhalte, die nicht für alle bestimmt sind, wählen Sie eine der anderen Optionen.
:::

## Ein Dialog für alle Links

Die Einstellung funktioniert für jeden Link gleich, egal ob er zu einem Formular, einer Seite, einer Ansicht oder einem Flow gehört. An jedem Link finden Sie die Schaltfläche **Zugriff**. Sie öffnet den Dialog **Wer darf diesen Link öffnen?**

Die Schaltfläche steht überall dort, wo Sie Links verwalten:

* unter **Teilen** am Formular, an der Seite und an der Ansicht
* am Auslöser eines Flows
* gesammelt für den ganzen Space unter **Space-Einstellungen → Links** ([Externe Links im Überblick](/zusammenarbeit/externe-links))

## Die vier Optionen

| Option | Erklärung in der Anwendung | Geeignet für |
|---|---|---|
| **Alle** | *Jeder, der den Link hat, kann ihn öffnen.* | öffentliche Anmeldungen, Kontaktformulare, Umfragen |
| **Nur angemeldete Nutzer** | *Nur Personen, die bei ApptiveGrid angemeldet sind, können den Link öffnen.* | Inhalte, die Sie nicht anonym bereitstellen möchten |
| **Nur Mitglieder dieses Spaces** | *Nur Personen, die zu diesem Space hinzugefügt wurden, können den Link öffnen.* | Internes: Urlaubsanträge, Störungsmeldungen, Team-Seiten |
| **Benutzername und Passwort** | *Besucher brauchen den Benutzernamen und das Passwort, die du unten festlegst.* | Kunden und Partner ohne ApptiveGrid-Konto |

Wählen Sie eine Option und bestätigen Sie mit **Zugriff speichern**.

Am Link zeigt danach ein Kennzeichen, was gilt: *Alle*, *Angemeldete Nutzer*, *Space-Mitglieder* oder *Passwort*.

::: tip Jede Rolle genügt
Für **Nur Mitglieder dieses Spaces** zählt, dass die Person zum Space hinzugefügt wurde. Auch die Rolle *Leser* reicht dafür aus. Sie müssen also niemandem Bearbeitungsrechte geben, nur damit er ein internes Formular ausfüllen kann, und belegen dafür keinen [Platz](/zusammenarbeit/sitzplaetze).
:::

::: tip Angemeldet heißt nicht eingeladen
**Nur angemeldete Nutzer** verlangt ein ApptiveGrid-Konto, aber keine Freigabe für Ihren Space. Soll nur Ihr Team hinein, wählen Sie **Nur Mitglieder dieses Spaces**.
:::

::: tip Zugriff auf einzelne Teams eingrenzen
Gehört Ihr Konto zu einer Organisation (Tarife **Teams** und **Enterprise**), lässt sich ein Link zusätzlich auf die Mitglieder bestimmter Gruppen beschränken. → [Gruppen](/zusammenarbeit/gruppen#links-auf-gruppen-beschranken)
:::

![Der Dialog Zugriff eines Links mit den vier Optionen](/screenshots/de/zusammenarbeit/zugriff-beschraenken/zugriff.webp)

## Benutzername und Passwort {#ansichten-und-portale-benutzername-und-passwort}

Mit dieser Option vergeben Sie ein eigenes Paar aus **Benutzername** und **Passwort** für genau diesen Link. Die Empfänger brauchen kein ApptiveGrid-Konto. Die Option steht für alle Links zur Verfügung, auch für Formulare.

1. Öffnen Sie am Link **Zugriff**.
2. Wählen Sie **Benutzername und Passwort**.
3. Tragen Sie **Benutzername** und **Passwort** ein.
4. Bestätigen Sie mit **Zugriff speichern**.

Danach zeigt die Anwendung die Zugangsdaten noch einmal an, mit Schaltflächen zum Kopieren:

> **Speichere diese Zugangsdaten jetzt**
>
> *Der Link fragt jetzt nach diesem Benutzernamen und Passwort.*

::: warning Das Passwort wird nicht noch einmal angezeigt
Die Anwendung weist ausdrücklich darauf hin:

> *Aus Sicherheitsgründen kann das Passwort nach dem Schließen dieses Dialogs nicht mehr angezeigt werden. Kopiere es jetzt und gib es mit Bedacht weiter. Du kannst jederzeit neue Zugangsdaten festlegen.*

Notieren Sie die Zugangsdaten gleich an sicherer Stelle. Neue Zugangsdaten legen Sie jederzeit über **Zugriff** fest.
:::

::: tip Eigene Zugangsdaten je Empfängerkreis
Legen Sie für denselben Inhalt mehrere Links an und geben Sie jedem eigene Zugangsdaten, zum Beispiel einen Link je Partnerfirma. So ändern Sie den Zugang eines Kreises, ohne allen anderen ein neues Passwort zu schicken. Wie viele Links je Formular, Seite oder Eintrag möglich sind, hängt vom Plan ab.
:::

## Was Besucher sehen

| Einstellung des Links | Beim Öffnen |
|---|---|
| **Alle** | Der Inhalt öffnet sich direkt. |
| **Nur angemeldete Nutzer**, **Nur Mitglieder dieses Spaces** | Wer nicht angemeldet ist, sieht **Anmeldung erforderlich** mit dem Text *Dieser Link ist nur für angemeldete Nutzer oder Mitglieder des Spaces verfügbar.* und der Schaltfläche **Anmelden**. |
| **Benutzername und Passwort** | Der Hinweis **Dieser Link ist geschützt** bittet um die Zugangsdaten: *Gib den Benutzernamen und das Passwort ein, die du mit dem Link bekommen hast.* Im Dialog **Anmelden, um fortzufahren** werden **Benutzername** und **Passwort** eingetragen und mit **Weiter** bestätigt. |

Stimmen die Angaben nicht, meldet der Dialog: *Benutzername oder Passwort stimmen nicht.*

## Was eine geteilte Ansicht zeigt

Besucher einer geteilten Ansicht sehen die Einträge nur lesend. Die Anwendung beschreibt es so:

> *Besucher sehen nur, was diese Ansicht zeigt.*

Filter und die Auswahl der Felder bestimmen also, was nach außen sichtbar ist. Legen Sie für jeden Empfängerkreis eine eigene Ansicht an, zum Beispiel *Offene Aufträge Kunde Nord*.

::: tip Vertrauliches getrennt halten
Kombinieren Sie eine gefilterte Ansicht mit einer Zugriffsbeschränkung. Besonders schützenswerte Daten sind in einem eigenen Grid oder Space am besten aufgehoben.
:::

## Die richtige Option wählen

| Situation | Empfehlung |
|---|---|
| Öffentliches Anmeldeformular | Formular-Link, **Alle** |
| Kundenrückmeldung per QR-Code | Formular-Link, **Alle** |
| Internes Formular fürs Team | Formular-Link, **Nur Mitglieder dieses Spaces** |
| Statusübersicht für einen Kunden | Ansichts-Link, **Benutzername und Passwort** |
| Öffentliche Informationsseite | Seiten-Link, **Alle** |
| Seite nur für Partner | Seiten-Link, **Benutzername und Passwort** |
| Seite nur für eine Abteilung | Seiten-Link, **Nur Mitglieder dieses Spaces**, bei Bedarf mit [Gruppen](/zusammenarbeit/gruppen#links-auf-gruppen-beschranken) |
| Gemeinsame Arbeit an den Daten | kein Link: Personen in den Space [einladen](/zusammenarbeit/personen-einladen) |

## Links mit dem Kennzeichen „Eigener Zugriff"

Trägt ein Link das Kennzeichen **Eigener Zugriff**, hat er eine Einstellung außerhalb der vier Optionen. Der Dialog sagt dazu: *Dieser Link hat eine Einstellung, die dieser Dialog nicht anzeigen kann. Wähle eine Option, um sie zu ersetzen.* Wählen Sie eine der vier Optionen und speichern Sie. Danach gilt eine eindeutige Einstellung.

## Regelmäßig prüfen

Die Seite [Externe Links im Überblick](/zusammenarbeit/externe-links) listet die Links eines Space an einer Stelle: Formular-Links, Bearbeitungslinks, Seiten-Links, Ansichts-Links und Flow-Auslöser. Bei jedem Link steht das Kennzeichen für den Zugriff.

::: tip In die Routine aufnehmen
Sehen Sie diese Liste in regelmäßigen Abständen durch und löschen Sie, was nicht mehr gebraucht wird, besonders nach abgeschlossenen Projekten, beendeten Kampagnen und Personalwechseln.
:::

## Weiter

* [Externe Links im Überblick](/zusammenarbeit/externe-links)
* [Gruppen](/zusammenarbeit/gruppen)
* [Personen einladen](/zusammenarbeit/personen-einladen)
* [Rollen](/zusammenarbeit/rollen)
* [Formular teilen](/formulare/formular-teilen)
