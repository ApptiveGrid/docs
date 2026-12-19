---
url: https://docs.apptivegrid.de/flows/router-und-parallel.md
description: Den Ablauf eines Flows verzweigen, wiederholen und verzögern.
---

# Verzweigung, Für jedes Element und Warten

Mit den **Helfern** reagiert ein Flow auf unterschiedliche Fälle: Eine Bestellung über einem bestimmten Betrag geht zur Freigabe, jede Position einer Liste bekommt ihre eigene E-Mail, eine Erinnerung folgt einige Zeit später. Helfer steuern den Ablauf, statt selbst etwas zu tun.

In der Schrittauswahl (**Schritt hinzufügen**) stehen sie in der Gruppe **Helfer**:

| Helfer | Beschreibung in der Oberfläche |
|---|---|
| **Verzweigung** | *Folgt genau einem Weg, je nach Bedingung* |
| **Mehrfachverzweigung** | *Folgt jedem Weg, dessen Bedingung zutrifft* |
| **Für jedes Element** | *Führt die folgenden Schritte für jedes Element einer Liste aus* |
| **Durchläufe zusammenführen** | *Wartet auf alle Durchläufe und führt den Flow dann fort* |
| **Ende** | *Beendet den Flow* |

Der Schritt **Warten** (*Pausiert den Flow für eine festgelegte Dauer*) steht in der Gruppe **Integrationen**.

***

## Verzweigung

Die Verzweigung ist ein einfaches Wenn / Sonst. Der Schritt hat genau zwei Ausgänge:

| Zweig | Bedeutung in der Oberfläche |
|---|---|
| **Wenn** | *Wird genommen, wenn seine Bedingung zutrifft.* |
| **Sonst** | *Wird genommen, wenn die Bedingung nicht zutrifft.* |

**Typische Anwendungen:**

* Nach Betrag: ab 1000 € zur Freigabe, sonst direkt bestätigen
* Nach Status: bei „Dringend" sofort benachrichtigen, sonst in die Tagesübersicht
* Nach Vollständigkeit: fehlt eine Angabe, eine Rückfrage schicken, sonst weiterarbeiten

So richten Sie eine Verzweigung ein:

1. Fügen Sie den Schritt **Verzweigung** hinzu.
2. Hängen Sie an beide Ausgänge einen Schritt. In der Schrittauswahl wählen Sie unter **Anschließen an** zwischen **Wenn** und **Sonst**.
3. Wählen Sie die Verbindung des Wenn-Zweigs aus und legen Sie die Bedingung fest. Solange sie fehlt, zeigt die Verbindung den Hinweis **Bedingung fehlt**.

Die Einstellungen des Schritts zeigen unter **Zweige** beide Wege mit ihrer Bedingung und ihrem Ziel.

::: tip Immer auch den Sonst-Zweig anschließen
Die Anwendung weist darauf hin: *Noch kein Sonst-Zweig: Trifft die Bedingung nicht zu, endet der Lauf hier.* Schließen Sie den Sonst-Zweig an, damit auch die übrigen Fälle weiterlaufen.
:::

Brauchen Sie mehr als zwei Fälle, hängen Sie eine weitere Verzweigung an den Sonst-Zweig oder verwenden Sie die Mehrfachverzweigung.

***

![Ein Flow mit einer Verzweigung: E-Mail für bestätigte Anmeldungen, sonst Eintrag aktualisieren](/screenshots/de/flows/router-und-parallel/verzweigung.webp)

## Mehrfachverzweigung

Die Mehrfachverzweigung hat beliebig viele Ausgänge, jeder mit eigener Bedingung. Der Lauf folgt **jedem** Weg, dessen Bedingung zutrifft. Es können also mehrere Zweige gleichzeitig laufen.

**Typische Anwendungen:**

* Nach Kategorie: Anfrage an das jeweils zuständige Team
* Mehrere Benachrichtigungen: Vertrieb bei großen Aufträgen, Buchhaltung bei Auslandsaufträgen, beide bei großen Auslandsaufträgen

Die Verbindungen sind auf der Zeichenfläche nummeriert (1., 2., 3.), damit Sie die Zweige unterscheiden können.

::: tip An alle Fälle denken
Der Lauf folgt nur den Wegen, deren Bedingung zutrifft. Bei Zahlen und Auswahlfeldern denkt man leicht nur an die erwarteten Fälle und vergisst leere Werte. Sehen Sie einen Weg mit *Ist leer* vor oder formulieren Sie eine Bedingung so, dass sie alles Übrige auffängt.
:::

***

## Bedingungen

Eine Bedingung gehört zu einer **Verbindung** zwischen zwei Schritten. Wählen Sie die Verbindung aus, dann erscheint sie im Seitenbereich. Das geht bei jeder Verbindung, nicht nur hinter einer Verzweigung.

| Zustand | Anzeige |
|---|---|
| Ohne Bedingung | *Geht immer zum nächsten Schritt weiter.* Mit **Bedingung hinzufügen** legen Sie eine an. |
| Mit Bedingung | Der Editor steht unter **Nur fortfahren, wenn …**. **Bedingung entfernen** nimmt sie wieder weg. |

Änderungen übernehmen Sie mit **Speichern** oder nehmen sie mit **Änderungen verwerfen** zurück.

Jede Zeile einer Bedingung besteht aus drei Teilen:

| Teil | Inhalt |
|---|---|
| **Zu prüfender Wert** | Ein Wert aus einem vorherigen Schritt oder ein Ausdruck |
| **Operator** | Der Vergleich |
| **Wert** | Womit verglichen wird. Unter **Art des Werts** wählen Sie **Fester Wert** oder **Variable oder Ausdruck**. |

Die Werte holen Sie aus vorherigen Schritten, siehe [Daten zwischen Schritten](/flows/daten-zwischen-schritten).

### Operatoren

| | |
|---|---|
| *Ist gleich* | *Ist nicht gleich* |
| *Enthält* | *Enthält nicht* |
| *Beginnt mit* | *Endet mit* |
| *Ist größer als* | *Ist kleiner als* |
| *Ist größer oder gleich* | *Ist kleiner oder gleich* |
| *Ist vor* | *Ist nach* |
| *Ist leer* | *Ist nicht leer* |
| *Ist wahr* | *Ist falsch* |
| *Hat Einträge* | *Hat keine Einträge* |

::: tip Erst den Wert, dann den Operator
Welche Operatoren angeboten werden, richtet sich nach der Art des gewählten Wertes: Text, Zahl, Datum, Ja/Nein oder Liste. Ist die Art nicht bekannt, erscheinen alle Operatoren.
:::

### Mehrere Bedingungen verknüpfen

Mit **Weitere Bedingung hinzufügen** kommt eine Zeile dazu. Unter **Bedingungen verknüpfen** legen Sie fest, wie die Zeilen zusammenwirken:

* **Alle Bedingungen müssen zutreffen**
* **Mindestens eine Bedingung muss zutreffen**

Mit **Gruppe hinzufügen** fassen Sie Zeilen zusammen. Jede Gruppe hat ihre eigene Verknüpfung. So entsteht etwa: Betrag ab 1000 **und** (Land ist nicht Deutschland **oder** Kunde ist neu).

Für Fälle, die sich nicht in Zeilen ausdrücken lassen, wechseln Sie mit **Als Skript bearbeiten** zur Bedingung als Ausdruck. **Als Bedingungen bearbeiten** führt zurück. → [Bedingungen bauen](/apptivescript/bedingungen#flow-ubergange)

### Bedingungen prüfen

Gibt es bereits einen Lauf, zeigt der Seitenbereich, wie die Bedingung mit dessen Daten ausfällt: *Trifft mit Testdaten zu* oder *Trifft mit Testdaten nicht zu*.

Auf der Zeichenfläche steht an der Verbindung Ihre Beschreibung oder, ohne Beschreibung, die Bedingung in Worten. So lesen Sie den Ablauf, ohne jede Verbindung zu öffnen.

::: warning Bedingungen prüfen, bevor der Flow produktiv geht
Eine Bedingung, die anders gesetzt ist als gedacht, schickt Vorgänge in einen anderen Zweig, ohne dass ein Fehler entsteht. Testen Sie jeden Zweig einzeln mit passenden Testdaten. → [Flows testen](/flows/testen)
:::

***

## Für jedes Element

**Für jedes Element** ist die Schleife: Der Schritt nimmt eine **Liste** und führt die nachfolgenden Schritte **für jedes Element einzeln** aus.

Fast immer steht davor ein Schritt, der eine Liste liefert:

```
Auslöser
   ↓
Einträge eines Grids laden   →  liefert eine Liste
   ↓
Für jedes Element            →  je Element einmal
   ↓
E-Mail senden                →  läuft je Eintrag
```

Im Schritt geben Sie die Liste an. Unter **Listen vorheriger Schritte** schlägt die Anwendung passende Listen vor.

**Typische Anwendungen:**

* Serienmail an alle Einträge eines Grids
* Je Position einer Rechnung einen Vorgang anlegen
* Zeilen einer eingelesenen CSV-Datei einzeln verarbeiten

Auf der Zeichenfläche liegen die Schritte, die je Element laufen, auf einem farbigen Band. So erkennen Sie auf einen Blick, wo die Schleife beginnt und endet.

::: tip Ohne „Für jedes Element" passiert es nur einmal
*Einträge eines Grids laden* liefert eine Liste. Eine folgende E-Mail wird damit einmal verschickt, nicht je Eintrag. Erst **Für jedes Element** macht daraus einzelne Durchläufe.
:::

::: warning Bei großen Listen aufpassen
Läuft *Für jedes Element* über ein ungefiltertes Grid mit sehr vielen Einträgen, werden die folgenden Schritte entsprechend oft ausgeführt, inklusive E-Mails und Aufrufen anderer Systeme.

Setzen Sie im Schritt *Einträge eines Grids laden* einen **Filter** auf das, was wirklich verarbeitet werden soll, und testen Sie mit einer kleinen Menge.
:::

***

## Durchläufe zusammenführen

> *Wartet auf alle Durchläufe und führt den Flow dann fort*

**Für jedes Element** öffnet einen Bereich, in dem die folgenden Schritte je Listenelement einzeln laufen. **Durchläufe zusammenführen** schließt diesen Bereich wieder: Der Flow wartet, bis **alle** Durchläufe fertig sind, und läuft danach ein einziges Mal weiter.

```
Einträge eines Grids laden   →  Liste
   ↓
Für jedes Element            →  ab hier je Element einzeln
   ↓
E-Mail senden                →  läuft je Eintrag
   ↓
Durchläufe zusammenführen    →  wartet auf alle
   ↓
Eintrag aktualisieren        →  läuft wieder nur einmal
```

::: tip Wofür Sie ihn brauchen
Sobald Sie nach der Schleife etwas **einmalig** tun wollen, brauchen Sie diesen Schritt:

* eine Zusammenfassung verschicken, nachdem alle Einzelmails verschickt sind
* einen Sammelstatus setzen, nachdem alle Positionen verarbeitet wurden
* den Vorgang abschließen, wenn alle Zeilen einer Datei durch sind
  :::

::: tip Verschachtelung ist möglich
Jedes *Für jedes Element* öffnet eine Ebene, jedes *Durchläufe zusammenführen* schließt eine. Damit lassen sich Schleifen ineinander verschachteln, etwa je Rechnung über deren Positionen. Achten Sie darauf, dass die Paare zusammenpassen.
:::

***

## Warten

**Warten** pausiert den Flow für eine festgelegte Dauer und setzt ihn danach fort. Die Dauer geben Sie in Sekunden an.

**Typische Anwendungen:**

* Kurze Pause zwischen zwei Aufrufen eines anderen Systems
* Einem anderen System Zeit geben, bevor der Flow das Ergebnis abholt

::: tip Für feste Zeitpunkte gibt es den Zeitplan
*Warten* misst ab dem Zeitpunkt, an dem der Schritt erreicht wird. Soll ein Flow zu festen Zeiten starten, etwa jeden Montag um 9 Uhr, verwenden Sie den Auslöser **Zeitplan**. → [Auslöser](/flows/trigger)
:::

***

## Zusammenführen: Liste ja, Zweige nein

Die beiden Arten verhalten sich unterschiedlich:

| | Wird wieder zusammengeführt |
|---|---|
| **Für jedes Element**: Wiederholung über eine Liste | **ja**, über *Durchläufe zusammenführen* |
| **Verzweigung** und **Mehrfachverzweigung**: Wege nach Bedingungen | **nein** |

::: warning Zweige laufen getrennt zu Ende
Ein Schritt hat in der Regel genau einen eingehenden Übergang. Bei einem zweiten meldet die Anwendung: *Dieser Schritt hat schon einen eingehenden Übergang.* Bauen Sie Abläufe deshalb so, dass jeder Zweig für sich endet.

Braucht es an mehreren Zweigenden dasselbe, legen Sie den Schritt in jedem Zweig an.
:::

## Weiter

* [Aktionen](/flows/aktionen)
* [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
* [Flows testen](/flows/testen)
