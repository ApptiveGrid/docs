---
url: https://docs.apptivegrid.de/formulare/vorausgefuellte-links.md
description: Formularlinks mit bereits eingetragenen Werten erzeugen und einsetzen.
---

# Vorausgefüllte Links

Ein **vorausgefüllter Link** öffnet ein Formular, in dem bestimmte Felder bereits befüllt sind. Ausfüllende müssen weniger eingeben, und Sie erfahren mehr über den Zusammenhang: aus welchem Kanal eine Anfrage kommt, zu welcher Veranstaltung eine Anmeldung gehört, an welchem Standort etwas gemeldet wurde.

## Link erzeugen

1. Klicken Sie im Formular auf **Teilen**.
2. Wählen Sie an einem Link mit dem Kennzeichen *Öffentliches Formular* die Aktion **Vorbelegen…**.

Es öffnet sich der Dialog *Vorbelegter Link für „…“* mit den Feldern des Formulars:

> *Trage die Werte ein, mit denen sich das Formular öffnen soll. Die Adresse unten enthält sie, sodass das Formular für alle, die sie öffnen, bereits ausgefüllt ist.*

Tragen Sie die gewünschten Werte ein. Vorbelegt werden nur die Felder, die Sie hier ausfüllen. Unter **Vorbelegter Link** steht die fertige Adresse. Sie können sie:

| Aktion | Wirkung |
|---|---|
| **Link kopieren** | die Adresse in die Zwischenablage legen |
| **Formular öffnen** | das vorausgefüllte Formular zur Kontrolle öffnen |
| **PNG herunterladen** / **SVG herunterladen** | die Adresse als QR-Code laden, mit wählbarer **Form** und **Farbe** |

Der vorausgefüllte Link ist eine Adresse, die Sie weitergeben. Brauchen Sie mehrere Varianten, erzeugen Sie im selben Dialog nacheinander mehrere Adressen und bewahren Sie jede dort auf, wo Sie sie verwenden.

::: tip Welche Felder sich vorbelegen lassen
Der Dialog zeigt alle Felder des Formulars, die sich vorbelegen lassen. Anhänge, Unterschriften, Einträge und Personen gehören nicht dazu. Enthält ein Formular nur solche Felder, weist die Anwendung darauf hin: *Dieses Formular hat keine Felder, die sich vorbelegen lassen (Anhänge, Unterschriften, Einträge und Personen nicht).*
:::

## Typische Anwendungen

### Herkunft mitschreiben

Legen Sie im Grid ein Feld `Quelle` an, nehmen Sie es ins Formular auf und stellen Sie es dort auf **Versteckt**. Erzeugen Sie dann je Kanal eine Adresse mit einem anderen Wert: `Newsletter`, `Website`, `Messe`.

Ausfüllende sehen das Feld nicht. Sie sehen später in einer nach `Quelle` gruppierten Ansicht, über welchen Kanal wie viele Antworten gekommen sind.

::: tip Ein bewährtes Muster
Verstecktes Feld und vorausgefüllter Link zusammen halten Kampagnen auseinander, ohne dass Ausfüllende etwas zusätzlich angeben.

Versteckte Felder sind tarifabhängig. Der Hinweis in der Anwendung: *Versteckte Felder gibt es ab dem Plus-Tarif.*
:::

### Wiederkehrende Angaben vorbelegen

Standort, Abteilung, Veranstaltung, Ansprechpartner: alles, was für eine Gruppe von Ausfüllenden gleich ist. Stellen Sie die Felder zusätzlich auf **Nur lesen**, wenn der Wert feststehen soll. Auch diese Einstellung ist tarifabhängig: *Schreibgeschützte Felder gibt es ab dem Plus-Tarif.*

→ [Felder konfigurieren](/formulare/felder-konfigurieren)

### Aus einem Flow heraus verschicken

Der Flow-Schritt **Vorausgefüllter Formularlink** geht einen Schritt weiter: Er *erstellt einen Formularlink, vorausgefüllt mit einem Eintrag*. Das Formular öffnet also einen **bestehenden** Eintrag zur Bearbeitung.

Damit bauen Sie Rückmeldeschleifen: Der Flow schickt eine E-Mail mit dem Link, die Person ergänzt oder korrigiert etwas, und die Änderung landet direkt im vorhandenen Eintrag.

→ [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten) · [Aktionen](/flows/aktionen)

### Ein Formular ohne Klick absenden

Mit der Formular-Einstellung **Automatisch absenden** sendet sich ein vollständig vorbelegtes Formular beim Öffnen selbst ab. Die Anwendung beschreibt die Einstellung so:

> *Das Formular wird sofort beim Öffnen abgesendet, wenn alle Felder gültige Werte haben, etwa durch einen vorbelegten Link oder Standardwerte. Sonst wird es wie gewohnt angezeigt.*

Als QR-Code auf einem Aushang genügt dann ein Scan, um einen Eintrag anzulegen und damit zum Beispiel einen [Flow](/flows/trigger) zu starten.

Die Einstellung ist tarifabhängig: *Automatisches Absenden gibt es ab dem Pro-Tarif.*

::: warning Alle Pflichtwerte vorbelegen
Damit sich das Formular selbst absendet, müssen **alle** benötigten Werte über den Link oder über eine **Vorbelegung** der Felder gesetzt sein. Fehlt ein Wert, zeigt sich das Formular wie gewohnt und lässt sich von Hand ausfüllen.
:::

## Auf Seiten

Auch ein Aktionsbutton auf einer [Seite](/seiten/was-sind-seiten) kann ein Formular vorausgefüllt öffnen. Die Einstellung dazu heißt **Formular vorbelegen…**: *Die Werte, mit denen sich das Formular öffnet, wenn jemand auf den Button klickt. Felder, die du leer lässt, bleiben leer.*

## Gut zu wissen

::: warning Vorbelegte Werte sind Teil der Adresse
Die Werte reisen mit der Adresse und sind damit für alle zugänglich, die den Link haben. Das gilt auch für Felder, die im Formular auf **Versteckt** stehen.

Verwenden Sie vorausgefüllte Links deshalb für Angaben wie Kanal, Standort oder Veranstaltung. Personenbezogene oder vertrauliche Daten gehören nicht in einen vorausgefüllten Link. Soll jemand einen bestehenden Eintrag sehen und ergänzen, ist ein [Bearbeitungslink](/formulare/eintraege-bearbeiten) der passende Weg.
:::

::: tip Nach Änderungen am Formular prüfen
Ein vorausgefüllter Link bezieht sich auf die Felder des Formulars. Wenn Sie Felder entfernen oder umbauen, öffnen Sie die verteilten Adressen einmal zur Kontrolle und erzeugen Sie bei Bedarf neue.
:::

::: tip Je Kanal ein eigener Link
Legen Sie über **Teilen** je Kanal einen eigenen, benannten Link an und belegen Sie ihn vor. So sehen Sie in den Space-Einstellungen unter **Links**, welcher Link wozu gehört, und können einzelne gezielt beschränken oder löschen. → [Externe Links im Überblick](/zusammenarbeit/externe-links)
:::

## Weiter

* [Formular teilen](/formulare/formular-teilen)
* [Felder konfigurieren](/formulare/felder-konfigurieren)
* [Einträge per Formular bearbeiten](/formulare/eintraege-bearbeiten)
