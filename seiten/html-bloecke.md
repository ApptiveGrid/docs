---
url: https://docs.apptivegrid.de/seiten/html-bloecke.md
description: Eigenes HTML auf einer Seite einbinden, mit und ohne Formularfelder.
---

# HTML-Blöcke

Mit HTML-Blöcken gestalten Sie Bereiche einer Seite ganz nach Ihren Vorstellungen: eine Kennzahlenkachel im Firmenlook, eine Preistabelle, ein Hinweisbanner oder ein eigenes kleines Formular. Sie schreiben das HTML, die Seite stellt es dar.

| Block | Gruppe in der Blockauswahl | Zweck |
|---|---|---|
| **HTML** | **Speziell** | *Dein eigener HTML-Inhalt*: eigene Darstellung ohne Eingaben |
| **HTML mit Formularfeldern** | **Eingaben** | eigenes HTML, dessen Eingabefelder ihre Werte mit der Seite absenden |

::: tip Erst prüfen, ob ein fertiger Block reicht
Die vorgefertigten Blöcke lassen sich von allen im Team ohne HTML-Kenntnisse pflegen. Für gestalteten Text, Spalten und Abstände genügen oft die [Layout-Blöcke](/seiten/layout-bloecke), für Datenerfassung die [Eingabeblöcke](/seiten/eingabebloecke). HTML-Blöcke spielen ihre Stärke aus, wenn Sie eine ganz eigene Darstellung brauchen.
:::

## HTML bearbeiten

Wählen Sie im Menü des Blocks **HTML bearbeiten…**. Der Dialog **HTML bearbeiten** zeigt den Code und daneben die Vorschau:

> *Schreibe den Inhalt der Seite in HTML. Die Vorschau zeigt ihn so, wie die Seite ihn darstellt.*

| Bereich | Wirkung |
|---|---|
| **HTML** | der Code-Editor. *Tab rückt ein. Drücke Escape und dann Tab, um den Editor zu verlassen.* |
| **Vorschau** | zeigt das Ergebnis, während Sie schreiben |
| **Breite** / **Höhe** | Größe des Blocks auf der Seite, zum Beispiel `300px`, `50%` oder `20rem` |
| **Höhe an den Inhalt anpassen** | Der Block wird so hoch wie sein Inhalt |
| **Vollbild** | vergrößert den Dialog auf das ganze Fenster, **Vollbild beenden** verkleinert ihn wieder |

Zu den Größen erklärt die Anwendung: *Lass eine Größe leer, um den Standard zu nutzen. Bei angepasster Höhe wird das Höhenfeld nicht benutzt.* Bei einer Angabe, die keine Größe ist, erscheint *Gib eine Größe wie 300px, 50% oder 20rem ein.*

::: tip Höhe an den Inhalt anpassen
Mit diesem Schalter wächst der Block mit seinem Inhalt. Das ist die bequeme Wahl für Inhalte, deren Länge sich ändert, und es sieht auch auf dem Smartphone stimmig aus.
:::

## Was Sie schreiben können

Der Block stellt Ihr HTML in einem eigenen Rahmen dar. Sie können darin HTML-Elemente, eigene Stilangaben und eigene Skripte verwenden. Die Gestaltung bringen Sie mit dem Code mit.

### Werte einsetzen

Zwischen doppelten geschweiften Klammern setzen Sie [ApptiveScript](/apptivescript/was-ist-apptivescript)-Ausdrücke ein. Beim Anzeigen der Seite steht an dieser Stelle das Ergebnis. Dieses Beispiel zeigt das heutige Datum:

```html
<p>Stand: {{ today().localeString() }}</p>
```

Die Vorschau im Dialog zeigt den Code so, wie Sie ihn geschrieben haben. Das Ergebnis der Ausdrücke sehen Sie nach dem Speichern auf der Seite.

## HTML mit Formularfeldern

Dieser Block funktioniert wie der HTML-Block. Zusätzlich senden die Eingabefelder in Ihrem HTML ihre Werte mit der Seite ab, so wie die [Eingabeblöcke](/seiten/eingabebloecke). Damit bauen Sie Eingaben, die genau so aussehen, wie Sie es möchten.

### Felder benennen

Geben Sie jedem Eingabefeld, das übermittelt werden soll, ein `name`- oder ein `id`-Attribut. Unter diesem Namen kommt der Wert an.

```html
<label for="kennzeichen">Kennzeichen</label>
<input id="kennzeichen" name="kennzeichen" required pattern="[A-Z]{1,3}-[A-Z]{1,2} [0-9]{1,4}">
```

### Übergabe prüfen

Der Dialog zeigt unter **Das sendet dieser Block mit der Seite**, welche Werte der Block übergibt. Die Anzeige folgt der Vorschau: Tragen Sie dort Beispielwerte ein, sehen Sie sofort, was ankommt.

Hat ein Eingabefeld weder `name` noch `id`, weist der Dialog darauf hin, zum Beispiel: *1 Eingabe hat weder name noch id und wird nicht gesendet.*

::: tip Vor dem Einsatz prüfen
Ein Blick in diese Anzeige genügt, um sicherzugehen, dass alle Felder ankommen. Fehlt ein Feld, ergänzen Sie sein `name`- oder `id`-Attribut.
:::

### Pflichtfelder und Formate

Die Seite beachtet die Prüfungen, die Sie im HTML festlegen:

* Ein Feld mit `required` muss ausgefüllt sein.
* Ein Feld mit einer Vorgabe wie `pattern`, `type` oder `min` muss dazu passen.

Ist eine dieser Bedingungen offen, erscheint am Block der Hinweis *Einige Felder oben fehlen oder sind ungültig.* und die Seite wird erst abgesendet, wenn alles stimmt.

## Gut zu wissen

* **Sichtbarkeit gilt für den ganzen Block.** Die [bedingte Sichtbarkeit](/seiten/sichtbarkeit) blendet den Block als Ganzes ein oder aus. Sollen einzelne Teile getrennt erscheinen, verteilen Sie sie auf mehrere Blöcke.
* **Schmale Bildschirme mitdenken.** Verwenden Sie relative Breiten wie `100%` statt fester Pixelwerte, damit der Inhalt auch auf dem Smartphone passt.

::: warning Keine vertraulichen Daten im Code
Der HTML-Code wird an alle ausgeliefert, die die Seite öffnen, und ist im Browser einsehbar. Legen Sie dort keine Zugangsdaten und keine Schlüssel ab.
:::

## Wann welcher Block

| Ziel | Block |
|---|---|
| Gestalteter Text, Spalten, Abstände | [Layout-Blöcke](/seiten/layout-bloecke) |
| Externe Inhalte einbinden | **Einbettung** |
| Eigene Darstellung ohne Eingabe | **HTML** |
| Eigene Darstellung mit Eingabefeldern | **HTML mit Formularfeldern** |
| Datenerfassung mit fertigen Feldern | [Eingabeblöcke](/seiten/eingabebloecke) |
| Je Eintrag ein gestaltetes Element | [Eintragsliste](/seiten/auswertungen#eintragsliste) |

## Weiter

* [Blockübersicht](/seiten/bloecke)
* [Eingabeblöcke](/seiten/eingabebloecke)
* [Bedingte Sichtbarkeit](/seiten/sichtbarkeit)
