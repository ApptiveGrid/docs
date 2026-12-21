---
url: https://docs.apptivegrid.de/erste-schritte/konto-und-anmeldung.md
description: >-
  Konto anlegen, anmelden, Passwort zurücksetzen, Kontoeinstellungen mit Profil,
  API-Schlüsseln und Tarif, Hilfe und Löschen des Kontos.
---

# Konto und Anmeldung

## Konto anlegen

Rufen Sie [app.apptivegrid.de](https://app.apptivegrid.de) auf. Wer nicht angemeldet ist, landet auf der Anmeldeseite; dort führt neben *Du hast noch keinen Account?* die Schaltfläche **Registrieren** weiter:

> **Account erstellen**
> *Keine Kreditkarte notwendig.*

Es gibt zwei Wege:

**Mit einem bestehenden Konto** — **Weiter mit Google**, **Weiter mit Apple** oder **Weiter mit Microsoft**. Sie vergeben dabei kein eigenes Passwort.

**Mit E-Mail und Passwort** — Sie tragen Ihre **E-Mail Adresse** ein, ergänzen **Vorname**, **Nachname** und **Passwort** und bestätigen mit **Account erstellen**.

Die Eingabeprüfung meldet *Pflichtfeld*, *Mindestens 3 Zeichen*, *Mindestens 8 Zeichen verwenden* und *Bitte geben Sie ein gültige E-Mail Adresse ein*. Schlägt das Anlegen fehl:

> *Wir konnten mit der von Ihnen eingegebenen E-Mail und dem Passwort kein Konto erstellen. Bitte überprüfen Sie Ihre E-Mail und Ihr Passwort und versuchen Sie es erneut.*

Die Meldung nennt den Grund nicht. Prüfen Sie deshalb auch, ob zu der Adresse **bereits ein Konto besteht** — dann führt [Passwort vergessen](#passwort-vergessen) weiter.

::: tip Was das Passwort erfüllen muss
Mindestens 8 und höchstens 128 Zeichen — sonst meldet das Formular *Mindestens 8 Zeichen verwenden* beziehungsweise *Höchstens 128 Zeichen verwenden*. Großbuchstaben, Ziffern oder Sonderzeichen werden nicht verlangt; Länge schützt besser als eine erzwungene Mischung. Wählen Sie trotzdem eines, das Sie nirgends sonst verwenden — an diesem Konto hängen später alle Ihre Spaces.
:::

Mit dem Anlegen stimmen Sie den Vertragsbedingungen zu:

> *Indem du „Account erstellen" oder „Weiter mit" auswählst, erklärst du dein Einverständnis mit ApptiveGrids Geschäftsbedingungen, Datenschutzbestimmungen und Auftragsverarbeitungsvertrag.*

### E-Mail bestätigen

Nach dem Absenden:

> **Account wurde erstellt!**
> *Bitte prüf dein E-Mail Postfach. Wir haben dir eine E-Mail mit einem Link zur Bestätigung gesendet.*

Der Link in dieser E-Mail schaltet das Konto frei:

> **Willkommen bei ApptiveGrid!**
> *Dein Account ist nun bereit.*

**Weiter zum Login** führt zur Anmeldung.

::: tip Kommt keine E-Mail an?
Sehen Sie im Spam-Ordner nach. Bei den Wegen über Google, Apple und Microsoft entfällt dieser Schritt — dort bestätigt der jeweilige Anbieter die Adresse.
:::

::: warning Auf die Registrierungsseite kann man nicht verlinken
Sie ist Teil eines einmaligen Anmeldevorgangs und lässt sich nicht als eigene Adresse weitergeben. Wer sich registrieren soll, bekommt den Verweis auf **app.apptivegrid.de** und klickt dort **Registrieren**.

Sollen Personen in einen bestimmten Space, ist die [Einladung](/zusammenarbeit/personen-einladen) der bessere Weg: Der Link aus der Einladungs-E-Mail führt durch die Registrierung und danach direkt in den Space.
:::

## Anmelden

Die Anmeldung läuft über eine eigene Seite, nicht innerhalb der Anwendung:

> **Einloggen**
> *Willkommen zurück!*

Entweder über **Mit Google anmelden**, **Mit Apple anmelden** und **Mit Microsoft anmelden** — oder mit **E-Mail** und **Passwort**.

Stimmen die Angaben nicht:

> **Anmeldung fehlgeschlagen**
> *Wir konnten Sie leider nicht anmelden. Bitte überprüfen Sie Ihre E-Mail-Adresse und Ihr Passwort.*

::: tip Immer denselben Weg nehmen
Ein über Google, Apple oder Microsoft angelegtes Konto hat bei ApptiveGrid kein eigenes Passwort. Melden Sie sich später über dieselbe Schaltfläche an, mit der Sie das Konto angelegt haben.
:::

::: tip Kein Konto für Formulare nötig
Wer nur ein [Formular](/formulare/formular-erstellen) ausfüllt oder ein [Portal](/seiten/portal-veroeffentlichen) ansieht, braucht **kein** ApptiveGrid-Konto — es sei denn, der Zugriff wurde ausdrücklich beschränkt.

Ein Konto brauchen Sie erst, um selbst Grids, Formulare, Flows oder Seiten zu bauen.
:::

### Anmeldung mit Microsoft

Bei Geschäfts- und Schulkonten entscheidet die IT der eigenen Organisation, welche fremden Anwendungen sich anmelden dürfen. Ist das eingeschränkt, kann **Mit Microsoft anmelden** mit *Genehmigung erforderlich* abbrechen. Es liegt dann nicht an Ihrem Konto, sondern an einer fehlenden Freigabe in Microsoft Entra.

Die eigene Seite [Anmeldung mit Microsoft](/erste-schritte/anmeldung-mit-microsoft) beschreibt beides: was Sie selbst tun und was Ihre IT-Abteilung freigeben muss. Sie ist zum Weitergeben gedacht.

### Sitzung abgelaufen

> **Sitzung abgelaufen**
> *Ihre Anmeldung ist abgelaufen oder konnte nicht abgeschlossen werden.*

Die Anmeldeseite gehört zu einem einzelnen Anmeldevorgang. Die Meldung erscheint in zwei Fällen:

* Die Seite wurde **direkt aufgerufen**, etwa aus einem Lesezeichen auf die Anmeldeseite selbst.
* Die Seite lag **länger als eine halbe Stunde offen**.

**Erneut anmelden** startet den Vorgang neu.

::: tip Das Lesezeichen gehört auf app.apptivegrid.de
Nicht auf die Anmeldeseite. Ein Lesezeichen auf die Anmeldeseite trägt einen abgelaufenen Vorgang mit sich und führt genau auf diese Meldung.
:::

Scheitert die Anmeldung aus einem anderen Grund, nennt ApptiveGrid dieselbe Empfehlung und verweist auf **support@apptivegrid.de**. Diese Adresse steht auf jeder Seite der Anmeldung unten links.

## Passwort vergessen

Auf der Anmeldeseite führt **Passwort vergessen** weiter:

> **Passwort vergessen**
> *Keine Sorge, wir senden dir ein E-Mail mit weiteren Schritten zu.*

Sie geben Ihre **E-Mail** ein und bestätigen mit **Passwort zurücksetzen**. Danach:

> **Bitte prüfe dein Postfach.**
> *Wir haben dir eine E-Mail gesendet.*

Kommt nichts an, hilft *Du hast keine E-Mail erhalten?* → **Erneut senden**. **Zum Login** führt zurück zur Anmeldung.

Der Link in der E-Mail führt auf:

> **Passwort zurücksetzen**
> *Wähle dein neues Passwort.*

Für das neue Passwort gelten dieselben Grenzen wie beim Anlegen: mindestens 8, höchstens 128 Zeichen.

**Passwort übernehmen** speichert es:

> **Dein Passwort wurde übernommen**
> *Du kannst dich jetzt anmelden.*

::: danger Den Link nicht weiterleiten
Er enthält eine Kennung, mit der das Passwort ohne weitere Prüfung gesetzt werden kann. Wer den Link hat, kommt in Ihr Konto.
:::

::: warning Für passwortgeschützte Links gilt das nicht
Benutzername und Passwort einer geschützten [Ansicht oder Seite](/zusammenarbeit/zugriff-beschraenken#ansichten-und-portale-benutzername-und-passwort) sind keine ApptiveGrid-Konten. Sie lassen sich hier nicht zurücksetzen, sondern nur von der Person neu vergeben, die den Link angelegt hat.
:::

## Beim Start

Nach der Anmeldung begrüßt Sie die Space-Übersicht mit *Willkommen, {Name}*. Haben Sie noch keinen Space, bietet sie den direkten Einstieg an: **Vorlagen ansehen** für eine fertige Lösung oder **Leer starten** für einen eigenen Aufbau.

→ [Die Oberfläche im Überblick](/erste-schritte/oberflaeche) · [In 15 Minuten zur ersten Anwendung](/erste-schritte/schnellstart)

## Angemeldetes Konto prüfen

An geteilten Geräten kann es passieren, dass noch jemand anderes angemeldet ist. Formulare können deshalb vor dem Ausfüllen zeigen, welches Konto gerade angemeldet ist:

> *Du bist angemeldet als {E-Mail}.*
> *Bitte mach nur weiter, wenn das dein eigenes Konto ist.*

Mit **Ja, ich bin {Name} – weiter** bestätigen Sie, mit **Anderes Konto verwenden** wechseln Sie.

::: tip Für Formulare und Flow-Seiten einschaltbar
Bei [Formularen](/formulare/formular-erstellen) heißt die Einstellung *Angemeldeten Personen eine Kontoprüfung zeigen*, bei [Seiten](/seiten/seitenlayout) *Angemeldetes Konto bestätigen*.

Für Anwendungen an Werkstatt-, Empfangs- oder Schulungsrechnern lohnt sich das. So landet jeder Eintrag unter dem richtigen Namen.
:::

## Kontoeinstellungen

Alles, was zu Ihnen persönlich gehört, liegt an einer Stelle. Klicken Sie oben rechts auf Ihr Profilbild und wählen Sie im Kontomenü **Kontoeinstellungen**. Der Bereich hat bis zu drei Reiter:

| Reiter | Inhalt |
|---|---|
| **Profil & API-Schlüssel** | Name, E-Mail-Adresse, Profilbild, API-Zugangsdaten, Konto löschen |
| **Tarif & Abrechnung** | Ihr Tarif, freie Plätze, Verwaltung des Abos |
| **Aktivitäten** | Was in Ihren Spaces geschehen ist, das Neueste zuerst. Diesen Reiter sehen nur Administratoren des Kontos. |

Im selben Menü stellen Sie unter **Sprache** die Oberfläche auf **Deutsch** oder **English** und wählen unter **Darstellung** zwischen **System**, **Hell** und **Dunkel**. Mit **Abmelden** beenden Sie die Sitzung.

Einstellungen für Ihre ganze Organisation erreichen Sie über **Organisationseinstellungen**: → [Marke](/zusammenarbeit/marke), [Organisation](/zusammenarbeit/organisation), [Gruppen](/zusammenarbeit/gruppen).

## Profil

Der Reiter **Profil & API-Schlüssel** zeigt oben Ihr Profil:

| Angabe | |
|---|---|
| **Profilbild** | Ihr Bild, das andere neben Ihrem Namen sehen |
| **Name** | Name, der anderen angezeigt wird |
| **E-Mail** | Ihre Adresse |
| **Tarif** | Ihr aktueller Tarif mit Verweis auf **Tarif & Abrechnung** |

Name und E-Mail-Adresse werden angezeigt:

> *Dein Name und deine E-Mail-Adresse gehören zu deinem Konto und können hier nicht geändert werden.*

Ihr Name erscheint in der Spalte **Erstellt von** und im [Versionsverlauf](/grids/versionsverlauf). So ist für andere Personen im Space nachvollziehbar, wer etwas angelegt oder geändert hat.

### Profilbild

Mit einem Bild erkennen Kolleginnen und Kollegen Sie auf einen Blick, etwa in der Liste der Personen mit Zugriff auf einen Space.

1. Klicken Sie im Profil auf **Bild ändern**. Es öffnet sich der Dialog **Profilbild ändern**.
2. Wählen Sie **Selfie aufnehmen**, um ein Foto mit der Kamera Ihres Geräts zu machen, oder **Datei wählen** für ein vorhandenes Bild.
3. Verschieben Sie das Bild und stellen Sie über **Zoom** den Ausschnitt ein.
4. Bestätigen Sie mit **Speichern**.

> *Mach ein Selfie oder wähle ein Bild. Es wird quadratisch zugeschnitten und als JPEG gespeichert.*

Sie müssen das Bild also nicht vorher zuschneiden oder umwandeln. Ohne Bild zeigt ApptiveGrid Ihre Initialen.

::: tip Wenn die Kamera nicht startet
Blockiert der Browser den Kamerazugriff, erscheint *Der Kamerazugriff ist blockiert. Erlaube ihn in den Browsereinstellungen oder wähle stattdessen eine Datei.* Der Weg über **Datei wählen** steht immer offen.
:::

## Konto-Einstellungen und Space-Einstellungen

::: warning Zwei getrennte Bereiche
| Bereich | Gilt für |
|---|---|
| **Kontoeinstellungen** | Sie persönlich: Profil, API-Zugangsdaten, Tarif und Abrechnung |
| **Space-Einstellungen** | Einen Space: zum Beispiel Freigaben, Webhooks, Links |

Ein Space nutzt immer den Tarif der Person, der er gehört. Tarif und Plätze ändern Sie deshalb in Ihren Kontoeinstellungen.
:::

→ [Space-Einstellungen](/spaces/einstellungen)

## Abrechnung

Der Reiter **Tarif & Abrechnung** zeigt unter **Dein Tarif**:

| Angabe | |
|---|---|
| **Aktueller Tarif** | Der Tarif Ihres Kontos |
| **Verfügbare Bearbeiter-Plätze** | *Plätze für Personen mit Bearbeitungsrechten. Leserechte sind kostenfrei.* |

Die Schaltfläche **Abo verwalten** öffnet die Verwaltung Ihres Abos in einem neuen Tab. Dort ändern Sie Tarif und Plätze.

→ [Sitzplätze](/zusammenarbeit/sitzplaetze)

## API-Zugangsdaten

Mit API-Zugangsdaten greifen andere Anwendungen in Ihrem Namen auf ApptiveGrid zu, etwa ein Skript, das nachts Bestellungen überträgt. Sie finden sie im Reiter **Profil & API-Schlüssel** unter **API-Zugangsdaten**.

1. Klicken Sie auf **Neue Zugangsdaten**.
2. Vergeben Sie einen **Namen** und wählen Sie die **Rolle**: **Leser**, **Bearbeiter** oder **Admin**.
3. Kopieren Sie **Key** und **Secret**.

::: danger Das Secret wird nur einmal angezeigt

> *Dies ist die einzige Anzeige des Secrets. Speichere es an einem sicheren Ort, bevor du diesen Dialog schließt.*

Geben Sie Zugangsdaten nur an Dienste und Anwendungen weiter, denen Sie vertrauen, und wählen Sie die kleinste Rolle, die für die Aufgabe genügt.
:::

Nicht mehr benötigte Zugangsdaten entfernen Sie mit **Widerrufen**. Anwendungen, die sie nutzen, verlieren sofort den Zugriff.

→ [API-Zugangsdaten](/integrationen/api-zugangsdaten)

## Hilfe

**Hilfe und Support** steht im Fuß der Seitenleiste:

| Eintrag | Zweck |
|---|---|
| **Hilfe-Center** | Diese Dokumentation |
| **Was ist neu?** | Neuerungen der letzten Versionen |
| **Feedback senden** | Rückmeldung an das ApptiveGrid-Team: **Fehler melden** oder **Idee teilen** |
| **Support per E-Mail** | Öffnet eine E-Mail an den Support |

Im Dialog **Feedback senden** beschreiben Sie Ihr Anliegen und können eine E-Mail-Adresse für die Antwort angeben. Ihr Browser und die App-Version werden mitgeschickt. Das erspart Rückfragen.

Steht eine neue Version bereit, erscheint der Hinweis *Eine neue Version ist verfügbar. Lade die Seite neu, um die neuesten Updates zu erhalten.* mit der Schaltfläche **Neu laden**.

## Konto löschen

Im Reiter **Profil & API-Schlüssel**, ganz unten: **Account löschen**.

::: danger Endgültig

> *Dein Account und alle Daten werden unwiderruflich gelöscht. Gib DELETE in das Textfeld ein, um fortzufahren.*

Sie müssen zur Bestätigung `DELETE` eintippen, in Großbuchstaben. Es gibt keine Wiederherstellung.

**Vorher prüfen:** Gehören Ihnen Spaces, die andere weiterhin brauchen? Sichern Sie die Daten vorher über einen [CSV-Export](/grids/csv-export) und stimmen Sie sich mit den Beteiligten ab.
:::

## Weiter

* [Was ist ApptiveGrid](/erste-schritte/was-ist-apptivegrid)
* [Die Oberfläche im Überblick](/erste-schritte/oberflaeche)
* [Rollen](/zusammenarbeit/rollen)
