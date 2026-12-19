---
url: https://docs.apptivegrid.de/formulare/formular-erstellen.md
description: Ein Formular auf ein Grid anlegen, Felder auswählen, gestalten und teilen.
---

# Ihr erstes Formular

Mit einem **Formular** sammeln Sie Daten direkt in einem Grid: Anmeldungen, Anfragen, Störungsmeldungen oder Rückmeldungen. Sie bestimmen, welche Felder abgefragt werden, wie das Formular aussieht und was nach dem Absenden passiert.

Wer einen Formularlink hat, kann das Formular ohne Anmeldung öffnen und absenden. Den Zugriff können Sie bei Bedarf einschränken, siehe [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken).

## Formular anlegen

1. Klappen Sie in der Seitenleiste das Grid auf, in das die Daten laufen sollen.
2. Wählen Sie unter dem Grid **Ansicht oder Formular hinzufügen** und dort **Formular hinzufügen**.
3. Vergeben Sie im Dialog **Neues Formular** einen Namen und bestätigen Sie mit **Formular anlegen**.

Danach öffnet sich der Formular-Editor. Ein neues Formular enthält bereits alle Felder des Grids, die sich in einem Formular abfragen lassen. Sie können es also sofort teilen. Entfernen Sie, was Sie nicht abfragen möchten, und bringen Sie die übrigen Felder in die gewünschte Reihenfolge.

::: tip Ein Formular gehört immer zu einem Grid
Ein Formular schreibt in genau ein Grid. Sollen Daten in mehrere Grids fließen, legen Sie mehrere Formulare an oder lassen einen [Flow](/flows/aktionen) die Verteilung übernehmen.
:::

## Der Formular-Editor

Ein bestehendes Formular öffnen Sie in der Seitenleiste und wechseln mit **Formular bearbeiten** in den Editor. Er hat drei Reiter:

| Reiter | Inhalt |
|---|---|
| **Felder** | Felder und Textblöcke je Formularseite: hinzufügen, sortieren, entfernen |
| **Seiten** | Formularseiten hinzufügen, sortieren und entfernen |
| **Einstellungen** | Titel, Beschreibung, Kopfbild, Verhalten nach dem Absenden, Sprachen und Aussehen |

Neben den Reitern zeigt die **Vorschau** das Formular so, wie Ausfüllende es sehen. Sie folgt Ihren Änderungen sofort. Der Hinweis dazu lautet: *Die Vorschau sendet keine Antworten.*

Änderungen übernehmen Sie mit **Speichern**. Solange etwas offen ist, steht oben *Ungespeicherte Änderungen*, danach *Gespeichert*. Mit **Abbrechen** kehren Sie zum Formular zurück. Sind noch Änderungen offen, fragt die Anwendung vorher nach (*Änderungen verwerfen?*).

![Der Formular-Editor mit der Feldliste links und der Vorschau rechts](/screenshots/de/formulare/formular-erstellen/formular-editor.webp)

## Felder hinzufügen

Im Reiter **Felder** steht jede Formularseite mit ihren Feldern und Textblöcken.

* **Feld hinzufügen** übernimmt ein vorhandenes Feld des Grids ins Formular.
* **Neues Feld…** am Ende dieser Liste legt ein *neues* Feld im Grid an und fügt es gleich ein.
* **Text hinzufügen** setzt einen Textblock zwischen die Felder.

Sind bereits alle Felder enthalten, steht dort *Alle Felder des Grids sind schon im Formular.*

::: warning „Neues Feld…“ verändert das Grid
Dieser Eintrag legt ein neues Feld im Grid an, nicht nur etwas im Formular. Das Feld gehört danach dauerhaft zum Grid, auch wenn Sie es wieder aus dem Formular nehmen.
:::

Die Reihenfolge ändern Sie, indem Sie einen Eintrag am Griff ziehen, auch auf eine andere Seite, oder mit den Pfeil-Buttons. Über das Entfernen-Symbol nehmen Sie ein Feld aus dem Formular. Das Feld im Grid und seine Daten bleiben dabei erhalten.

Berechnete Felder wie **Wert übernehmen**, **Summe berechnen**, **Formel**, **Erstellt von** und **Erstellt am** füllt ApptiveGrid selbst. Sie werden deshalb nicht in Formularen abgefragt. Details in der [Spaltentypen-Referenz](/referenz/spaltentypen).

## Feldeinstellungen

Ein Klick auf ein Feld im Reiter **Felder** öffnet seine Einstellungen. Auf breiten Bildschirmen stehen sie rechts neben der Vorschau.

| Einstellung | Wirkung |
|---|---|
| **Beschriftung** | Beschriftung im Formular. Gilt nur für dieses Formular, der Feldname im Grid bleibt. |
| **Hilfetext** | Erklärender Text zum Feld. |
| **Platzhalter** | Beispieltext im leeren Eingabefeld, bei Text-, Zahlen-, E-Mail-, Weblink-, Telefon- und Währungsfeldern. |
| **Eingabe** | Darstellung des Felds, etwa *Dropdown* oder *Auswahlliste* bei einer Einzelauswahl. |
| **Pflichtfeld** | Das Formular lässt sich ohne Eingabe nicht absenden. |
| **Mehrzeilig** | Bei Textfeldern: mehrere Zeilen statt einer. |
| **Barcode-Scanner** | Fügt neben dem Eingabefeld eine Scan-Schaltfläche hinzu. |
| **Anhänge nur hinzufügen** | Bei Dateifeldern: vorhandene Dateien bleiben, neue lassen sich ergänzen. |
| **Versteckt** | Das Feld wird nicht angezeigt, sein Wert aber mitgesendet. |
| **Nur lesen** | Das Feld wird angezeigt, lässt sich aber nicht bearbeiten. |
| **Vorbelegung** | Ein Wert, der beim Öffnen bereits eingetragen ist. |

::: tip „Versteckt“ und „Vorbelegung“ gehören zusammen
Ein verstecktes Feld entfaltet seinen Nutzen erst mit einem Wert. Beispiel: Ein verstecktes Feld *Quelle* wird über einen [vorausgefüllten Link](/formulare/vorausgefuellte-links) mit `Newsletter` befüllt. Die ausfüllende Person sieht davon nichts, aber Sie wissen später, woher die Anmeldung kam.
:::

Einige dieser Einstellungen sind tarifabhängig. Welche das sind und alle Details stehen unter [Felder konfigurieren](/formulare/felder-konfigurieren).

## Texte und Textblöcke

**Titel** und **Beschreibung** des Formulars stehen im Reiter **Einstellungen**. Der **Interne Name** dort ist der Name, unter dem das Formular in der Seitenleiste erscheint.

Zwischen die Felder setzen Sie im Reiter **Felder** mit **Text hinzufügen** erklärende Abschnitte. Für jeden Textblock wählen Sie unter **Stil** zwischen **Überschrift** und **Absatz** und tragen den **Text** ein.

::: tip Lange Formulare gliedern
Überschriften sind das einfachste Mittel für übersichtliche Formulare. Bei vielen Feldern lohnen sich [mehrere Formularseiten](/formulare/mehrseitige-formulare).
:::

## Erscheinungsbild

Im Reiter **Einstellungen** legen Sie das Aussehen fest:

* **Kopfbild** über dem Formular
* unter **Aussehen** die **Farben**: *Akzentfarbe*, *Button-Farbe*, *Farbe der Kopfzeile*, *Hintergrundfarbe*, *Hintergrundfarbe der Karte*
* das **Logo** mit *Breite des Logos*
* **Karte ohne Schatten**

Das Logo ist tarifabhängig. Der Hinweis der Anwendung: *Das Formular-Logo gibt es ab dem Pro-Tarif.* Alle Einzelheiten unter [Gestaltung](/formulare/gestaltung).

## Was nach dem Absenden passiert

Der Abschnitt **Nach dem Absenden** im Reiter **Einstellungen** legt fest, was die ausfüllende Person danach sieht.

Standardmäßig erscheint *Vielen Dank!* mit dem Text *Deine Antwort ist bei uns angekommen.* Beides ändern Sie über **Erfolgstitel** und **Erfolgsmeldung**.

Unter **Danach** wählen Sie, wie es weitergeht:

| Auswahl | Verhalten |
|---|---|
| **Weitere Antwort anbieten** | Das Formular lässt sich erneut ausfüllen, für mehrere Eingaben hintereinander. |
| **Auf eine Website weiterleiten** | Weiterleitung auf eine von Ihnen angegebene **Website**. |
| **Nichts** | Es bleibt bei der Erfolgsmeldung. |

Bei den ersten beiden bestimmen Sie zusätzlich den **Auslöser**: **Button** oder **Automatisch**, auf Wunsch mit **Verzögerung (Sekunden)**.

Die Weiterleitung ist tarifabhängig. Der Hinweis der Anwendung: *Die Weiterleitung nach dem Absenden gibt es ab dem Plus-Tarif.* Alle Einzelheiten unter [Erfolgsseite und Weiterleitung](/formulare/erfolgsseite).

## Produkthinweis ausblenden

Unter einem öffentlichen Formular steht das ApptiveGrid-Logo. Mit **„Made in ApptiveGrid“ ausblenden** im Abschnitt **Nach dem Absenden** entfernen Sie es. Der Hinweis der Anwendung: *Das ApptiveGrid-Logo auszublenden ist ab dem Plus-Plan möglich.*

## Weitere Einstellungen

Ebenfalls im Reiter **Einstellungen**:

| Einstellung | Zweck |
|---|---|
| **Absende-Button ausblenden** | *Für Formulare, die eine einbettende Seite absendet.* |
| **Automatisch absenden** | Das Formular wird sofort beim Öffnen abgesendet, wenn alle Felder gültige Werte haben, etwa um per QR-Code-Scan einen Flow zu starten. |
| **Angemeldeten Personen eine Kontoprüfung zeigen** | Wer beim Öffnen des Links angemeldet ist, sieht, um welches Konto es sich handelt, und kann es bestätigen oder wechseln. Sinnvoll an geteilten Geräten. |
| **Für später speichern** | Ausfüllende können unterbrechen und später weitermachen. Siehe [Speichern und später fortsetzen](/formulare/speichern-und-fortsetzen). |
| **Sprachen** | Mit **Dieses Formular übersetzen** bieten Sie das Formular in mehreren Sprachen an. Siehe [Mehrsprachige Formulare](/formulare/mehrsprachig). |

Drei davon sind tarifabhängig. Die Hinweise der Anwendung:

* *Automatisches Absenden gibt es ab dem Pro-Tarif.*
* *Speichern für später gibt es ab dem Plus-Tarif.*
* *Übersetzungen gibt es ab dem Pro-Tarif.*

::: tip Automatisch absenden braucht vollständige Werte
Automatisch gesendet wird nur, wenn alle Felder gültige Werte haben, etwa durch einen [vorausgefüllten Link](/formulare/vorausgefuellte-links) oder eine **Vorbelegung**. Fehlt etwas, wird das Formular wie gewohnt angezeigt. In der Vorschau und beim Öffnen des Formulars in der Anwendung wird nicht automatisch gesendet.
:::

## Vorschau und Veröffentlichung

Die **Vorschau** im Editor zeigt das Formular wie für Ausfüllende und sendet keine Antworten.

Zum Verteilen öffnen Sie **Teilen** und erzeugen mit **Link erstellen** einen Formularlink. Alle Wege dorthin beschreibt [Formular teilen](/formulare/formular-teilen).

## Umbenennen, duplizieren, löschen

Das Menü **…** eines Formulars finden Sie am Formular selbst und an seinem Eintrag in der Seitenleiste:

| Eintrag | Wirkung |
|---|---|
| **Umbenennen** | Ändert den Namen des Formulars. |
| **Duplizieren** | Legt eine Kopie mit Feldern, Seiten, Texten und Einstellungen an. Der vorgeschlagene Name endet auf *(Kopie)*. Links werden nicht mitkopiert, die Kopie teilen Sie mit einem eigenen Link. |
| **Löschen** | Die Rückfrage dazu: *Das Formular und seine Links werden entfernt. Antworten im Grid bleiben erhalten.* |

::: tip Varianten schnell anlegen
Brauchen Sie dasselbe Formular für zwei Anlässe, etwa eine Anmeldung für zwei Veranstaltungen, duplizieren Sie es und passen nur Titel und Texte an.
:::

## Was Ausfüllende sehen

Zur Orientierung die Beschriftungen im fertigen Formular:

| Element | Text |
|---|---|
| Absenden | *Absenden* |
| Nächste Formularseite | *Weiter* |
| Vorherige Formularseite | *Zurück* |
| Fortschritt bei mehreren Seiten | *Schritt 1 von 3* |
| Nach dem Absenden | *Vielen Dank!* / *Deine Antwort ist bei uns angekommen.* |
| Weitere Antwort | *Weitere Antwort senden* |
| Fehlendes Pflichtfeld | *Dieses Feld ist erforderlich* |

Den Text des Absende-Buttons ändern Sie im Abschnitt **Nach dem Absenden** unter **Absende-Button**.

![Das Anmeldeformular, wie Teilnehmende es öffnen und ausfüllen](/screenshots/de/formulare/formular-erstellen/formular-vorschau.webp)

## Sicherheit

Unter jedem öffentlichen Formular steht der Hinweis *Gib nie Passwörter in Formularen preis.*

::: danger Keine Passwörter oder Zahlungsdaten abfragen
Fragen Sie über Formulare niemals Passwörter, Zugangsdaten oder vollständige Zahlungsdaten ab. ApptiveGrid weist Ausfüllende ausdrücklich darauf hin, so etwas nicht einzugeben. Auffällige Formulare werden mit einer Warnung versehen oder gesperrt.

Missbräuchliche Formulare lassen sich über **Formular melden** anzeigen. Kontakt: `abuse@apptivegrid.com`.
:::

## Weiter

* [Felder konfigurieren](/formulare/felder-konfigurieren)
* [Mehrseitige Formulare](/formulare/mehrseitige-formulare)
* [Formular teilen](/formulare/formular-teilen)
* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
