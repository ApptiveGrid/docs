---
url: https://docs.apptivegrid.de/fehlerbehebung/haeufige-fehlermeldungen.md
description: >-
  Fehlermeldungen und Hinweise in ApptiveGrid im Wortlaut, mit Ursache und
  Lösung.
---

# Häufige Fehlermeldungen

Meist steckt hinter einer Meldung eine einfache Ursache, die sich mit wenigen Klicks beheben lässt. Die Meldungen stehen hier **im Wortlaut**, damit Sie direkt danach suchen können. Die Anwendung spricht Sie dabei mit „du“ an.

\[\[toc]]

## Daten und Einträge

### Löschen nicht möglich

Darunter nennt die Meldung den Grund, zum Beispiel:

> *Der Eintrag ist noch an einer anderen Stelle referenziert.*

> *Der Eintrag wird noch von {names} referenziert.*

Der Eintrag ist über eine Verknüpfung mit einem anderen Eintrag verbunden. Die zweite Fassung nennt zusätzlich, **wer** darauf verweist. Dann können Sie direkt dorthin gehen. Dieselbe Meldung gibt es für Felder (*Das Feld ist noch an einer anderen Stelle referenziert.*) und für Grids (*Das Grid ist noch an einer anderen Stelle referenziert.*), jeweils auch mit Namen.

**Lösung:** Lösen Sie zuerst die Verknüpfungen, die auf diesen Eintrag zeigen. Nennt die Meldung keine Namen, hilft eine gefilterte Ansicht im verweisenden Grid, alle betroffenen Einträge zu finden.

Das ist eine Schutzfunktion: Kein Verweis zeigt ins Leere. → [Einträge mit Verknüpfungen löschen](/grids/verknuepfungen#eintrage-mit-verknupfungen-loschen) · [Feld löschen](/grids/felder#feld-loschen)

### Änderung nicht möglich: Ein Filter verwendet dieses Feld.

Sie wollen ein Feld ändern, auf das ein Filter zeigt. Die Meldung erscheint unter der Überschrift *Anfrage fehlgeschlagen*.

**Lösung:** Entfernen Sie die Bedingung im Filter der betreffenden Ansicht, ändern Sie das Feld und setzen Sie die Bedingung danach neu. Der Filter kann in **jeder** Ansicht des Grids liegen, nicht nur in der gerade geöffneten.

### Links auf Grids, die bereits an einer anderen Stelle verlinkt sind, sind noch nicht möglich.

Sie wollen auf ein Grid verweisen, das seinerseits schon anderswo verknüpft ist. Verknüpfungen sind einstufig.

**Lösung:** Datenmodell flacher halten, direkt auf das Zielgrid verweisen oder den Wert über ein [berechnetes Feld](/grids/berechnete-felder) herüberholen. → [Die Grenze: keine verschachtelten Verknüpfungen](/grids/verknuepfungen#die-grenze-keine-verschachtelten-verknupfungen)

### Ein Feld mit diesem Namen gibt es schon.

Feldnamen sind innerhalb eines Grids eindeutig. Wählen Sie einen anderen Namen, etwa mit einem Zusatz wie „Lieferdatum (geplant)“. → [Felder anlegen und ändern](/grids/felder)

Für Spaces lautet die Meldung *Einen Space mit diesem Namen gibt es schon.* → [Space anlegen](/spaces/space-anlegen)

### Höchstens {max} Zeichen.

Der Name ist zu lang. Die Zahl im Hinweis nennt die erlaubte Länge. Kürzen Sie den Namen und nutzen Sie für Erklärungen die Beschreibung des Feldes.

### Kein Eintrag passt zu deiner Suche.

Bei der Auswahl für ein Verknüpfungsfeld gibt es keinen Treffer.

**Häufige Ursache:** Die Auswahl zeigt die Einträge der Ansicht, die am Feld unter **Verknüpfen mit** gewählt ist. Ist diese Ansicht gefiltert, fehlen Einträge, die nicht zum Filter passen. Prüfen Sie den Suchbegriff und den Filter dieser Ansicht. → [Grids verknüpfen](/grids/verknuepfungen)

### Nicht im aktuellen Filter

Kein Fehler, sondern ein Hinweis: Sie haben in einer gefilterten Tabelle einen Eintrag angelegt, der nicht zum Filter passt. Er bleibt sichtbar, damit Sie ihn in Ruhe ausfüllen können. Die Fußzeile zählt ihn gesondert, etwa *7 von 7 Einträgen + 1 neu*.

Laden Sie die Ansicht später neu, erscheint er nur noch in Ansichten, zu deren Filter er passt. Gelöscht ist er **nicht**. → [Neue Einträge und der Filter](/ansichten/filtern-sortieren-gruppieren#neue-eintrage-und-der-filter) · [Wenn ein Eintrag verschwindet](/grids/eintraege#wenn-ein-eintrag-verschwindet)

### Keine Einträge passen zum Filter

Ein temporärer Filter blendet alle Einträge aus. Ändern Sie den Filter oder löschen Sie ihn, dann sind die Einträge wieder zu sehen. → [Leerzustand anpassen](/ansichten/leerzustand)

***

## Eingaben in Tabelle und Eintrag

Beim Bearbeiten einer Zelle oder eines Eintrags prüft ApptiveGrid den Wert passend zum Feldtyp. Die Meldung erscheint direkt am Feld, und der Wert wird erst gespeichert, wenn er passt.

| Meldung | Feldtyp | Lösung |
|---|---|---|
| *Gib eine Zahl ein, z. B. 1234,5.* | **Zahl**, **Kommazahl**, **Währung** | Nur Ziffern und ein Dezimaltrennzeichen eingeben, keine Buchstaben oder Einheiten |
| *Gib eine gültige E-Mail-Adresse ein, z. B. name@example.com.* | **E-Mail** | Vollständige Adresse mit `@` und Domain eingeben |
| *Eine Telefonnummer besteht aus Ziffern und darf Leerzeichen und + ( ) - . / als Trenner enthalten.* | **Telefon** | Buchstaben und andere Zeichen entfernen |
| *Beginne die Telefonnummer mit der Ländervorwahl, z. B. +49.* | **Telefon** | Die Nummer mit `+` und Ländervorwahl beginnen |
| *Gib einen Breitengrad zwischen -90 und 90 und einen Längengrad zwischen -180 und 180 ein.* | **Adresse**, beim Eintragen der Koordinaten | Breiten- und Längengrad prüfen, oft sind sie vertauscht. Alternativ den Pin auf der Karte setzen |

::: tip Erwartete Formate in der Beschreibung nennen
Pflegen mehrere Menschen ein Feld, hilft ein kurzer Hinweis in der Beschreibung des Feldes, etwa „Bitte mit Ländervorwahl, z. B. +49 …“. → [Felder anlegen und ändern](/grids/felder#beschreibung)
:::

***

## Formulare: was Ausfüllende sehen

### Meldungen am Feld

Beim Absenden prüft das Formular die Eingaben und zeigt die Meldung direkt am Feld:

| Meldung | Bedeutung |
|---|---|
| *Dieses Feld ist erforderlich* | Ein Pflichtfeld ist leer |
| *Gib eine gültige E-Mail-Adresse ein* | Die Eingabe ist keine vollständige E-Mail-Adresse |
| *Gib eine gültige Webadresse ein* | Die Eingabe ist keine Webadresse |
| *Gib eine Telefonnummer mit Ländervorwahl ein, z. B. +49…* | Telefonnummern beginnen mit `+` und der Ländervorwahl |
| *Gib eine Zahl ein* | Das Feld erwartet eine Zahl |

**Tipp für Formularersteller:** Nennen Sie das erwartete Format im Hilfetext des Feldes. So vermeiden Sie Rückfragen. → [Felder konfigurieren](/formulare/felder-konfigurieren#validierung)

### Deine Antwort konnte nicht gesendet werden

Das Absenden hat nicht geklappt, etwa weil die Verbindung kurz weg war. Darunter steht ein genauerer Grund. Über **Zurück zum Formular** kehren Sie zu Ihren Eingaben zurück und senden nach einem Moment erneut.

Dieselbe Meldung erscheint auf den Seiten eines Flows. Als Verantwortliche oder Verantwortlicher sehen Sie dann in den Läufen des Flows nach. → [Was Endanwender sehen](/flows/durchlaufhistorie#was-endanwender-sehen)

### Das Formular kann nicht gesendet werden: Folgende ausgeblendete Pflichtfelder haben keinen Wert: …

Ein Pflichtfeld ist im Formular ausgeblendet und hat keinen Wert bekommen. Die Meldung nennt die betroffenen Felder.

**Lösung für Formularersteller:** Belegen Sie diese Felder über den Link oder eine Vorbelegung vor, oder nehmen Sie die Markierung als Pflichtfeld zurück. → [Vorausgefüllte Links](/formulare/vorausgefuellte-links)

### Dieses Formular ist nicht verfügbar

Der Link ist ungültig oder das Formular wurde entfernt. Für geteilte Ansichten und Seiten lautet die Meldung *Diese Ansicht ist nicht verfügbar* beziehungsweise *Diese Seite ist nicht verfügbar*.

**Lösung:** Prüfen Sie, ob die Adresse vollständig kopiert wurde. Als Erstellerin oder Ersteller legen Sie über **Teilen** einen neuen Link an und geben ihn weiter. → [Wenn ein Formular nicht erreichbar ist](/formulare/formular-teilen#wenn-ein-formular-nicht-erreichbar-ist)

### Anmeldung erforderlich

> *Dieser Link ist nur für angemeldete Nutzer oder Mitglieder des Spaces verfügbar.*

Der Link ist auf angemeldete Personen oder auf Mitglieder des Space beschränkt. Über **Anmelden** geht es weiter. Wer danach weiterhin keinen Zugang hat, bittet die Person, die den Link verschickt hat, um Zugriff. → [Was Besucher sehen](/zusammenarbeit/zugriff-beschraenken#was-besucher-sehen)

### Benutzername oder Passwort stimmen nicht.

Der Link ist mit Benutzername und Passwort geschützt, und die Angaben passen nicht. Es sind die Zugangsdaten, die mit dem Link weitergegeben wurden, nicht die eines ApptiveGrid-Kontos. Neu vergeben kann sie nur die Person, die den Link angelegt hat. → [Benutzername und Passwort](/zusammenarbeit/zugriff-beschraenken#ansichten-und-portale-benutzername-und-passwort)

### Gib nie Passwörter in Formularen preis.

Kein Fehler, sondern ein Sicherheitshinweis unter jedem öffentlichen Formular. Geben Sie in Formularen niemals Passwörter oder Zugangsdaten ein. → [Sicherheit](/formulare/formular-erstellen#sicherheit)

***

## CSV-Import

Beim Prüfen der Zeilen markiert der Import Werte, die nicht zum Feld passen, zum Beispiel:

| Meldung | Lösung |
|---|---|
| *Kein Datum (nutze JJJJ-MM-TT oder TT.MM.JJJJ)* | Das Datum in einer der beiden Schreibweisen angeben |
| *Keine Zahl*, *Keine ganze Zahl* | Die Zelle enthält Text, wo das Feld eine Zahl erwartet |
| *"{value}" ist keine der Auswahlmöglichkeiten* | Die Option vorher anlegen oder die Zelle korrigieren |

Alle Meldungen des Imports mit ihren Lösungen: → [Typische Probleme beim CSV-Import](/grids/csv-import#typische-probleme)

***

## Filter

### Bedingungen ohne Wert wirken nicht und werden nicht gespeichert.

Kein Fehler, sondern ein Hinweis: Eine Filterbedingung hat noch keinen Wert. Ergänzen Sie ihn oder entfernen Sie die Bedingung. → [Unvollständige Bedingungen](/ansichten/filtern-sortieren-gruppieren#unvollstandige-bedingungen)

### Gruppen lassen sich bis zu drei Ebenen tief verschachteln.

Sie haben die tiefste Ebene für Filtergruppen erreicht. Das reicht auch für Regeln wie „A und (B oder (C und D))“.

**Lösung für noch komplexere Regeln:** Legen Sie ein Feld vom Typ **Formel** an, das die Bedingung abbildet, und filtern Sie darauf. → [Filtergruppen](/ansichten/filtern-sortieren-gruppieren#filtergruppen)

***

## Ausdrücke und Formeln

Die Meldungen des Ausdruckseditors sind englisch und nennen interne Typnamen wie *ASString*.

### ASString class has no function named …

Diese Funktion gibt es für diesen Werttyp nicht. Häufigste Ursache: Der Ausdruck liefert an dieser Stelle einen anderen Typ als gedacht, nach `.isEmpty()` etwa einen Wahrheitswert und keinen Text mehr.

**Lösung:** Den Typ prüfen, im Flow etwa im aufgeklappten **Beispielergebnis** (*Typ: …*), und die Funktionen dieses Typs verwenden. → [Funktionsreferenz](/referenz/apptivescript-funktionen) · [Beispielergebnis und Rückmeldung](/apptivescript/editor#beispielergebnis-und-ruckmeldung)

### function needs 1 arguments

In den Klammern stehen zu wenige oder zu viele Werte. Die Anzahl je Funktion steht in der [Funktionsreferenz](/referenz/apptivescript-funktionen).

### Unexpected token …

Der Ausdruck ist unvollständig oder falsch geschrieben: eine fehlende Klammer, ein Punkt am Ende, doppelte Anführungszeichen statt einfacher oder ein Komma als Dezimaltrennzeichen. → [Schreibweise](/apptivescript/schreibweise)

### No field with id …

Der Ausdruck verweist auf ein Feld, das es nicht mehr gibt. Fügen Sie das Feld über **Variable einfügen** neu ein.

### Keine Meldung, aber auch kein Ergebnis

Der häufigste Fall braucht gar keine Fehlermeldung: Ein unbekannter Name, etwa ein vertippter Key oder ein falsch geschriebener Funktionsname, gilt als leerer Wert.

| Beobachtung | Wahrscheinliche Ursache |
|---|---|
| Formelspalte bleibt leer | Ausdruck greift ins Leere oder ein beteiligtes Feld ist leer |
| Block erscheint **nie** | Falscher Key in der Sichtbarkeitsregel |
| Block erscheint **immer** | Fehlerhafter Ausdruck: Lässt er sich nicht auswerten, bleibt der Block sichtbar |
| Filter liefert nichts | Bedingung ergibt keinen Wahrheitswert |
| Platzhalter im Flow-Text bleibt leer | Der Pfad zum Wert stimmt nicht |

→ [Werte referenzieren](/apptivescript/werte-referenzieren)

***

## Anmeldung und Registrierung

Diese Meldungen erscheinen auf der Anmeldeseite, noch bevor die Anwendung geladen ist.

### Anmeldung fehlgeschlagen

> *Wir konnten Sie leider nicht anmelden. Bitte überprüfen Sie Ihre E-Mail-Adresse und Ihr Passwort.*

E-Mail oder Passwort stimmen nicht.

**Lösung:** Eingabe prüfen, sonst [Passwort zurücksetzen](/erste-schritte/konto-und-anmeldung#passwort-vergessen). Wurde das Konto über Google, Apple oder Microsoft angelegt, gibt es kein Passwort. Dann führt die entsprechende Schaltfläche weiter.

### Sitzung abgelaufen

> *Ihre Anmeldung ist abgelaufen oder konnte nicht abgeschlossen werden.*

Die Anmeldeseite wurde direkt aufgerufen, etwa aus einem Lesezeichen, oder lag länger als eine halbe Stunde offen.

**Lösung:** **Erneut anmelden** wählen. Das Lesezeichen gehört auf `app.apptivegrid.de`, nicht auf die Anmeldeseite. → [Sitzung abgelaufen](/erste-schritte/konto-und-anmeldung#sitzung-abgelaufen)

### Genehmigung erforderlich

Diese Meldung kommt von Microsoft, nicht von ApptiveGrid: Ihre Organisation lässt die Anmeldung fremder Anwendungen nicht ohne Zustimmung der Administration zu.

**Lösung:** Anfrage aus dem Dialog an die Administration schicken, sofern angeboten. Freigegeben wird ApptiveGrid einmalig in Microsoft Entra. → [Anmeldung mit Microsoft](/erste-schritte/anmeldung-mit-microsoft)

### Wir konnten mit der von Ihnen eingegebenen E-Mail und dem Passwort kein Konto erstellen.

Die Registrierung ist fehlgeschlagen. Die Meldung nennt den Grund nicht. Prüfen Sie deshalb auch, ob zu der Adresse bereits ein Konto besteht.

**Lösung:** Angaben prüfen. Besteht das Konto schon, stattdessen anmelden oder das Passwort zurücksetzen. → [Konto anlegen](/erste-schritte/konto-und-anmeldung#konto-anlegen)

### Wir konnten das Passwort nicht zurücksetzen.

Der Link zum Zurücksetzen hat nicht funktioniert oder das Passwort wurde nicht angenommen.

**Lösung:** Zurücksetzen erneut anstoßen und den Link aus der neuesten E-Mail verwenden. → [Passwort vergessen](/erste-schritte/konto-und-anmeldung#passwort-vergessen)

### Pflichtfeld · Mindestens 3 Zeichen · Mindestens 8 Zeichen verwenden · Bitte geben Sie ein gültige E-Mail Adresse ein

Die Eingabeprüfung des Registrierungsformulars. Vorname und Nachname brauchen mindestens 3 Zeichen, das Passwort mindestens 8 und höchstens 128. Darüber meldet das Formular *Höchstens 128 Zeichen verwenden*. Dieselbe Passwortprüfung greift beim Zurücksetzen.

***

## Zugriff und Freigaben

### Kein Zugriff · Nicht gefunden

> *Du hast keine Berechtigung, das anzuzeigen.*

> *Diese Ressource existiert nicht oder wurde entfernt.*

Sie öffnen etwas, das gelöscht wurde oder für das Ihre [Rolle](/zusammenarbeit/rollen) nicht reicht, etwa über einen alten Link oder ein Lesezeichen.

**Lösung:** Prüfen Sie den Link. Brauchen Sie Zugriff, bitten Sie den Eigentümer oder einen Admin des Space, ihn mit Ihnen zu teilen. → [Personen einladen](/zusammenarbeit/personen-einladen)

### Seite nicht gefunden

> *Die Seite, die du suchst, existiert nicht.*

Die Adresse gibt es in ApptiveGrid nicht, oft wegen eines unvollständig kopierten Links. **Zu den Spaces** führt zurück zur Übersicht.

### Dieser geteilte Space ist nicht mehr verfügbar

> *Die Person, die den Space geteilt hat, hat ihn gelöscht, oder dein Zugriff wurde entfernt. Die Freigabe bleibt in deiner Liste, bis du sie verlässt.*

**Lösung:** Wenden Sie sich bei Bedarf an die Person, die den Space geteilt hat. Mit **Freigabe verlassen** räumen Sie Ihre Liste auf. → [Was eingeladene Personen sehen](/spaces/space-loeschen#was-eingeladene-personen-sehen)

### Dieser Space ist schon mit dieser Person geteilt.

Die Person hat bereits Zugriff. Ändern Sie stattdessen ihre Rolle in der Liste *Personen mit Zugriff*. → [Hinweise beim Teilen](/zusammenarbeit/personen-einladen#hinweise-beim-teilen)

### Du kannst einen Space nicht mit dir selbst teilen.

Sie haben Ihre eigene Adresse eingetragen.

### Für {email} gibt es noch kein Konto. Stattdessen eine Einladung schicken?

Zu dieser Adresse gibt es noch kein ApptiveGrid-Konto. Prüfen Sie die Schreibweise oder wählen Sie **Einladung schicken**. Die Person bekommt dann eine E-Mail. → [Wenn es zu der Adresse noch kein Konto gibt](/zusammenarbeit/personen-einladen#wenn-es-zu-der-adresse-noch-kein-konto-gibt)

### Alle Plätze deines Plans für Personen, die bearbeiten dürfen, sind belegt.

Für die Rollen *Bearbeiter* und *Admin* ist kein Platz mehr frei. Teilen mit der Rolle *Leser* bleibt möglich, Leser sind kostenfrei.

**Lösung:** Rolle *Leser* vergeben oder als Eigentümer weitere Plätze buchen. → [Wenn alle Plätze belegt sind](/zusammenarbeit/sitzplaetze#wenn-alle-platze-belegt-sind)

### Die lizenzierten Plätze deines Plans sind überschritten

Im Space arbeiten mehr Personen mit Bearbeitungsrechten, als Plätze vorhanden sind. Den Hinweis sieht der Eigentümer beim Öffnen des Space.

**Lösung:** Rollen auf *Leser* ändern, das ist kostenfrei, oder weitere Plätze buchen. → [Wenn die Plätze nicht reichen](/zusammenarbeit/sitzplaetze#wenn-die-platze-nicht-reichen)

***

## Flows

### Es wurde kein früherer Lauf gefunden. Starte den Flow zuerst.

Sie wollen einen Flow mit **Erneut starten** wiederholen, es gab aber noch keinen Lauf.

**Lösung:** Erst einmal regulär testen. → [Testen mit dem Auslöser „Webhook“](/flows/testen#testen-mit-dem-ausloser-webhook)

### Der letzte Lauf hat keine Daten, die sich wiederholen lassen.

Der letzte Lauf hat keine Eingangsdaten mitgebracht, die sich erneut senden ließen. Starten Sie einen Testlauf mit **Mit Test-Daten starten…** und eigenen Beispieldaten. → [Flows testen](/flows/testen)

### Richte zuerst den Auslöser ein, um den Flow zu testen.

**Flow testen** wird aktiv, sobald der Auslöser vollständig eingerichtet ist, etwa mit Grid oder Formular. → [Häufige Ursachen](/flows/testen#haufige-ursachen)

### Fehlgeschlagen

Ein Lauf oder Schritt trägt diesen Status. Welcher Schritt gescheitert ist und warum, zeigt der Lauf im Reiter **Läufe**. Ein fehlgeschlagener Schritt bietet dort **Erneut ausführen**. → [Fehler nachvollziehen](/flows/durchlaufhistorie#fehler-nachvollziehen)

***

## Seiten und Portale

### Diese Ansicht hat keine Zahlenspalte (Ganzzahl, Dezimalzahl oder Währung).

Die **Summenkarte** braucht in der gewählten Ansicht ein Feld vom Typ **Zahl**, **Kommazahl** oder **Währung**.

**Häufige Ursache:** Das Feld existiert, ist in dieser Ansicht aber ausgeblendet. → [Summenkarte](/seiten/auswertungen#summenkarte)

### Keine Spalte ausgewählt.

Für die Summenkarte ist keine Spalte gewählt. Wählen Sie sie über **Andere Ansicht wählen…** neu. → [Summenkarte](/seiten/auswertungen#summenkarte)

### Summiert über die ersten {rows} Zeilen.

Kein Fehler, aber wichtig: Die angezeigte Summe umfasst nicht alle Einträge.

**Lösung:** Für belastbare Gesamtsummen eine [Gruppierung mit Aggregat](/ansichten/filtern-sortieren-gruppieren#aggregate) oder ein [berechnetes Feld](/grids/berechnete-felder) verwenden oder die Ansicht mit einem Filter eingrenzen.

### {n} Eingabe hat weder name noch id und wird nicht gesendet.

Betrifft HTML-Blöcke mit Formularfeldern. Ohne `name`- oder `id`-Attribut wird der Wert nicht übergeben. → [Übergabe prüfen](/seiten/html-bloecke#ubergabe-prufen)

### {n} Dateien konnten nicht hochgeladen werden

Die **Dateiliste** konnte nicht alle Dateien übernehmen. Versuchen Sie die betroffenen Dateien einzeln noch einmal. Hält das an, melden Sie es über **Hilfe und Support**. → [Hilfe und Support](/erste-schritte/oberflaeche#hilfe-und-support)

***

## Allgemeine Meldungen

### Etwas ist schiefgelaufen · Anfrage fehlgeschlagen

Ein Inhalt ließ sich nicht laden oder eine Änderung nicht speichern. Unter *Anfrage fehlgeschlagen* steht oft ein genauerer Grund.

**Lösung:** **Erneut versuchen** wählen. Tritt die Meldung wieder auf, geben Sie dem ApptiveGrid-Team über **Problem melden** direkt Bescheid. Die Details des Fehlers werden dabei mitgeschickt. → [Übergreifende Elemente](/erste-schritte/oberflaeche#ubergreifende-elemente)

### Der Anmeldedienst ist nicht erreichbar

> *Deine Sitzung ist weiterhin gespeichert. Prüfe deine Verbindung und versuche es erneut.*

Die Anwendung konnte Ihre Anmeldung gerade nicht bestätigen, meist wegen einer unterbrochenen Verbindung. Sie bleiben angemeldet.

**Lösung:** Verbindung prüfen und **Erneut versuchen** wählen.

### Wartungsarbeiten

> *ApptiveGrid wird gerade gewartet. Sobald die Wartung beendet ist, geht es hier von selbst weiter, und deine Eingaben bleiben erhalten.*

Statt der gewohnten Inhalte erscheint dieser Hinweis über der ganzen Anwendung. ApptiveGrid wird gerade kurz gewartet. Die geöffnete Seite bleibt darunter erhalten, ebenso offene Dialoge und begonnene Eingaben.

Wollten Sie gerade etwas speichern, bleibt der Dialog mit Ihren Eingaben offen und nennt den Grund:

> *Wartungsarbeiten*
>
> *Die Datenbank wird gerade gewartet. Versuche es in ein paar Minuten noch einmal.*

**Lösung:** Lassen Sie die Seite geöffnet. Sobald die Wartung beendet ist, verschwindet der Hinweis von selbst und die Inhalte werden neu geladen. Mit **Jetzt prüfen** sehen Sie sofort nach, ob es schon weitergeht. Eine Änderung, die während der Wartung nicht gespeichert wurde, speichern Sie danach einfach noch einmal.

### Eine neue Version ist verfügbar. Lade die Seite neu, um die neuesten Updates zu erhalten.

Kein Fehler: ApptiveGrid wurde aktualisiert. Mit **Neu laden** arbeiten Sie sofort mit dem aktuellen Stand.

***

## Keine Meldung, aber trotzdem ein Problem

Manches zeigt sich ohne Fehlermeldung:

| Beobachtung | Ursache |
|---|---|
| Eine Schaltfläche fehlt | Fehlende Berechtigung → [Ich sehe eine Schaltfläche nicht](/fehlerbehebung/fehlende-schaltflaechen) |
| Ein Flow startet nicht | Auslöser zeigt auf ein anderes Grid oder Formular, oder der Flow ist ausgeschaltet → [Häufige Ursachen](/flows/testen#haufige-ursachen) |
| Ein Flow startet sehr oft | Eine Aktion des Flows ändert Einträge in dem Grid, auf das der Auslöser hört |
| Ein Eintrag ist verschwunden | Er passt nicht mehr zum Filter der Ansicht → [Wenn ein Eintrag verschwindet](/grids/eintraege#wenn-ein-eintrag-verschwindet) |
| Ein Feld fehlt im Formular | Berechnete Felder füllt ApptiveGrid selbst, sie lassen sich nicht abfragen → [Welche Felder nicht abgefragt werden können](/formulare/felder-konfigurieren#welche-felder-nicht-abgefragt-werden-konnen) |
| Ein Portal zeigt zu viele Daten | Die eingebettete Ansicht ist nicht ausreichend gefiltert |
| Eine Formelspalte bleibt leer | Tippfehler im Ausdruck → [Ausdrücke und Formeln](#ausdrucke-und-formeln) |

## Weiter

* [Ich sehe eine Schaltfläche nicht](/fehlerbehebung/fehlende-schaltflaechen)
* [Rollen](/zusammenarbeit/rollen)
* [Hilfe und Support](/erste-schritte/oberflaeche#hilfe-und-support)
* [Glossar](/referenz/glossar)
