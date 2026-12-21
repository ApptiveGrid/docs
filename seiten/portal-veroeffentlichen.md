---
url: https://docs.apptivegrid.de/seiten/portal-veroeffentlichen.md
description: >-
  Eine Seite über Links teilen, per QR-Code weitergeben und festlegen, wer sie
  öffnen darf.
---

# Portal veröffentlichen

Mit einem Link wird aus einer Seite ein Portal: Kunden sehen den Stand ihrer Aufträge, Partner reichen Unterlagen ein, das Team öffnet sein Dashboard am Bildschirm im Büro. Besucher brauchen dafür kein ApptiveGrid-Konto, und sie sehen immer die aktuellen Daten.

In der Anwendung heißt dieser Schritt **Teilen**. Eine über einen Link geteilte Seite nennen wir in dieser Dokumentation Portal.

## Vorschau

Bevor Sie eine Seite teilen, prüfen Sie sie über **Vorschau** im Kopf der Seite. Die Anwendung erklärt dazu:

> *So sehen Besucher eines Freigabe-Links die Seite.*

Über **Breite der Vorschau** wechseln Sie zwischen **Desktop** und **Mobil**. Ein weiterer Klick auf **Vorschau** führt zurück in den Editor. Einen Link brauchen Sie für die Vorschau nicht.

::: tip Beide Breiten prüfen
Viele Besucher öffnen ein Portal auf dem Smartphone. Ein Blick auf **Mobil** zeigt, ob nebeneinander angeordnete Blöcke und Auswertungen auch dort gut lesbar sind.
:::

## Link erstellen

1. Öffnen Sie die Seite.
2. Klicken Sie im Kopf der Seite auf **Teilen**. Es öffnet sich die Liste der Links mit dem Hinweis: *Wer einen Link hat, kann die Seite ohne Anmeldung öffnen.*
3. Klicken Sie auf **Neuer Link**.

Der neue Link erscheint in der Liste mit seinem Namen, seiner Adresse und einem Kennzeichen für den Zugriff. Über den Stift (**Umbenennen**) geben Sie ihm einen eigenen Namen, etwa `Kunde Nordwind` oder `Intranet`.

Zu jedem Link stehen diese Aktionen bereit:

| Aktion | Wirkung |
|---|---|
| **Zugriff** | festlegen, wer den Link öffnen darf |
| **Link kopieren** | die Adresse in die Zwischenablage legen |
| **Einbetten** | Code für die eigene Website erzeugen → [Portal einbetten](/seiten/portal-einbetten) |
| **QR-Code** | den Link als Code zum Scannen anzeigen |
| **Seite öffnen** | die Seite so öffnen, wie Besucher sie sehen |
| **Link löschen** | den Link entfernen |

Die Schaltfläche **Teilen** sehen Sie, wenn Ihre Rolle im Space das Anlegen von Links erlaubt.

::: warning Zugriff vor dem Verteilen festlegen
Ein neuer Link steht auf **Alle**: *Jeder, der den Link hat, kann ihn öffnen.* Wird er weitergeleitet, funktioniert er auch dort.

Entscheiden Sie deshalb **vor** dem Verteilen, wer den Link öffnen darf. → [Zugriff beschränken](#zugriff-beschranken)
:::

![Der Dialog Teilen einer Seite mit einem Link und seinen Aktionen](/screenshots/de/seiten/portal-veroeffentlichen/veroeffentlichen.webp)

## Zugriff beschränken

**Zugriff** an einem Link öffnet den Dialog **Wer darf diesen Link öffnen?** mit vier Optionen:

| Option | Bedeutung |
|---|---|
| **Alle** | *Jeder, der den Link hat, kann ihn öffnen.* |
| **Nur angemeldete Nutzer** | *Nur Personen, die bei ApptiveGrid angemeldet sind, können den Link öffnen.* |
| **Nur Mitglieder dieses Spaces** | *Nur Personen, die zu diesem Space hinzugefügt wurden, können den Link öffnen.* |
| **Benutzername und Passwort** | *Besucher brauchen den Benutzernamen und das Passwort, die du unten festlegst.* |

Bestätigen Sie mit **Zugriff speichern**. Am Link zeigt danach ein Kennzeichen die gewählte Stufe, etwa *Space-Mitglieder* oder *Passwort*.

Bei **Benutzername und Passwort** vergeben Sie eigene Zugangsdaten für genau diesen Link. Die Empfänger brauchen dafür kein ApptiveGrid-Konto.

::: danger Passwort nur einmal sichtbar
Nach dem Speichern zeigt der Dialog Benutzername und Passwort zum Kopieren und weist darauf hin:

> *Aus Sicherheitsgründen kann das Passwort nach dem Schließen dieses Dialogs nicht mehr angezeigt werden. Kopiere es jetzt und gib es mit Bedacht weiter. Du kannst jederzeit neue Zugangsdaten festlegen.*

Notieren Sie beides sofort. → [Benutzername und Passwort](/zusammenarbeit/zugriff-beschraenken#ansichten-und-portale-benutzername-und-passwort)
:::

Bei **Nur angemeldete Nutzer** und **Nur Mitglieder dieses Spaces** lässt sich der Kreis zusätzlich auf Gruppen Ihrer Organisation eingrenzen. → [Links auf Gruppen beschränken](/zusammenarbeit/gruppen#links-auf-gruppen-beschranken)

Der Zugriff gilt je Link. Seiten, Formulare und Ansichten nutzen denselben Dialog. Alle Einzelheiten zu den Stufen: → [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

## Mehrere Links auf dasselbe Portal

Eine Seite kann mehrere benannte Links haben. Jeder Link lässt sich einzeln beschränken und wieder löschen.

::: tip Zugänge getrennt halten
Legen Sie einen Link je Empfängerkreis an: einen für Kunde A, einen für Kunde B, einen fürs Intranet. Endet eine Zusammenarbeit, löschen Sie nur diesen Link. Alle anderen bleiben gültig, und niemand braucht ein neues Passwort.
:::

Wie viele Links je Seite möglich sind, hängt vom Tarif ab. Ist die Grenze erreicht, weist die Anwendung an der Schaltfläche **Neuer Link** darauf hin und bietet **Plan upgraden** an.

Alle Links eines Space finden Sie gesammelt in den Space-Einstellungen unter **Links**. → [Externe Links im Überblick](/zusammenarbeit/externe-links)

## QR-Code

**QR-Code** zeigt den Link als Code: *Scanne ihn, um die geteilte Seite am Handy zu öffnen, oder drucke ihn aus.* Das eignet sich für Aushänge, Aufsteller und gedrucktes Material.

Im Dialog wählen Sie **Form** (**Quadrate**, **Punkte**, **Abgerundete Quadrate**) und **Farbe** des Codes und laden ihn mit **PNG herunterladen** oder **SVG herunterladen**.

Der Download als SVG ist tarifabhängig. Der Hinweis in der Anwendung: *Der Download des QR-Codes als SVG gehört zum Plus-Plan und höher.*

::: warning QR-Codes auf gedrucktem Material
Ein gedruckter QR-Code gehört fest zu seinem Link. Legen Sie für gedrucktes Material einen eigenen, benannten Link an und lassen Sie ihn dauerhaft bestehen. So bleibt der Code gültig, auch wenn Sie andere Links der Seite löschen.
:::

## Was Besucher sehen

Besucher sehen die Seite so, wie die **Vorschau** sie zeigt, im eingestellten [Seitenlayout](/seiten/seitenlayout).

* **Unterseiten:** Hat die Seite Unterseiten, erhalten Besucher eine Navigation mit dem Eintrag **Start** und den Unterseiten. Sie lässt sich ein- und ausblenden.
* **Eingaben:** [Eingabeblöcke](/seiten/eingabebloecke) lassen sich auch im Portal ausfüllen.
* **Ansichten:** Eingebettete Ansichten sind für Besucher nur lesend. Ob Besucher suchen, filtern, Einträge öffnen oder als CSV laden können, legen Sie in den **Ansichts-Einstellungen…** des Blocks fest. → [Ansichten und Auswertungen einbetten](/seiten/auswertungen)
* **Zugriff:** Bei einem beschränkten Link werden Besucher beim Öffnen nach der Anmeldung oder nach den Zugangsdaten gefragt. → [Was Besucher sehen](/zusammenarbeit/zugriff-beschraenken#was-besucher-sehen)

::: tip Mit den Augen der Besucher prüfen
Öffnen Sie den Link über **Seite öffnen** in einem privaten Browserfenster, also ohne Ihre Anmeldung. So sehen Sie genau das, was Außenstehende sehen, und erkennen, ob eine eingebettete Ansicht die gewünschten Felder zeigt.
:::

::: warning Filter sind Sichtschutz, kein Zugriffsschutz
Ausgeblendete Felder und Filter einer eingebetteten Ansicht verringern, was ankommt. Verlassen Sie sich bei vertraulichen Daten nicht allein darauf: Beschränken Sie zusätzlich den Zugriff auf den Link, oder legen Sie vertrauliche Daten in ein eigenes Grid.
:::

## Link entfernen

**Link löschen** entfernt einen Link nach einer Rückfrage. Die Anwendung nennt dabei die Folge: *Wer diesen Link verwendet, verliert dann den Zugriff auf die Seite.* Das gilt ebenso für Personen, die die Adresse gespeichert haben, für gedruckte QR-Codes und für Websites, in die der Link eingebettet ist. Die Seite selbst bleibt erhalten.

Wer eine Adresse öffnet, deren Link gelöscht wurde, sieht die Meldung **Diese Seite ist nicht verfügbar**. Legen Sie in diesem Fall über **Teilen** → **Neuer Link** einen neuen Link an und geben Sie ihn weiter.

Links löschen Sie auch in den Space-Einstellungen unter **Links**. → [Externe Links im Überblick](/zusammenarbeit/externe-links)

::: tip Beschränken statt löschen
Soll ein Link nur vorübergehend einem kleineren Kreis offenstehen, ändern Sie seinen **Zugriff**. Die Adresse bleibt dieselbe, und Sie können den Kreis später wieder öffnen.
:::

## Weiter

* [Portal einbetten](/seiten/portal-einbetten)
* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
* [Externe Links im Überblick](/zusammenarbeit/externe-links)
