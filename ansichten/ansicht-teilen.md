---
url: https://docs.apptivegrid.de/ansichten/ansicht-teilen.md
description: >-
  Eine Ansicht über Links teilen, per QR-Code weitergeben, in eine Website
  einbetten und den Zugriff festlegen.
---

# Ansicht teilen

Mit einem Link zeigen Sie eine Ansicht auch Personen, die kein ApptiveGrid-Konto haben: dem Kunden den Stand seiner Aufträge, dem Verein den Belegungsplan, der Website eine Liste offener Stellen. Besucher sehen die Ansicht nur lesend und immer mit den aktuellen Daten.

## Link erstellen

Klicken Sie über der Ansicht auf **Teilen**. Unter **Diese Ansicht teilen** steht, was ein Link bewirkt:

> *Jeder mit einem Link sieht die Zeilen dieser Ansicht, nur lesend und ohne Anmeldung. Besucher sehen nur, was diese Ansicht zeigt.*

**Neuer Link** legt einen Link an. Eine Ansicht kann mehrere Links haben, etwa je einen pro Kunde oder Kanal. Über den Stift geben Sie jedem Link einen eigenen Namen. So lässt sich jeder Link einzeln beschränken und wieder löschen.

Zu jedem Link stehen diese Aktionen bereit:

| Aktion | Wirkung |
|---|---|
| **Zugriff** | festlegen, wer den Link öffnen darf |
| **Link kopieren** | die Adresse in die Zwischenablage legen |
| **QR-Code** | den Link als Code zum Scannen anzeigen |
| **Einbetten** | Code für die eigene Website erzeugen |
| **Ansicht öffnen** | die geteilte Ansicht so öffnen, wie Besucher sie sehen |
| **Link löschen** | den Link entfernen |

Die Schaltfläche **Teilen** sehen Sie, wenn Ihre Rolle im Space das Anlegen von Links erlaubt.

::: warning Zugriff vor dem Verteilen festlegen
Ein neuer Link steht auf **Alle**: *Jeder, der den Link hat, kann ihn öffnen.* Wird er weitergeleitet, funktioniert er auch dort.

Entscheiden Sie deshalb **vor** dem Verteilen, wer den Link öffnen darf. → [Zugriff beschränken](#zugriff-beschranken)
:::

![Der Dialog zum Teilen einer Ansicht mit einem Link und seinen Aktionen](/screenshots/de/ansichten/ansicht-teilen/ansicht-teilen.webp)

## Was Empfänger sehen

**Genau das, was die Ansicht zeigt**, im Ansichtstyp der Ansicht: mit ihrem gespeicherten Filter, ihrer Sortierung und den sichtbaren Feldern. Die geteilte Ansicht ist nur lesend.

Besucher können darin:

* einen Eintrag öffnen und seine Felder lesen,
* über **Suchen** nach Einträgen suchen,
* über **Filter** für sich selbst temporär filtern,
* in einer Tabelle über die Spaltenüberschriften sortieren,
* die Einträge über **CSV herunterladen** als Datei laden.

Was Besucher filtern oder sortieren, gilt nur für sie und ändert die Ansicht nicht.

::: warning Filter sind Sichtschutz, kein Zugriffsschutz
Ausgeblendete Felder und Filter verringern, was ankommt. Verlassen Sie sich bei vertraulichen Daten nicht allein darauf: Beschränken Sie zusätzlich den Zugriff auf den Link, oder legen Sie vertrauliche Daten in ein eigenes Grid.
:::

::: tip Eine eigene Ansicht fürs Teilen
Teilen Sie nicht Ihre Arbeitsansicht. Legen Sie über **…** → **Duplizieren** eine Kopie an, blenden Sie alles Interne aus, filtern Sie auf das Nötige und teilen Sie diese. So ändert sich das Geteilte nicht mit, wenn Sie Ihre Arbeitsansicht anpassen.
:::

## Neue Einträge über die Ansicht zulassen

Unter **Formular für Besucher** verbinden Sie die geteilte Ansicht mit einem Formular:

> *Wähle optional ein Formular, mit dem Besucher der geteilten Ansicht neue Einträge hinzufügen können.*

Besucher sehen dann die Schaltfläche **Eintrag hinzufügen**, die das Formular öffnet. Mit **Kein Formular** bleibt die Ansicht ohne diese Schaltfläche.

Zur Auswahl stehen die Formulare des Grids, die einen Link haben. Gibt es keines, weist die Anwendung darauf hin: *Dieses Grid hat noch kein Formular mit Link. Erstelle zuerst einen Link für ein Formular.* → [Formular erstellen](/formulare/formular-erstellen)

::: tip Gemeinsam bearbeiten
Sollen andere bestehende Einträge bearbeiten, laden Sie sie in den Space ein und geben ihnen eine passende Rolle. → [Personen einladen](/zusammenarbeit/personen-einladen) · [Rollen](/zusammenarbeit/rollen)
:::

## QR-Code

**QR-Code** zeigt den Link als Code: *Scanne ihn, um die geteilte Ansicht zu öffnen.* Das eignet sich für Aushänge, Etiketten oder Präsentationen.

Im Dialog wählen Sie **Form** (**Quadrate**, **Punkte**, **Abgerundete Quadrate**) und **Farbe** des Codes und laden ihn mit **PNG herunterladen** oder **SVG herunterladen**.

Der Download als SVG ist tarifabhängig. Der Hinweis in der Anwendung: *Der Download des QR-Codes als SVG gehört zum Plus-Plan und höher.*

## Zugriff beschränken

**Zugriff** an einem Link öffnet den Dialog **Wer darf diesen Link öffnen?** mit vier Optionen:

| Option | Bedeutung |
|---|---|
| **Alle** | *Jeder, der den Link hat, kann ihn öffnen.* |
| **Nur angemeldete Nutzer** | *Nur Personen, die bei ApptiveGrid angemeldet sind, können den Link öffnen.* |
| **Nur Mitglieder dieses Spaces** | *Nur Personen, die zu diesem Space hinzugefügt wurden, können den Link öffnen.* |
| **Benutzername und Passwort** | *Besucher brauchen den Benutzernamen und das Passwort, die du unten festlegst.* |

Bestätigen Sie mit **Zugriff speichern**. Am Link zeigt danach ein Kennzeichen die gewählte Stufe, etwa *Space-Mitglieder* oder *Passwort*.

Bei **Nur angemeldete Nutzer** und **Nur Mitglieder dieses Spaces** lässt sich der Kreis zusätzlich auf Gruppen Ihrer Organisation eingrenzen. → [Links auf Gruppen beschränken](/zusammenarbeit/gruppen#links-auf-gruppen-beschranken)

::: danger Passwort nur einmal sichtbar
Nach dem Speichern zeigt der Dialog Benutzername und Passwort zum Kopieren und weist darauf hin:

> *Aus Sicherheitsgründen kann das Passwort nach dem Schließen dieses Dialogs nicht mehr angezeigt werden. Kopiere es jetzt und gib es mit Bedacht weiter. Du kannst jederzeit neue Zugangsdaten festlegen.*

Notieren Sie beides sofort.
:::

Besucher eines beschränkten Links werden beim Öffnen nach der Anmeldung oder nach den Zugangsdaten gefragt.

Der Zugriff gilt je Link. Sie können also denselben Bestand über einen Link mit Passwort an einen Kunden geben und über einen zweiten nur an Mitglieder des Space.

→ [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

## Ansicht in eine Website einbetten

**Einbetten** an einem Link erzeugt den Code für Ihre Website: *Füge diesen Code in eine Website ein, um die Ansicht dort nur lesend anzuzeigen.*

1. Legen Sie die **Höhe (px)** des Rahmens fest. Die Ansicht scrollt innerhalb des Rahmens.
2. Prüfen Sie das Ergebnis in der **Vorschau**, wahlweise in der Breite **Desktop** oder **Handy**.
3. Übernehmen Sie den **Einbettungscode** mit **Code kopieren**.

Für die eingebettete Ansicht gilt der Zugriff des Links.

## Einen einzelnen Eintrag teilen

Statt der ganzen Ansicht lässt sich auch ein **einzelner Eintrag** teilen: über **Eintrag teilen** im Menü des Eintrags. Die Anwendung erklärt dazu: *Ein Bearbeitungslink öffnet ein Formular mit den Werten dieses Eintrags. Wer es absendet, ändert den Eintrag.*

→ [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten)

## Ansicht in eine Seite einbetten

Innerhalb von ApptiveGrid binden Sie eine Ansicht über den Block **Ansicht** in eine [Seite](/seiten/was-sind-seiten) ein. In den **Ansichts-Einstellungen…** des Blocks steuern Sie, was Besucher der Seite dort tun können, unter anderem **Suche anzeigen**, **Filter anzeigen**, **CSV-Download anzeigen**, **Einträge schreibgeschützt** und **Detailansicht nicht öffnen**.

Für ein Portal ist das oft der passende Weg: Sie kombinieren Text, Erklärungen und mehrere Ansichten auf einer Seite.

→ [Ansichten und Auswertungen einbetten](/seiten/auswertungen)

## Link entfernen

**Link löschen** entfernt einen Link nach einer Rückfrage: *Wer diesen Link nutzt, verliert den Zugriff auf die Ansicht.* Das gilt auch für Personen, die die Adresse gespeichert haben, und für Websites, in die der Link eingebettet ist.

Alle Links eines Space, auch die **Ansichts-Links**, finden Sie gesammelt in den Space-Einstellungen unter **Links**. → [Externe Links im Überblick](/zusammenarbeit/externe-links)

::: tip Links aus früheren Versionen
Ältere Freigabe-Links zeigen die Ansicht weiterhin. Sie tragen den Hinweis: *Das ist ein alter Freigabe-Link: Einträge lassen sich hier nicht öffnen. Bitte den Besitzer der Ansicht um einen neuen Link.* Legen Sie in diesem Fall über **Teilen** → **Neuer Link** einen neuen Link an und geben Sie ihn weiter.
:::

## Weiter

* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
* [Externe Links im Überblick](/zusammenarbeit/externe-links)
* [Spalten verwalten](/ansichten/spalten-verwalten)
