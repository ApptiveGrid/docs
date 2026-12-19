---
url: https://docs.apptivegrid.de/formulare/formular-teilen.md
description: >-
  Formulare über Links teilen, per QR-Code weitergeben, in die eigene Website
  einbetten und den Zugriff festlegen.
---

# Formular teilen

Mit einem Link erreicht Ihr Formular alle, die es ausfüllen sollen, auch ohne ApptiveGrid-Konto: die Anmeldung zur Veranstaltung im Newsletter, die Schadensmeldung als QR-Code am Fahrzeug, die Kontaktanfrage auf Ihrer Website. Jede abgesendete Antwort landet als Eintrag in Ihrem Grid.

## Link erstellen

Klicken Sie oben im Formular oder im Formular-Editor auf **Teilen**. Es öffnet sich die Liste der Links mit dem Hinweis:

> *Wer einen Link hat, kann das Formular ohne Anmeldung öffnen und absenden.*

1. Tragen Sie unter **Name** einen Namen für den Link ein, etwa `Newsletter` oder `Messestand`.
2. Klicken Sie auf **Erstellen**.

Der neue Link erscheint in der Liste mit dem Kennzeichen *Öffentliches Formular* und seiner Adresse. Über den Stift benennen Sie ihn später um.

::: tip Der Name ist auch eine Button-Beschriftung
Die Anwendung weist darauf hin: *Der Name ist auch die Beschriftung des Buttons, den ein Aktionsbutton auf einer Seite oder ein Feld „Interne Verknüpfung“ für diesen Link anzeigt.* Wählen Sie deshalb einen Namen, der auch als Button gut lesbar ist, etwa `Anfrage senden`.
:::

Zu jedem Link stehen diese Aktionen bereit:

| Aktion | Wirkung |
|---|---|
| **Zugriff** | festlegen, wer den Link öffnen darf |
| **Link kopieren** | die Adresse in die Zwischenablage legen |
| **Einbetten** | Code für die eigene Website erzeugen |
| **QR-Code** | den Link als Code zum Scannen anzeigen |
| **Vorbelegen…** | einen Link erzeugen, der das Formular bereits ausgefüllt öffnet |
| **Formular öffnen** | das Formular so öffnen, wie Ausfüllende es sehen |
| **Link löschen** | den Link entfernen |

Die Schaltfläche **Teilen** sehen Sie, wenn Ihre Rolle im Space das Anlegen von Links erlaubt.

::: warning Zugriff vor dem Verteilen festlegen
Ein neuer Link steht auf **Alle**: *Jeder, der den Link hat, kann ihn öffnen.* Wird er weitergeleitet, funktioniert er auch dort.

Entscheiden Sie deshalb **vor** dem Verteilen, wer den Link öffnen darf. → [Zugriff beschränken](#zugriff-beschranken)
:::

![Der Dialog zum Teilen mit einem öffentlichen Link und seinen Aktionen](/screenshots/de/formulare/formular-teilen/formular-teilen.webp)

### Mehrere Links auf dasselbe Formular

Ein Formular kann mehrere benannte Links haben. Jeder Link lässt sich einzeln beschränken und wieder löschen. Damit trennen Sie Kanäle: ein Link für den Newsletter, einer für die Website, einer für den Messestand. Endet eine Aktion, löschen Sie nur diesen einen Link, die anderen bleiben gültig.

Wie viele Links je Formular möglich sind, hängt vom Tarif ab. Ist die Grenze erreicht, weist die Anwendung an der Schaltfläche **Erstellen** darauf hin und bietet **Plan upgraden** an.

Alle Links eines Space finden Sie gesammelt in den Space-Einstellungen unter **Links**. → [Externe Links im Überblick](/zusammenarbeit/externe-links)

## Zugriff beschränken

**Zugriff** an einem Link öffnet den Dialog **Wer darf diesen Link öffnen?** mit vier Optionen:

| Option | Bedeutung |
|---|---|
| **Alle** | *Jeder, der den Link hat, kann ihn öffnen.* |
| **Nur angemeldete Nutzer** | *Nur Personen, die bei ApptiveGrid angemeldet sind, können den Link öffnen.* |
| **Nur Mitglieder dieses Spaces** | *Nur Personen, die zu diesem Space hinzugefügt wurden, können den Link öffnen.* |
| **Benutzername und Passwort** | *Besucher brauchen den Benutzernamen und das Passwort, die du unten festlegst.* |

Bestätigen Sie mit **Zugriff speichern**. Am Link zeigt danach ein Kennzeichen die gewählte Stufe, etwa *Space-Mitglieder* oder *Passwort*.

Der Zugriff gilt je Link. Sie können also dasselbe Formular über einen offenen Link auf der Website anbieten und über einen zweiten nur Ihrem Team.

Der Kreis lässt sich außerdem auf Gruppen Ihrer Organisation eingrenzen. → [Links auf Gruppen beschränken](/zusammenarbeit/gruppen#links-auf-gruppen-beschranken)

Alle Einzelheiten zu den Stufen: → [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

## QR-Code

**QR-Code** zeigt den Link als Code: *Scanne ihn, um das Formular am Handy zu öffnen, oder drucke ihn aus.* Das eignet sich für Aushänge, Etiketten, Aufsteller oder Präsentationen.

Im Dialog wählen Sie **Form** (**Quadrate**, **Punkte**, **Abgerundete Quadrate**) und **Farbe** des Codes und laden ihn mit **PNG herunterladen** oder **SVG herunterladen**. Bei einer sehr hellen Farbe erinnert die Anwendung daran, dass der Code gut scanbar bleiben soll: *Diese Farbe ist zu hell für den weißen Hintergrund; der Code lässt sich vielleicht nicht scannen.*

::: tip PNG oder SVG?
Für Bildschirm und E-Mail genügt PNG. Für den Druck auf Plakaten, Aufstellern oder Verpackungen eignet sich SVG: Das Format bleibt in jeder Größe scharf.

Der Download als SVG ist tarifabhängig. Der Hinweis in der Anwendung: *Der Download des QR-Codes als SVG gehört zum Plus-Plan und höher.*
:::

::: warning QR-Codes auf gedrucktem Material
Ein gedruckter QR-Code gehört fest zu seinem Link. Legen Sie für gedrucktes Material einen eigenen, benannten Link an und lassen Sie ihn dauerhaft bestehen. So bleibt der Code gültig, auch wenn Sie andere Links des Formulars löschen.
:::

## Auf der eigenen Website einbinden

**Einbetten** an einem Link erzeugt den Code für Ihre Website: *Füge diesen Code in eine Website ein, um das Formular dort anzuzeigen.*

1. Legen Sie die **Höhe (px)** des Rahmens fest.
2. Schalten Sie bei Bedarf **Höhe an das Formular anpassen** ein. Der Rahmen wird dann bei jedem Schritt so hoch wie das Formular, die eingetragene Höhe gilt zum Start. Ohne den Schalter behält der Rahmen seine Höhe, und ein längeres Formular scrollt darin.
3. Prüfen Sie das Ergebnis in der **Vorschau**, wahlweise in der Breite **Desktop** oder **Handy**.
4. Übernehmen Sie den **Einbettungscode** mit **Code kopieren** und fügen Sie ihn in Ihre Website ein.

::: tip Bei mehrseitigen Formularen die Höhe anpassen lassen
Mehrseitige Formulare und Formulare mit Prüfhinweisen ändern ihre Höhe beim Ausfüllen. Mit **Höhe an das Formular anpassen** wächst der Rahmen mit, und Ihre Besucher scrollen nur die Seite, nicht zusätzlich das Formular.
:::

## Vorausgefüllte Links

**Vorbelegen…** an einem Link öffnet einen Dialog mit den Feldern des Formulars. Sie tragen die Werte ein, mit denen sich das Formular öffnen soll, und erhalten eine Adresse, die diese Werte mitbringt. Die Anwendung erklärt dazu:

> *Trage die Werte ein, mit denen sich das Formular öffnen soll. Die Adresse unten enthält sie, sodass das Formular für alle, die sie öffnen, bereits ausgefüllt ist.*

Typische Anwendungen:

* Kampagnen auseinanderhalten, etwa mit einem versteckten Feld `Quelle`
* wiederkehrende Angaben vorbelegen (Standort, Abteilung, Veranstaltung)

→ [Vorausgefüllte Links](/formulare/vorausgefuellte-links)

## Einen einzelnen Eintrag zur Bearbeitung teilen

Formulare legen nicht nur neue Einträge an. Mit einem **Bearbeitungslink** öffnet ein Formular einen **bestehenden** Eintrag, damit jemand ihn ergänzt oder korrigiert.

Einen Bearbeitungslink legen Sie in derselben Liste an: Namen eintragen und **Bearbeitungslink erstellen** wählen. Seine Adresse erhält er je Eintrag. Die Anwendung weist darauf hin:

> *Bearbeitungslinks bekommen ihre Adresse pro Eintrag: Öffne einen Eintrag im Grid und wähle „Eintrag teilen“.*

→ [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten)

## Link entfernen

**Link löschen** entfernt einen Link nach einer Rückfrage. Die Anwendung nennt dabei die Folge: *Seiten, die diesen Link verwenden, funktionieren dann nicht mehr.* Das gilt ebenso für Personen, die die Adresse gespeichert haben, für gedruckte QR-Codes und für Websites, in die der Link eingebettet ist. Bereits eingegangene Einträge bleiben erhalten.

Links löschen Sie auch in den Space-Einstellungen unter **Links**. → [Externe Links im Überblick](/zusammenarbeit/externe-links)

::: tip Beschränken statt löschen
Soll ein Link nur vorübergehend einem kleineren Kreis offenstehen, ändern Sie seinen **Zugriff**. Die Adresse bleibt dieselbe, und Sie können den Kreis später wieder öffnen.
:::

## Wenn ein Formular nicht erreichbar ist

Öffnet jemand eine Adresse, deren Link gelöscht wurde, erscheint die Meldung:

> **Dieses Formular ist nicht verfügbar**
> *Der Link ist ungültig oder das Formular wurde entfernt.*

Legen Sie in diesem Fall über **Teilen** einen neuen Link an und geben Sie ihn weiter.

## Weiter

* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
* [Vorausgefüllte Links](/formulare/vorausgefuellte-links)
* [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten)
* [Externe Links im Überblick](/zusammenarbeit/externe-links)
