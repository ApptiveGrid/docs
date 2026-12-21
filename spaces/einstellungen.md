---
url: https://docs.apptivegrid.de/spaces/einstellungen.md
description: Name, Key, Icon, Plan, Navigation und weitere Einstellungen eines Space.
---

# Space-Einstellungen

In den Einstellungen eines Space legen Sie fest, wie er heißt, wie seine Seitenleiste aufgebaut ist und wer Zugriff hat. Außerdem sehen Sie dort, in welchem Plan der Space läuft und wie viele Plätze frei sind. Alles, was den Space als Ganzes betrifft, liegt damit an einer Stelle.

Sie erreichen die Einstellungen auf zwei Wegen:

* in der Seitenleiste eines Space ganz unten über **Space-Einstellungen**
* auf der Übersichtsseite des Space über **Einstellungen**

Die Seite trägt den Titel **Einstellungen** und gliedert sich in Reiter:

| Reiter | Inhalt |
|---|---|
| **Allgemein** | Name, Key, Icon, Plan, Navigation, Space löschen |
| **Freigaben** | Wer Zugriff auf den Space hat, und offene Einladungen |
| **Zentrale Werte** | Werte, die Sie an mehreren Stellen des Space verwenden |
| **Webhooks** | Aufrufe an andere Systeme, wenn in einem Grid etwas passiert |
| **Geplante Änderungen** | Änderungen an Zeilen, die zu einem späteren Zeitpunkt gespeichert werden |
| **Links** | Alle externen Links des Space |

Welche Reiter Sie sehen, richtet sich nach Ihrer Rolle im Space. → [Wer was ändern darf](#wer-was-andern-darf)

::: tip Nicht mit den Kontoeinstellungen verwechseln
Die Space-Einstellungen gelten für *einen Space*. Die **Kontoeinstellungen** gelten für *Sie persönlich*. Dort liegen **Profil & API-Schlüssel** und **Tarif & Abrechnung**.

Ein Space läuft immer im Plan seines Eigentümers. Der Plan wird deshalb im Konto des Eigentümers geändert, nicht im Space.
:::

## Allgemein

Der Reiter **Allgemein** ist in Abschnitte gegliedert. Änderungen an Name, Key und Navigation werden gespeichert, sobald Sie das Feld verlassen oder die Eingabetaste drücken.

### Name, Key und Icon

| Angabe | Bedeutung |
|---|---|
| **Name** | Der Name des Space, wie er in der Übersicht und in der Seitenleiste steht |
| **Key** | Ein lesbarer Name für den Space, siehe unten |
| **Icon** | Das Symbol des Space. **Icon wählen** öffnet die Auswahl |

Der Name eines Space ist unter Ihren Spaces eindeutig. Ist er schon vergeben, meldet die Anwendung: *Einen Space mit diesem Namen gibt es schon.*

Zum Key sagt die Anwendung:

> *Der Key ist ein lesbarer Name für diesen Space. Damit verbindest du ihn mit einer App.*

Für die tägliche Arbeit im Space brauchen Sie den Key nicht. Lassen Sie das Feld leer, hat der Space keinen Key.

→ [Symbol, Farbe und Kategorie](/spaces/symbol-und-farbe)

![Die Space-Einstellungen im Reiter Allgemein mit Name, Key und Icon](/screenshots/de/spaces/einstellungen/space-einstellungen.webp)

### Tarif

Der Abschnitt heißt in der Anwendung **Plan**. Er zeigt, wem der Space gehört und in welchem Plan er läuft:

| Angabe | Bedeutung |
|---|---|
| **Eigentümer** | Name und E-Mail-Adresse der Person, der der Space gehört, dazu ihre **Benutzer-ID** zum Kopieren |
| **Aktueller Plan** | Der Plan, in dem der Space läuft. In einem geteilten Space heißt die Angabe **Plan des Eigentümers** |
| **Erstellt am …** | Wann der Space angelegt wurde |

Was Sie dort ändern können, hängt davon ab, ob der Space Ihnen gehört.

**Ihr eigener Space.** Die Anwendung schreibt: *Dieser Space läuft in deinem Plan. Den Plan und die Plätze änderst du unter Tarif & Abrechnung.* Darunter stehen zwei Schaltflächen:

| Schaltfläche | Funktion |
|---|---|
| **Plan und Plätze anpassen** | Öffnet die Verwaltung Ihres Abonnements in einem neuen Tab |
| **Tarif & Abrechnung** | Führt zur Tarifübersicht Ihres Kontos |

**Ein mit Ihnen geteilter Space.** Hier sehen Sie die Angaben, die Schaltflächen entfallen. Die Anwendung erklärt den Grund:

> *Ein Space läuft immer im Plan seines Eigentümers. Nur der Eigentümer kann den Plan und die Plätze dieses Space ändern. Dein eigener Plan gilt hier nicht.*

Kennt die Anwendung den Namen des Eigentümers, nennt sie ihn in diesem Hinweis. Brauchen Sie in einem geteilten Space mehr Plätze oder einen anderen Plan, wenden Sie sich an den Eigentümer.

### Sitzplätze

Im Abschnitt **Plan** steht auch die Angabe **Verfügbare Plätze**. Sie zeigt, wie viele Plätze noch frei sind:

> *Plätze für Personen mit Bearbeitungsrechten. Leserechte sind kostenfrei.*

Die Zahl der Plätze ändert der Eigentümer über **Plan und Plätze anpassen**.

→ [Sitzplätze](/zusammenarbeit/sitzplaetze)

### Navigation

Hier bestimmen Sie, wie viele Grids die Seitenleiste zeigt und ob Grids oder Seiten oben stehen:

| Einstellung | Bedeutung |
|---|---|
| **Grids in der Seitenleiste** | Anzahl der Grids, die sichtbar sind, bevor der Rest eingeklappt wird |
| **Reihenfolge** | **Grids vor Seiten** oder **Seiten vor Grids** |

→ [Navigation einrichten](/spaces/navigation)

### Gefahrenzone

Über **Space löschen** entfernen Sie den Space endgültig. Die Anwendung fragt vorher nach und weist auf die Folgen hin:

> *Wenn du den Space löschst, verschwinden alle Grids, Ansichten, Formulare und Einträge. Das lässt sich nicht rückgängig machen.*

Der Abschnitt erscheint nur, wenn Sie den Space löschen dürfen.

→ [Space löschen](/spaces/space-loeschen)

## Freigaben

Der Reiter zeigt, *wer Zugriff auf diesen Space hat, und offene Einladungen*. Hier teilen Sie den Space mit weiteren Personen und legen deren Rolle fest: Leser, Bearbeiter oder Admin.

Denselben Reiter öffnet die Schaltfläche **Space teilen** unten in der Seitenleiste.

→ [Personen einladen](/zusammenarbeit/personen-einladen)

## Zentrale Werte

Manche Angaben brauchen Sie an mehreren Stellen eines Space, zum Beispiel eine Absenderadresse oder einen Steuersatz. Als zentralen Wert pflegen Sie eine solche Angabe an einer einzigen Stelle:

> *Speichere Informationen, die du an mehreren Stellen in diesem Space verwenden möchtest. Wenn du einen Wert hier änderst, wird er automatisch überall dort übernommen, wo er verwendet wird.*

Über **Wert hinzufügen** legen Sie einen neuen Wert an. Bestehende Werte ändern Sie im Reiter **Werte** und bestätigen mit **Werte speichern**.

::: tip Tarifabhängig
Das Anlegen neuer Werte hängt vom Tarif ab. Die Anwendung weist darauf hin: *Zentrale Werte anlegen gehört zum Pro-Tarif. Vorhandene Werte kannst du weiter bearbeiten.*
:::

→ [Zentrale Werte in Ausdrücken verwenden](/apptivescript/werte-referenzieren#zentrale-werte-des-space)

## Webhooks

> *Ein Webhook ruft eine URL auf, wenn in einem Grid dieses Space etwas passiert.*

Damit informieren Sie ein anderes System, sobald Einträge eines Grids hinzugefügt, geändert oder gelöscht werden. Über **Webhook hinzufügen** legen Sie einen neuen Webhook an.

→ [Webhooks](/integrationen/webhooks)

## Links

Der Reiter sammelt die externen Links des gesamten Space:

> *Alle externen Links dieses Space: Formulare, Seiten, Ansichten und Flows.*

::: tip Die Seite für den Überblick
Hier sehen Sie gesammelt, welche Zugänge eines Space nach außen offen sind. Sehen Sie die Liste regelmäßig durch, besonders nach abgeschlossenen Projekten, beendeten Kampagnen und Personalwechseln.
:::

→ [Externe Links im Überblick](/zusammenarbeit/externe-links)

## Geplante Änderungen

Manche Änderungen sollen erst später gelten: ein neuer Preis ab Monatsbeginn, ein Status ab Montag. Solche Änderungen planen Sie am Eintrag vor, und ApptiveGrid speichert sie zum gewählten Zeitpunkt. Der Reiter zeigt alle geplanten Änderungen des Space an einer Stelle:

> *Änderungen an Zeilen, die zu einem festgelegten Zeitpunkt automatisch gespeichert werden.*

Über **Grid öffnen** gelangen Sie zum betroffenen Grid, mit **Zurücknehmen** verwerfen Sie eine geplante Änderung. Ist nichts geplant, erklärt der Reiter den Weg: *Um eine Änderung zu planen, bearbeite eine Zeile und wähle im Menü neben „Speichern“ „Änderung planen…“.*

::: tip Tarifabhängig
*Geplante Änderungen gehören zum Pro-Plan. Wechsle auf Pro, um Änderungen zu einem späteren Zeitpunkt zu speichern.*
:::

→ [Änderung planen](/grids/eintraege#anderung-planen)

## Wer was ändern darf

Die Anwendung zeigt nur, was Ihre Rolle erlaubt. Reiter und Schaltflächen, die Sie nicht nutzen dürfen, erscheinen nicht.

| Rolle | Space-Einstellungen |
|---|---|
| **Eigentümer** | Alle Einstellungen, dazu Plan und Plätze |
| **Admin** | Einstellungen des Space. Plan und Plätze ändert nur der Eigentümer |
| **Leser** | Die Einstellungen werden nicht angeboten |

Die Anwendung fasst die Rollen so zusammen: *Leser sieht alles, Bearbeiter bearbeitet Zeilen, Admin ändert auch Struktur und Einstellungen.*

Fehlt Ihnen ein Reiter oder eine Schaltfläche, prüfen Sie zuerst Ihre Rolle. → [Ich sehe eine Schaltfläche nicht](/fehlerbehebung/fehlende-schaltflaechen)

## Weiter

* [Navigation einrichten](/spaces/navigation)
* [Sitzplätze](/zusammenarbeit/sitzplaetze)
* [Space löschen](/spaces/space-loeschen)
