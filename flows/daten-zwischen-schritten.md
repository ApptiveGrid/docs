---
url: https://docs.apptivegrid.de/flows/daten-zwischen-schritten.md
description: Ergebnisse vorheriger Schritte in späteren Schritten eines Flows verwenden.
---

# Daten zwischen Schritten

Jeder Schritt eines Flows kann auf die Ergebnisse der vorherigen zugreifen. So wird aus einzelnen Schritten ein Ablauf: Der [Auslöser](/flows/trigger) liefert Daten, die erste Aktion arbeitet damit, die zweite nutzt deren Ergebnis.

Ein Beispiel: Eine Anmeldung geht über ein Formular ein. Die Bestätigungsmail nennt den Namen und die gewählte Veranstaltung aus dem Eintrag, ohne dass jemand etwas abtippt.

## Werte einfügen

In den Einstellungen eines Schritts öffnet **Variable einfügen** neben einem Eingabefeld die Variablenauswahl. Sie hat mehrere Reiter:

| Reiter | Inhalt |
|---|---|
| **Schritte** | Die Ausgaben der vorherigen Schritte |
| **Globale Werte** | Etwa *Heutiges Datum*, *Aktuelles Datum und Uhrzeit*, *Wahr*, *Falsch* und *Kein Wert (leert das Feld)* |
| **Funktionen** | Funktionen zum Weiterverarbeiten eines Werts |

Über **Variablen durchsuchen** finden Sie einen Wert nach Namen.

Ein eingefügter Wert erscheint als farbiger Baustein im Feld. Ein Klick darauf öffnet den [Ausdruckseditor](/apptivescript/editor). Dort lässt sich der Wert weiterverarbeiten, etwa umrechnen oder mit einem Ersatzwert versehen.

::: tip Feste Texte und Werte mischen
Sie müssen sich nicht entscheiden. Ein E-Mail-Betreff kann lauten: `Ihre Anmeldung zu ` gefolgt vom Feld `Veranstaltung` aus dem Auslöser. Das gilt für Empfänger, Betreff, Inhalt und die meisten anderen Eingabefelder.
:::

### Werte schon vor dem ersten Lauf

Die Variablenauswahl zeigt die Ausgaben eines Laufs. Welcher Lauf das ist, bestimmen Sie im Editor über die Auswahl **Lauf**. → [Durchlaufhistorie](/flows/durchlaufhistorie#laufe-im-editor)

Gibt es noch keinen Lauf, zeigt die Auswahl für die Schritte Werte mit der Kennzeichnung **Beispiel**:

> *Noch kein Lauf: Die Werte zeigen, was dieser Schritt ausgeben wird.*

Sie können einen Flow also vollständig einrichten, bevor er zum ersten Mal läuft.

## Was der Auslöser liefert

| Auslöser | Verfügbare Daten |
|---|---|
| **Neuer Eintrag** | Der neu angelegte Eintrag mit seinen Feldern |
| **Eintrag geändert** | Der geänderte Eintrag mit seinen Feldern |
| **Eintrag per Formular** | Der angelegte Eintrag |
| **Eintrag per Formular geändert** | Der geänderte Eintrag |
| **Webhook** | Die mit der Anfrage übergebenen Daten |
| **Flow-Formular** | Die Eingaben der ersten Seite. Sie stehen am Schritt **Flow-Formularseite** direkt hinter dem Auslöser. |

## Was Aktionen liefern

Jede Aktion gibt ein Ergebnis weiter, das spätere Schritte verwenden können:

| Aktion | Ergebnis |
|---|---|
| **Eintrag erstellen** | Der angelegte Eintrag |
| **Eintrag aktualisieren** | Der Eintrag mit seinen Feldern |
| **Einträge eines Grids laden** | **Gefundene Einträge** und **Anzahl gefundener Einträge** |
| **Eintrag laden** | Der geladene Eintrag mit seinen Feldern, kein Eintrag, wenn es ihn nicht mehr gibt |
| **Einträge löschen** | Die ID des gelöschten Eintrags |
| **Für jedes Element** | Das aktuelle Element der Liste |
| **Flow-Formularseite** | Die Eingaben der Seite |
| **Link zur Seite erstellen** | Ein Link auf die Seite, an der der Lauf wartet |
| **Vorausgefüllter Formularlink** | Ein Bearbeitungslink |
| **JavaScript** | Der Rückgabewert des Skripts |

Auch Integrationen wie **QR-Code**, **PDF zu Text** oder **CSV-Datei einlesen** geben ihr Ergebnis an die folgenden Schritte weiter. Was ein Schritt in einem Lauf tatsächlich ausgegeben hat, sehen Sie in der [Durchlaufhistorie](/flows/durchlaufhistorie).

## Listen brauchen „Für jedes Element"

::: warning Eine Liste ist noch keine Wiederholung
Liefert ein Schritt eine **Liste**, etwa *Einträge eines Grids laden*, laufen die folgenden Schritte trotzdem nur **einmal**.

Erst der Helfer **Für jedes Element** macht daraus einzelne Durchläufe je Element. → [Für jedes Element](/flows/router-und-parallel#fur-jedes-element)
:::

```
Einträge eines Grids laden   →  Liste
   ↓
Für jedes Element            →  je Element einmal
   ↓
E-Mail senden                →  hier steht ein einzelner Eintrag zur Verfügung
```

Innerhalb von *Für jedes Element* beziehen Sie sich auf das **aktuelle Element**, nicht mehr auf die ganze Liste.

Mit **Durchläufe zusammenführen** endet dieser Bereich: Danach läuft der Flow wieder einmalig, und Sie beziehen sich nicht mehr auf ein einzelnes Element. → [Durchläufe zusammenführen](/flows/router-und-parallel#durchlaufe-zusammenfuhren)

## Werte aus dem JavaScript-Schritt

Der [JavaScript-Schritt](/flows/aktionen#javascript) erhält die Ausgabe des vorherigen Schritts als `input` und gibt mit `return` weiter:

```javascript
const data = input
data.status = 'processed'
return data
```

Im Skript fügen Sie Werte ebenfalls über die Variablenauswahl ein: *Ein Wert aus der Variablenauswahl wird an der Cursorposition als Variable angelegt.*

::: tip Für Umformungen, die kein Schritt abdeckt
Wenn ein anderes System ein bestimmtes Format erwartet oder Werte umgerechnet werden müssen, ist das der Weg dorthin.
:::

## Daten aus Seiten

Zeigt ein Flow eine [Seite](/flows/seiten-in-flows) an, stehen die dort eingegebenen Werte danach am Schritt **Flow-Formularseite** zur Verfügung. Jede Eingabe steht unter ihrem **Eingabeschlüssel**. Die Anwendung beschreibt ihn so: *Der Name, unter dem diese Antwort gespeichert und weitergegeben wird.*

::: warning Schlüssel festlegen, bevor Sie darauf verweisen
Ein Verweis im Flow nennt den Schlüssel. Ändern Sie den Schlüssel nachträglich, passen Sie auch die Stellen im Flow an, die ihn verwenden. → [Eingabeblöcke](/seiten/eingabebloecke#der-eingabeschlussel)
:::

## Wenn Werte leer ankommen

| Beobachtung | Ursache |
|---|---|
| Leerer Wert in der E-Mail | Das Feld war im Eintrag nicht gefüllt |
| Ein Schritt fehlt in der Variablenauswahl | Nur vorherige Schritte sind verfügbar |
| Hinweis *In diesem Lauf nicht gelaufen* | Der Schritt lag auf einem Zweig, den dieser Lauf nicht genommen hat |
| Leerer Wert nach einer Seite | Der Eingabeschlüssel stimmt nicht oder wurde geändert |

::: tip Ansehen statt raten
Im Reiter **Läufe** sehen Sie zu jedem Schritt eines Laufs die tatsächliche **Ausgabe**. Das klärt fast jede Frage nach „warum ist das leer" schneller als Nachdenken.

→ [Durchlaufhistorie](/flows/durchlaufhistorie) · [Flows testen](/flows/testen)
:::

## Weiter

* [Aktionen](/flows/aktionen)
* [Verzweigung, Für jedes Element und Warten](/flows/router-und-parallel)
* [Flows testen](/flows/testen)
