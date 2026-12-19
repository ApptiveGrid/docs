---
url: https://docs.apptivegrid.de/seiten/auswertungen.md
description: >-
  Ansichten, Kennzahlen, Diagramme und Eintragslisten auf einer Seite
  darstellen.
---

# Ansichten und Auswertungen einbetten

Mit diesen Blöcken bringen Sie die Daten Ihrer Grids auf eine Seite: als vollständige Ansicht, als Kennzahl, als Diagramm oder als frei gestaltete Liste. So entsteht aus wenigen Blöcken ein Dashboard für das Team oder eine Übersicht für Kunden, immer mit den aktuellen Daten.

Die Blöcke stehen in der Blockauswahl in der Gruppe **Daten & Karten**. Nach der Wahl des Blocks wählen Sie die Ansicht, auf die er sich bezieht.

| Block | Zeigt |
|---|---|
| **Ansicht** | *Eine Ansicht mit ihren eigenen Bedienelementen* |
| **Zähler** | *Die Zeilen einer Ansicht zählen* |
| **Summenkarte** | *Eine Zahlenspalte einer Ansicht addieren* |
| **Ringdiagramm** | *Zeilen nach einer Einfachauswahl-Spalte aufteilen* |
| **Eintragsliste** | *Ein Element pro Zeile, aus einer Vorlage* |

![Eine Seite mit Zähler, Summenkarte und Ringdiagramm der Anmeldungen](/screenshots/de/seiten/auswertungen/auswertung.webp)

## Ansicht

Der Block **Ansicht** bettet eine bestehende [Ansicht](/ansichten/was-ist-eine-ansicht) ein, in ihrem Ansichtstyp und mit ihrem gespeicherten Filter, ihrer Sortierung und ihren sichtbaren Feldern. Wählen Sie den Block, dann unter **Ansicht auswählen** die Ansicht und bestätigen Sie mit **Ansicht einfügen**.

### Einstellungen

**Ansichts-Einstellungen…** im Menü des Blocks legt fest, *was Besucher auf der Seite mit dieser Ansicht tun können*:

| Einstellung | Wirkung |
|---|---|
| **Suche anzeigen** | Besucher können in den Einträgen suchen |
| **Filter anzeigen** | Besucher können für sich selbst temporär filtern |
| **CSV-Download anzeigen** | Besucher können die Einträge als Datei laden |
| **Einträge schreibgeschützt** | Einträge lassen sich im Block nicht ändern |
| **Detailansicht nicht öffnen** | Ein Klick auf einen Eintrag öffnet nichts |
| **Titel ausblenden** | blendet den Titel über der Ansicht aus |
| **In voller Breite anzeigen** | Der Block nutzt die gesamte Seitenbreite |
| **Button-Farbe** | Farbe der Bedienelemente, mit **Farbe zurücksetzen** wieder auf den Standard |

Was Besucher suchen oder filtern, gilt nur für sie und ändert die Ansicht nicht.

### Höhe und Vollbild

Die Höhe des Blocks ändern Sie im Editor über den Griff unter der Ansicht (**Höhe der Ansicht ändern**). Wer die Seite liest, kann die Höhe ebenfalls für sich anpassen, ohne die Seite zu verändern.

Mit **Im Vollbild anzeigen** am Block füllt die Ansicht das ganze Fenster, **Vollbild verlassen** führt zurück. Das hilft bei breiten Tabellen und großen Kanban-Boards.

### Wer Einträge bearbeiten kann

Innerhalb von ApptiveGrid bearbeiten Mitglieder des Space die Einträge direkt im Block, wenn ihre [Rolle](/zusammenarbeit/rollen) das erlaubt und **Einträge schreibgeschützt** aus ist. Besucher einer [geteilten Seite](/seiten/portal-veroeffentlichen) sehen die Ansicht immer nur lesend.

::: tip Reine Anzeige
Soll die Ansicht nur informieren, schalten Sie **Einträge schreibgeschützt** und **Detailansicht nicht öffnen** ein. Besucher bleiben dann in der Übersicht.
:::

::: warning CSV-Download bewusst freigeben
Mit **CSV-Download anzeigen** können Besucher die Einträge der Ansicht herunterladen, nicht nur ansehen. Schalten Sie die Option bei personenbezogenen Daten nur ein, wenn das gewollt ist.
:::

::: tip Eine eigene Ansicht für die Seite
Betten Sie nicht Ihre Arbeitsansicht ein. Legen Sie eine Kopie an, blenden Sie interne Felder aus und filtern Sie auf das, was gezeigt werden soll. So ändert sich die Seite nicht mit, wenn Sie Ihre Arbeitsansicht anpassen. → [Ansicht teilen](/ansichten/ansicht-teilen)
:::

## Zähler

Der **Zähler** zeigt eine einzelne Zahl: die Anzahl der Zeilen einer Ansicht. Der Filter der Ansicht bestimmt, was gezählt wird.

::: tip Der Filter macht die Kennzahl
Ein Zähler auf einer ungefilterten Ansicht zeigt, wie viele Einträge es gibt. Aussagekräftig wird er mit Filter: „offene Anfragen", „überfällige Aufgaben", „Neuzugänge diesen Monat". Legen Sie je Kennzahl eine eigene, passend gefilterte Ansicht an.
:::

## Summenkarte

Die **Summenkarte** addiert eine Zahlenspalte einer Ansicht. Nach der Ansicht wählen Sie die **Zahlenspalte zum Addieren**.

| Hinweis der Anwendung | Bedeutung |
|---|---|
| *Diese Ansicht hat keine Zahlenspalte (Ganzzahl, Dezimalzahl oder Währung).* | Die Ansicht braucht ein Feld eines dieser Typen |
| *Keine Spalte ausgewählt.* | Wählen Sie die Spalte über **Andere Ansicht wählen…** neu |

Bei sehr langen Ansichten summiert die Karte über die ersten Zeilen und weist darauf mit einem Hinweis hin, der mit *Summiert über die ersten* beginnt. Für Gesamtsummen über große Bestände eignet sich die [Gruppierung mit Aggregat](/ansichten/filtern-sortieren-gruppieren) oder ein [berechnetes Feld](/grids/berechnete-felder). Alternativ grenzen Sie die Ansicht mit einem Filter ein.

## Ringdiagramm

Das **Ringdiagramm** zeigt, wie sich die Zeilen einer Ansicht auf die Optionen einer Einfachauswahl verteilen, etwa Aufträge nach Status. Nach der Ansicht wählen Sie die **Einfachauswahl-Spalte fürs Diagramm**.

**Diagrammeinstellungen…** im Menü des Blocks regelt *Überschrift, Legende und Farben dieses Ringdiagramms*:

| Einstellung | Wirkung |
|---|---|
| **Überschrift** | eigener Titel. *Leer lassen, um den Namen der Spalte zu zeigen.* |
| **Legende anzeigen** | Beschriftung der Segmente |
| **Farben** | eigene Farbe je Option |

Zu den Farben erklärt die Anwendung: *Ohne eigene Farbe nimmt eine Option die Farbe eines Emojis in ihrem Text (🟢, 🔴, …), sonst die nächste Farbe des Diagramms.*

Hat die Ansicht kein passendes Feld, erscheint *Diese Ansicht hat keine Einfachauswahl-Spalte.* Solange es keine Werte gibt, zeigt das Diagramm *Noch keine Daten für diese Spalte.*

::: tip Auswertung nach Kategorie
Das Diagramm wertet Felder vom Typ Einzelauswahl aus. Möchten Sie nach etwas anderem auswerten, legen Sie ein Einzelauswahl-Feld an, das die gewünschte Einteilung abbildet.
:::

## Block umstellen

Die Blöcke bleiben flexibel:

* **Andere Ansicht wählen…** im Menü des Blocks stellt ihn auf eine andere Ansicht um: *Der Block zeigt ab jetzt die gewählte Ansicht; seine übrigen Einstellungen bleiben.*
* **Umwandeln in** macht aus einem Block einen anderen, etwa aus einem Zähler eine Summenkarte. Dabei fragt die Anwendung nach der Spalte: *Wähle die Spalte der Ansicht, die der Block zeigt.*

## Eintragsliste

Die **Eintragsliste** zeigt für jeden Eintrag einer Ansicht ein Element, dessen Aussehen Sie selbst bestimmen. Das passt überall dort, wo eine Tabelle zu nüchtern wäre: Stellenanzeigen, Veranstaltungen, Produktlisten.

Beim Einfügen wählen Sie die Ansicht und eine **Textspalte für jedes Element**. Damit steht sofort eine einfache Liste. Über **Listeneinstellungen…** im Menü des Blocks gestalten Sie sie aus:

| Einstellung | Wirkung |
|---|---|
| **Eintragsvorlage (HTML)** | das HTML, mit dem jeder Eintrag gezeichnet wird |
| **Feld einfügen** | setzt den Platzhalter für ein Feld der Ansicht in die Vorlage |
| **Vorschau der ersten Einträge** | zeigt die Vorlage mit echten Einträgen |
| **Ein Klick öffnet den Eintrag im Vollbild** | Ein Klick auf ein Element zeigt es groß |
| **Ansicht der Liste** | die Ansicht, deren Einträge die Liste zeigt |

Wechseln Sie die Ansicht, bleiben die Feld-Platzhalter der bisherigen Ansicht in der Vorlage stehen. Passen Sie die Vorlage dann an.

::: tip Tabelle oder Liste?
Der Block **Ansicht** ist in wenigen Klicks eingerichtet und bringt Suche, Filter und Download mit. Die Eintragsliste lohnt sich, wenn die Gestaltung im Vordergrund steht. Die Vorlage schreiben Sie in HTML, wie beim [HTML-Block](/seiten/html-bloecke).
:::

## Aktionsbutton und QR-Code

Beide Blöcke aus der Gruppe **Speziell** führen zu einem Link, zum Beispiel zum Link eines [Formulars](/formulare/formular-teilen). Beim Einfügen wählen Sie ihn unter **Link auswählen**. So ergänzen Sie ein Dashboard um den passenden nächsten Schritt: „Anfrage stellen", „Störung melden", „Termin buchen".

### Aktionsbutton

**Button-Einstellungen…** im Menü des Blocks regelt *Beschriftung, Farben und was beim Klick auf den Button passiert*:

| Einstellung | Auswahl |
|---|---|
| **Beschriftung** | Text des Buttons. *Leer zeigt den Namen des Links.* |
| **Button-Farbe** / **Textfarbe** | Farben des Buttons |
| **Link öffnen** | **In einem Dialog auf dieser Seite** oder **In einem neuen Tab** |
| **Dialog schließen, wenn das Formular abgeschlossen ist** | **Nie**, **Nach 3 Sekunden**, **Nach 5 Sekunden**. *Gilt nur, wenn der Link in einem Dialog geöffnet wird.* |

Führt der Button zu einem Formular, belegen Sie es über **Formular vorbelegen…** vor: *Die Werte, mit denen sich das Formular öffnet, wenn jemand auf den Button klickt. Felder, die du leer lässt, bleiben leer.* → [Vorausgefüllte Links](/formulare/vorausgefuellte-links)

**Anderen Link wählen…** stellt den Button auf einen anderen Link um. Eine Vorbelegung für das bisherige Formular wird dabei entfernt.

::: tip Im Dialog bleibt man auf der Seite
Mit **In einem Dialog auf dieser Seite** erscheint das Formular über der Seite. Zusammen mit **Nach 3 Sekunden** entsteht ein runder Ablauf: Button klicken, ausfüllen, absenden, zurück zur Seite.
:::

### QR-Code

Der Block **QR-Code** zeigt denselben Link als *scanbaren Code*, etwa für eine Seite, die auf einem Bildschirm im Empfang läuft. Die Farbe des Codes ändern Sie über **Farben…** im Menü des Blocks.

## Ein Dashboard zusammensetzen

```
Zeilen
├── Überschrift 1        „Auftragslage"
├── Spalten
│   ├── Zähler           Ansicht „Offene Aufträge"
│   ├── Summenkarte      Ansicht „Offene Aufträge", Spalte „Betrag"
│   └── Ringdiagramm     Ansicht „Alle Aufträge", Spalte „Status"
└── Ansicht              Ansicht „Offene Aufträge"
```

::: tip Je Kennzahl eine Ansicht
Jeder Auswertungsblock bezieht sich auf eine Ansicht. Für vier Kennzahlen brauchen Sie also gegebenenfalls vier unterschiedlich gefilterte Ansichten. Geben Sie ihnen sprechende Namen, dann bleibt das Dashboard leicht zu pflegen.
:::

## Weiter

* [Layout-Blöcke](/seiten/layout-bloecke)
* [Blocktypen-Referenz](/referenz/blocktypen)
* [Portal veröffentlichen](/seiten/portal-veroeffentlichen)
