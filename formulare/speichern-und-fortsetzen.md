---
url: https://docs.apptivegrid.de/formulare/speichern-und-fortsetzen.md
description: Ausfüllenden erlauben, ein Formular zu unterbrechen und später weiterzumachen.
---

# Speichern und später fortsetzen

Mit dieser Funktion können Ausfüllende ein Formular unterbrechen und später weitermachen, ohne ihre Eingaben neu zu tippen. Das hilft bei allem, was länger dauert: dem Antrag, für den noch eine Unterlage fehlt, der Bestandsaufnahme, die über den Tag verteilt entsteht, dem Fragebogen, der unterwegs am Telefon begonnen wird.

Die Beschreibung in der Oberfläche:

> **Für später speichern**
>
> *Besucher können unfertige Antworten in ihrem Browser sichern und später auf demselben Gerät weitermachen. An ApptiveGrid wird erst beim Absenden etwas gesendet.*

## Einschalten

Öffnen Sie das Formular über **Formular bearbeiten** und schalten Sie im Reiter **Einstellungen** den Schalter **Für später speichern** ein. Speichern Sie das Formular.

::: tip Tarifabhängig
Der Hinweis in der Anwendung: *Speichern für später gibt es ab dem Plus-Tarif.* → [Tarif ändern](/spaces/einstellungen#tarif)
:::

## Was Ausfüllende sehen

Sobald jemand etwas eingetragen hat, erscheint neben der Schaltfläche zum Absenden die Schaltfläche **Für später speichern**. Ein Klick sichert den aktuellen Stand, die Schaltfläche zeigt zur Bestätigung kurz **Gespeichert**.

Öffnet die Person das Formular später im selben Browser erneut, steht über dem Formular der Bereich **Dort weitermachen, wo du aufgehört hast** mit dem Hinweis:

> *Diese Antworten sind nur in diesem Browser gespeichert. Wähle eine aus, um das Formular damit auszufüllen.*

| Element | Wirkung |
|---|---|
| Gespeicherter Stand mit Datum und Uhrzeit | füllt das Formular mit diesen Antworten |
| Papierkorb neben einem Stand | löscht diesen einen Stand |
| **Alle löschen** | verwirft alle gespeicherten Stände |
| **Schließen** | blendet den Bereich aus |
| **Gespeicherte Antworten anzeigen** | blendet den Bereich wieder ein |

Ein Formular kann mehrere gespeicherte Stände haben, der neueste steht oben. Zu jedem Stand zeigt die Liste eine kurze Vorschau der Antworten. Wird das Formular abgesendet, entfernt die Anwendung den Stand, aus dem es ausgefüllt wurde.

### Mehrseitige Formulare

Gespeichert werden die Antworten aller Seiten. Beim Fortsetzen öffnet sich das Formular auf der ersten Seite, die Antworten sind auf allen Seiten wieder eingetragen. Mit **Weiter** blättern Ausfüllende zu der Stelle, an der sie fortfahren möchten.

## Warum sich das lohnt

Ein Formular wird beim Absenden zu einem Eintrag. Wer vorher unterbrochen wird, kann mit **Für später speichern** den Stand sichern und in Ruhe weitermachen. Das senkt die Zahl der Abbrüche und sorgt für vollständigere Antworten.

Besonders sinnvoll bei:

* [mehrseitigen Formularen](/formulare/mehrseitige-formulare)
* Formularen mit vielen Feldern
* Formularen, für die Unterlagen herausgesucht werden müssen
* Formularen, die überwiegend mobil ausgefüllt werden

## Wichtige Eigenschaften

::: warning Ein gespeicherter Stand ist noch kein Eintrag
Solange nicht abgesendet wurde, gibt es **keinen Eintrag im Grid**. Der Stand liegt im Browser der ausfüllenden Person und wird erst beim Absenden übertragen.

Ein Flow mit dem Auslöser **Eintrag per Formular** startet deshalb beim Absenden.
:::

::: warning Der Stand gehört zu Gerät und Browser
Wer am Telefon speichert, setzt am Telefon fort. Weisen Sie in der Formularbeschreibung darauf hin, wenn Ihre Ausfüllenden zwischen Geräten wechseln.
:::

## Abgrenzung zu ähnlichen Funktionen

| Funktion | Zweck |
|---|---|
| **Für später speichern** | Ausfüllende unterbrechen und machen selbst weiter |
| [Vorausgefüllter Link](/formulare/vorausgefuellte-links) | **Sie** geben Werte vor, bevor jemand ausfüllt |
| [Eintrag per Formular bearbeiten](/formulare/eintraege-bearbeiten) | Ein **bestehender** Eintrag wird geändert |

::: tip Für Rückmeldeschleifen: Bearbeitungslink
Möchten Sie den Zwischenstand selbst sehen und jemanden später etwas ergänzen lassen, lassen Sie den Eintrag sofort anlegen. Ein [Flow](/flows/aktionen) verschickt dann mit dem Schritt **Vorausgefüllter Formularlink** einen Link, über den die Person denselben Eintrag ergänzt.
:::

## Weiter

* [Mehrseitige Formulare](/formulare/mehrseitige-formulare)
* [Vorausgefüllte Links](/formulare/vorausgefuellte-links)
* [Formular erstellen](/formulare/formular-erstellen)
