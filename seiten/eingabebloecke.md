---
url: https://docs.apptivegrid.de/seiten/eingabebloecke.md
description: >-
  Mit Eingabeblöcken Antworten auf einer Seite einsammeln und jede Eingabe
  passend einstellen.
---

# Eingabeblöcke

Mit Eingabeblöcken sammelt eine Seite Antworten ein: die Rückmeldung nach einem Termin, die Bestätigung einer Unterweisung, das Foto zu einer Schadensmeldung. Anders als in einem [Formular](/formulare/felder-konfigurieren) platzieren Sie die Eingaben frei zwischen Text, Bildern und [Layouts](/seiten/layout-bloecke) und blenden sie über die [bedingte Sichtbarkeit](/seiten/sichtbarkeit) nur dort ein, wo sie gebraucht werden.

## Eingaben einfügen

Die Blockauswahl im Editor führt alle Eingaben in der Gruppe **Eingaben**:

| Zweck | Blöcke |
|---|---|
| Text | **Texteingabe**, **Mehrzeiliger Text**, **E-Mail**, **Telefon**, **URL**, **Adresse** |
| Zahlen | **Zahl**, **Dezimalzahl**, **Währung**, **Skala** |
| Datum | **Datum**, **Datum & Uhrzeit** |
| Auswahl | **Checkbox**, **Ja / Nein**, **Einzelauswahl**, **Einzelauswahl als Liste**, **Mehrfachauswahl** |
| Bezüge | **Person**, **Verweis**, **Verweise**, **Standort** |
| Dateien und Aufnahmen | **Anhang**, **Anhänge**, **Foto**, **Video-Upload**, **Sprachaufnahme**, **Unterschrift** |
| Codes | **Barcode-Scanner**, **Einmalcode** |
| Eigenes HTML | [**HTML mit Formularfeldern**](/seiten/html-bloecke) |

Jede Eingabe bekommt eine Beschriftung. Schreiben Sie dort die Frage hinein, die Sie stellen möchten.

![Eine Seite mit den Eingaben Text, Skala und mehrzeiliger Text](/screenshots/de/seiten/eingabebloecke/eingaben.webp)

## Gemeinsame Einstellungen

Die Einstellungen einer Eingabe finden Sie im Menü des Blocks. Der Griff am Block trägt den Hinweis *Klicken für Optionen*.

| Eintrag | Wirkung |
|---|---|
| **Pflichtfeld** | Die Eingabe muss ausgefüllt sein. Fehlt sie, erscheint *Dieses Feld ist erforderlich.* |
| **Nur lesbar** | Die Eingabe wird angezeigt, lässt sich aber nicht ändern |
| **Schlüssel…** | legt den Eingabeschlüssel fest |
| **Farben…** | passt die Farben des Blocks an, bei einer Checkbox etwa **Farbe der Checkbox** |
| **Anzeigen wenn…** | blendet die Eingabe abhängig von anderen Antworten ein → [Bedingte Sichtbarkeit](/seiten/sichtbarkeit) |

Je nach Eingabe kommen weitere Einträge dazu. Sie sind in den folgenden Abschnitten beschrieben.

### Der Eingabeschlüssel

::: tip Der Eingabeschlüssel verbindet die Eingabe mit Regeln und Flows
Die Anwendung erklärt ihn so: *Der Name, unter dem diese Antwort gespeichert und weitergegeben wird.*

Sie brauchen ihn an zwei Stellen:

* in der [bedingten Sichtbarkeit](/seiten/sichtbarkeit), wenn Sie eine Regel als Ausdruck schreiben, etwa `formValues.get('alter')`
* in [Flows](/flows/daten-zwischen-schritten), wenn die Seite Antworten an einen Ablauf übergibt

Über **Schlüssel…** öffnen Sie den Dialog **Eingabeschlüssel**. Dort gilt: *Leer lassen, um die Beschriftung zu verwenden. Schlüssel müssen auf der Seite eindeutig sein.*

Vergeben Sie sprechende Schlüssel wie `alter` oder `abteilung`, bevor Sie Regeln und Flows darauf aufbauen. Ändern Sie einen Schlüssel später, passen Sie die Regeln an, die ihn verwenden.
:::

Im Menü der Seite zeigt **Eingabeschlüssel…** alle Schlüssel einer Seite auf einmal. Mit **Fehlende Schlüssel erzeugen** füllen Sie dort die Schlüssel aus, die noch leer sind.

## Auswahl

**Einzelauswahl**, **Einzelauswahl als Liste** und **Mehrfachauswahl** bieten feste Antworten an. Über **Optionen…** im Blockmenü pflegen Sie die Auswahlmöglichkeiten: *Füge sie hinzu, benenne sie um, entferne oder sortiere sie.*

Die Einzelauswahl zeigt die Optionen als aufklappbare Auswahl, die Variante **als Liste** zeigt alle Optionen gleichzeitig. Das eignet sich für wenige Antworten, die man auf einen Blick erfassen soll.

## Skala

Die **Skala** erfasst eine Bewertung als Zahl. Über **Skaleneinstellungen…** legen Sie fest, *wie die Skala aussieht und welche Zahlen sie anbietet*.

| Einstellung | Auswahl |
|---|---|
| **Stil** | **NPS (0 bis 10)**, **Segmentierte Buttons**, **Sterne**, **Gesichter**, **Schieberegler** |
| **Minimum** / **Maximum** | Wertebereich |
| **Schrittweite** | Abstand zwischen den Werten |
| **Beschriftung für den niedrigsten Wert** / **Beschriftung für den höchsten Wert** | Text an den beiden Enden |
| **Farbe** | Farbe der Skala |

Beim Stil **NPS (0 bis 10)** steht der Wertebereich fest: *Der NPS-Stil geht immer von 0 bis 10.*

::: tip Stil nach Zweck wählen

* **Sterne**: vertraut für Produkt- und Servicebewertungen
* **Gesichter**: niedrigschwellig, gut für kurze Rückmeldungen
* **NPS (0 bis 10)**: der etablierte Aufbau für Weiterempfehlungsfragen
* **Segmentierte Buttons**: neutral, gut mit Beschriftungen an den Enden
* **Schieberegler**: für größere Wertebereiche

Die Beschriftungen an den Enden lohnen sich fast immer: „trifft gar nicht zu" bis „trifft voll zu" macht aus Zahlen eine verständliche Frage.
:::

## Checkbox

Zusätzlich zu den gemeinsamen Einstellungen bietet das Blockmenü der **Checkbox** den Schalter **Muss angehakt sein**. Ist er an, muss der Haken gesetzt sein. Sonst erscheint der Hinweis *Bitte setze hier einen Haken.*

::: tip Für Einwilligungen
Für Zustimmungen zu Teilnahmebedingungen oder Datenschutzhinweisen ist **Muss angehakt sein** die passende Einstellung: Die Seite lässt sich dann nur mit gesetztem Haken absenden.
:::

## Ja / Nein

Der Block **Ja / Nein** zeigt eine Entscheidung als zwei Buttons. Über **Ja/Nein-Beschriftungen…** ändern Sie *die Wörter auf den beiden Buttons*:

| Einstellung | Wirkung |
|---|---|
| **Beschriftung für Ja** | Text des zustimmenden Buttons |
| **Beschriftung für Nein** | Text des ablehnenden Buttons |

::: tip Deutlicher als eine Checkbox
Bei bewussten Entscheidungen wie „Teilnahme zusagen" und „Absagen" ist dieser Block klarer als eine Checkbox, weil beide Möglichkeiten sichtbar sind.
:::

## Anhänge

**Anhang** nimmt eine Datei entgegen, **Anhänge** mehrere. Über **Dateilimits…** im Blockmenü von **Anhänge** legen Sie fest, *wie viele Dateien und welche Typen dieses Feld annimmt*.

| Einstellung | Wirkung |
|---|---|
| **Maximale Anzahl Dateien** | begrenzt die Anzahl. Ohne Angabe gilt **Unbegrenzt** |
| **Erlaubte Dateitypen** | **PDF**, **Bilder**, **PNG**, **JPEG**, **CSV**. *Ohne Auswahl sind alle Typen erlaubt. Bilder umfasst PNG und JPEG.* |
| **Nur ergänzen** | *Vorhandene Dateien bleiben; Besucher können nur neue hinzufügen.* |

::: tip Typen einschränken spart Rückfragen
Wenn Sie ein PDF brauchen, wählen Sie **PDF**. So kommen die Unterlagen gleich im passenden Format an.
:::

## Foto, Video, Sprachaufnahme und Unterschrift

Diese Blöcke nehmen direkt über das Gerät auf:

| Block | Was Besucher tun | Einstellungen |
|---|---|---|
| **Foto** | über **Foto aufnehmen** ein Foto beisteuern | **Foto-Einstellungen…** mit **Anweisung**, **Datum und Uhrzeit im Foto anzeigen** und **Button-Farbe** |
| **Video-Upload** | über **Video aufnehmen** ein Video aufzeichnen | **Video-Einstellungen…** mit **Anweisung** |
| **Sprachaufnahme** | mit **Aufnehmen** und **Stopp** eine Sprachnachricht aufzeichnen | |
| **Unterschrift** | im Feld unterschreiben, mit **Löschen** neu beginnen | |

Die **Anweisung** ist ein kurzer Text, der der Person bei der Aufnahme angezeigt wird, zum Beispiel „Bitte das Typenschild vollständig fotografieren".

### Datum und Uhrzeit im Foto

Soll ein Foto zeigen, wann es entstanden ist, schalten Sie in den **Foto-Einstellungen…** den Schalter **Datum und Uhrzeit im Foto anzeigen** ein. Die Anwendung erklärt: *Die Serverzeit wird in die Ecke jedes Fotos gezeichnet.* Der Zeitstempel kommt also nicht von der Uhr des Geräts, sondern von ApptiveGrid, und steht dauerhaft im Bild.

Wer die Seite ausfüllt, sieht beim Aufnehmen den Hinweis: *Richte die Kamera auf das, was du zeigen möchtest, und tippe auf den Auslöser. Datum und Uhrzeit werden ins Bild eingebrannt.*

Ein Foto mit Zeitstempel entsteht immer live mit der Kamera. Ein vorhandenes Bild lässt sich dafür nicht auswählen. Zwei Hinweise können dabei erscheinen:

| Hinweis | Was zu tun ist |
|---|---|
| *Dieses Foto muss mit der Kamera aufgenommen werden, und dieser Browser kann hier keine öffnen. Öffne die Seite auf einem Gerät mit Kamera.* | die Seite auf einem Smartphone oder Tablet öffnen |
| *Die Serverzeit konnte nicht geladen werden, deshalb kann das Foto nicht gestempelt werden. Prüfe deine Verbindung und versuche es erneut.* | Verbindung prüfen und **Erneut versuchen** wählen |

::: tip Nachvollziehbar dokumentieren
Auf der Baustelle hält die Bauleitung den Fortschritt fest, die Hausverwaltung den Wasserschaden im Keller, der Außendienst den Zählerstand beim Kunden. Mit Datum und Uhrzeit im Bild ist jedes Foto auch Wochen später eindeutig zugeordnet, ohne dass jemand die Uhrzeit von Hand notiert.
:::

Steht die Sprachaufnahme in einem Browser nicht zur Verfügung, erscheint der Hinweis *Sprachaufnahme wird in diesem Browser nicht unterstützt.*

## Video

Der Block **Video** aus der Gruppe **Speziell** zeigt ein Video, *eine URL oder ein hochgeladenes Video*. Mit dem Schalter **Muss bis zum Ende angesehen werden** im Blockmenü wird das Ansehen zur Voraussetzung. Der Hinweis für Besucher lautet dann: *Bitte sieh dir das Video bis zum Ende an.*

::: tip Für Unterweisungen
Zusammen mit dem Layout [**Schritte**](/seiten/layout-bloecke) und einer Checkbox mit **Muss angehakt sein** bilden Sie eine einfache Unterweisung ab: Video ansehen, Kenntnisnahme bestätigen, absenden.
:::

## Barcode-Scanner

Der **Barcode-Scanner** liest einen Code mit der Kamera. Besucher wählen **Code scannen** und sehen den Hinweis *Halte den Code vor die Kamera.*

Über **Scanner-Einstellungen…** stellen Sie den Block ein:

| Einstellung | Wirkung |
|---|---|
| **Textfeld anzeigen** | erlaubt zusätzlich die Eingabe von Hand. *Aus: Der Code kann nur gescannt, nicht getippt werden.* |
| **Button-Farbe** | Farbe des Buttons |

::: tip Textfeld anzeigen
Mit **Textfeld anzeigen** kann die Person die Nummer auch abtippen, etwa bei schwachem Licht oder einem beschädigten Etikett. Lässt sich die Kamera nicht starten, erscheint *Die Kamera konnte nicht gestartet werden.*
:::

## Einmalcode

Der **Einmalcode** zeigt ein Feld je Ziffer, wie man es von Bestätigungscodes kennt. Über **Codelänge…** legen Sie fest, *wie viele Ziffern der Code hat*. Ist der Code unvollständig, erscheint *Bitte gib den ganzen Code ein.*

## Währung, Verweis und Person

* **Währung**: Über **Währung…** wählen Sie *die Währung, nach der dieses Eingabefeld fragt, und wie viele Nachkommastellen es zeigt*.
* **Verweis** und **Verweise**: Besucher wählen eine oder mehrere Zeilen einer Tabelle. Beim Einfügen wählen Sie die Ansicht, aus der gewählt wird. Über **Verknüpfte Ansicht…** ändern Sie sie später.
* **Person**: wählt eine Person aus, zum Beispiel einen Bearbeiter. Die Auswahl steht innerhalb der Anwendung bereit. Außerhalb davon zeigt der Block den Hinweis *Personen kannst du nur in der App auswählen.*

## Felder eines Grids

Der Block **Felder eines Grids** aus der Gruppe **Daten & Karten** erspart das Einfügen einzelner Eingaben: Sie wählen eine Ansicht, und der Block zeigt *für jedes Feld einer Ansicht ein Eingabefeld*. Über **Ansicht wählen…** im Blockmenü wechseln Sie die Ansicht. Die Anwendung weist dabei darauf hin: *Wenn du eine Ansicht wählst, ersetzt sie die Eingabefelder dieses Blocks durch ein Eingabefeld pro Feld dieser Ansicht.*

## Weiter

* [Blocktypen-Referenz](/referenz/blocktypen)
* [Bedingte Sichtbarkeit](/seiten/sichtbarkeit)
* [Layout-Blöcke](/seiten/layout-bloecke)
* [Seiten in Flows](/flows/seiten-in-flows)
