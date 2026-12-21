---
url: https://docs.apptivegrid.de/formulare/mehrsprachig.md
description: Formulartexte in mehreren Sprachen pflegen.
---

# Mehrsprachige Formulare

Ein Formular kann seine Texte in mehreren Sprachen führen. Internationale Gäste melden sich in ihrer Sprache an, Kolleginnen und Kollegen an verschiedenen Standorten füllen dieselbe Meldung aus, und alle Antworten landen im selben Grid.

Die Beschreibung in der Oberfläche:

> *Biete das Formular in mehreren Sprachen an. Besucher sehen es in der Sprache ihres Browsers, wenn du sie bereitstellst, und können oben umschalten.*

::: tip Tarifabhängig
Der Hinweis in der Anwendung: *Übersetzungen gibt es ab dem Pro-Tarif.* → [Tarif ändern](/spaces/einstellungen#tarif)
:::

## Einschalten

Öffnen Sie das Formular über **Formular bearbeiten**. Im Reiter **Einstellungen** finden Sie den Abschnitt **Sprachen**. Schalten Sie dort **Dieses Formular übersetzen** ein.

## Standardsprache

Unter **Sprache der eigenen Texte des Formulars** wählen Sie die Sprache, in der Sie das Formular angelegt haben:

> *Die Texte, die du im Builder schreibst, sind in dieser Sprache.*

Diese Sprache sehen alle Besucher, für deren Browsersprache es keine Übersetzung gibt.

::: tip Eigene Texte im Editor pflegen
Die Texte dieser Sprache ändern Sie wie gewohnt im Formular-Editor: Titel, Beschriftungen, Hilfetexte und Textblöcke. Legen Sie das Formular zuerst vollständig in einer Sprache an und übersetzen Sie danach.
:::

## Weitere Sprachen hinzufügen

Unter **Weitere Sprachen** fügen Sie über **Sprache hinzufügen** die Sprachen hinzu, in die Sie übersetzen möchten. Die Auswahl ist umfangreich und lässt sich nach Namen durchsuchen. Jede hinzugefügte Sprache erscheint als Eintrag, den Sie auch wieder entfernen können.

## Übersetzungen eintragen

**Übersetzungen bearbeiten…** öffnet den Dialog **Übersetzungen**:

> *Übersetze die Texte des Formulars. Ein leeres Feld zeigt den eigenen Text des Formulars.*

Wählen Sie oben unter **Sprache** die Sprache, die Sie bearbeiten möchten. Jedes Eingabefeld zeigt den eigenen Text des Formulars als Vorlage. Die Übersetzungen werden zusammen mit dem Formular über **Speichern** gesichert.

## Was übersetzt wird

### Formulartexte

| Feld | Entspricht |
|---|---|
| **Titel** | Titel des Formulars |
| **Beschreibung** | Beschreibung des Formulars |
| **Senden-Button** | Beschriftung der Schaltfläche zum Absenden |
| **Titel nach dem Absenden** | Titel der [Erfolgsseite](/formulare/erfolgsseite) |
| **Nachricht nach dem Absenden** | Nachricht der Erfolgsseite |
| **Button nach dem Absenden** | Beschriftung der Schaltfläche auf der Erfolgsseite |

### Felder

**Beschriftung** und **Hilfetext** jedes Feldes.

### Textblöcke

Alle Textblöcke des Formulars.

::: tip Leere Felder sind kein Problem
Lassen Sie eine Übersetzung leer, zeigt das Formular an dieser Stelle den eigenen Text. So können Sie schrittweise übersetzen und etwa Eigennamen bewusst unverändert lassen.
:::

## Was Ausfüllende sehen

Das Formular öffnet sich in der Sprache des Browsers, wenn Sie diese Sprache bereitstellen, sonst in der Sprache der eigenen Texte. Über die Auswahl **Sprache** oben im Formular wechseln Besucher jederzeit selbst.

In einem [eingebetteten Formular](/formulare/formular-teilen#auf-der-eigenen-website-einbinden) entfällt die Auswahl. Dort entscheidet allein die Sprache des Browsers.

## Was nicht übersetzt wird

::: warning Daten bleiben, wie sie sind
Übersetzt werden die **Texte des Formulars**, nicht die Inhalte aus dem Grid:

* **Auswahloptionen** einer Einzel- oder Mehrfachauswahl erscheinen so, wie sie im Grid stehen.
* **Verknüpfte Einträge** erscheinen mit ihrem Wert aus dem Zielgrid.

Bei zwei Sprachen bewährt sich für Auswahloptionen eine zweisprachige Schreibweise, etwa `Rechnung / Invoice`.
:::

## Vorgehen in der Praxis

::: tip Erst fertigstellen, dann übersetzen
Ändern Sie später eine Beschriftung oder einen Textblock, ziehen Sie die Änderung in den Übersetzungen nach. Legen Sie das Formular deshalb zuerst inhaltlich fest und übersetzen Sie es zum Schluss.
:::

::: tip Mit einer zweiten Sprache anfangen
Zwei Sprachen sind übersichtlich zu pflegen. Mit jeder weiteren Sprache wächst der Aufwand bei jeder Änderung. Prüfen Sie, welche Sprachen Ihre Ausfüllenden tatsächlich brauchen.
:::

## Alternative: mehrere Formulare

Statt eines mehrsprachigen Formulars können Sie **je Sprache ein eigenes Formular** auf dasselbe Grid anlegen und den passenden Link verteilen.

| | Ein mehrsprachiges Formular | Mehrere Formulare |
|---|---|---|
| Pflege | ein Formular, je Sprache ein Satz Texte | je Sprache ein vollständiges Formular |
| Struktur ändern | einmal | in jedem Formular |
| Links | ein Link für alle Sprachen | ein Link je Sprache |

::: tip Wann mehrere Formulare besser sind
Wenn sich die Formulare je Sprache ohnehin unterscheiden sollen, etwa durch andere Pflichtfelder je Land, sind getrennte Formulare die klarere Lösung.
:::

## Weiter

* [Formular erstellen](/formulare/formular-erstellen)
* [Erfolgsseite und Weiterleitung](/formulare/erfolgsseite)
* [Formular teilen](/formulare/formular-teilen)
