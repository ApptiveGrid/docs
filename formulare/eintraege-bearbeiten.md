---
url: https://docs.apptivegrid.de/formulare/eintraege-bearbeiten.md
description: >-
  Bestehende Einträge über ein Formular ändern lassen, ohne Zugriff auf den
  Space.
---

# Einträge per Formular bearbeiten

Formulare legen nicht nur neue Einträge an. Mit einem **Bearbeitungslink** öffnet ein Formular einen **bestehenden** Eintrag, damit jemand ihn ergänzt oder korrigiert. Die Person braucht dafür keinen Zugriff auf den Space: Sie sieht genau das Formular und genau diesen einen Eintrag.

## Wofür das gut ist

| Anwendung | Ablauf |
|---|---|
| **Korrektur anfordern** | Sie schicken einen Link, die Person berichtigt ihre Angaben |
| **Zu- oder Absage einholen** | Der Eintrag existiert, nur der Status fehlt |
| **Unterlagen nachreichen** | Ein Dateifeld wird ergänzt |
| **Daten bestätigen lassen** | Jährliche Prüfung von Stammdaten |
| **Rückmeldung aus einem Flow** | Ein [Flow](/flows/aktionen) verschickt den Link automatisch |

::: tip Ein Eintrag, ein Vorgang
Die Änderung landet im vorhandenen Eintrag, es entsteht kein zweiter. So bleibt jeder Vorgang an einer Stelle, auch wenn die Person ihre Angaben mehrfach nachbessert.
:::

## Einen Eintrag zur Bearbeitung teilen

1. Öffnen Sie das Menü des Eintrags und wählen Sie **Eintrag teilen**.
2. Wählen Sie unter **Neuer Bearbeitungslink** das **Formular**, über das der Eintrag bearbeitet werden soll.
3. Geben Sie dem Link einen **Namen**, etwa `Daten aktualisieren`, und klicken Sie auf **Bearbeitungslink erstellen**.

Der Dialog erklärt, was ein solcher Link bewirkt:

> **Eintrag teilen**
> *Ein Bearbeitungslink öffnet ein Formular mit den Werten dieses Eintrags. Wer es absendet, ändert den Eintrag.*

Unter **Bearbeitungslinks** steht danach der neue Link mit dem Namen seines Formulars und der Adresse für diesen Eintrag. Zu jedem Link stehen diese Aktionen bereit:

| Aktion | Wirkung |
|---|---|
| **Adresse kopieren** | die Adresse dieses Eintrags in die Zwischenablage legen |
| **Öffnen** | das Formular mit den Werten des Eintrags öffnen |
| **QR-Code** | die Adresse als Code zum Scannen anzeigen und herunterladen |
| **Zugriff** | festlegen, wer den Link öffnen darf |

::: tip Ein Bearbeitungslink für alle Einträge
Einen Bearbeitungslink legen Sie einmal je Formular an. Danach erhält jeder Eintrag des Grids über **Eintrag teilen** seine eigene Adresse. Die Anwendung beschreibt das so: *Bearbeitungslinks bekommen ihre Adresse pro Eintrag: Öffne einen Eintrag im Grid und wähle „Eintrag teilen“.*

Bearbeitungslinks lassen sich auch am Formular anlegen: über **Teilen** → **Bearbeitungslink erstellen**. → [Formular teilen](/formulare/formular-teilen)
:::

::: warning Ein Formular ist Voraussetzung
Hat das Grid kein Formular, erscheint: *Dieses Grid hat noch kein Formular. Erstelle zuerst ein Formular, dann kannst du Einträge darüber teilen.*

Legen Sie zuerst ein [Formular](/formulare/formular-erstellen) an, am besten eines, das genau die Felder enthält, die geändert werden dürfen.
:::

**Eintrag teilen** sehen Sie, wenn Ihre Rolle im Space das Teilen von Einträgen erlaubt. Wie viele Bearbeitungslinks möglich sind, hängt vom Tarif ab.

## Aus einem Flow heraus

Der Flow-Schritt **Vorausgefüllter Formularlink** erzeugt die Adresse eines Eintrags automatisch: Er *erstellt einen Formularlink, vorausgefüllt mit einem Eintrag*.

Damit bauen Sie Rückmeldeschleifen ohne Handarbeit:

```
Auslöser: Eintrag geändert        (Status = „Prüfung nötig“)
   ↓
Vorausgefüllter Formularlink      → erzeugt den Bearbeitungslink
   ↓
E-Mail senden                     → verschickt ihn an die Person
```

Sendet die Person das Formular ab, greift der Auslöser **Eintrag per Formular geändert**. Damit kann ein weiterer Flow die Rückmeldung verarbeiten.

→ [Trigger](/flows/trigger) · [Aktionen](/flows/aktionen)

## Formular für die Bearbeitung vorbereiten

Ein Bearbeitungsformular ist oft schlanker als ein Erfassungsformular. Legen Sie dafür ein eigenes Formular an und zeigen Sie nur, was geändert werden darf:

| Ziel | Einstellung am Feld |
|---|---|
| Feld nur anzeigen, nicht ändern | **Nur lesen** |
| Feld gar nicht zeigen | **Versteckt**, oder das Feld aus dem Formular entfernen |
| Vorhandene Dateien schützen | **Anhänge nur hinzufügen** |

Zu **Anhänge nur hinzufügen** erklärt die Anwendung: *Dateien, die beim Öffnen des Formulars schon im Feld sind (Bearbeitungslink, Standardwert), lassen sich nicht entfernen; neue können weiter hinzugefügt werden.*

**Nur lesen** und **Versteckt** sind tarifabhängig. Die Hinweise in der Anwendung: *Schreibgeschützte Felder gibt es ab dem Plus-Tarif.* und *Versteckte Felder gibt es ab dem Plus-Tarif.*

→ [Felder konfigurieren](/formulare/felder-konfigurieren)

## Sicherheit

::: warning Der Link öffnet genau diesen Eintrag
Wer die Adresse öffnen darf, sieht die Werte des Eintrags, die das Formular zeigt, und kann sie ändern. Ein neuer Bearbeitungslink steht auf **Alle**: *Jeder, der den Link hat, kann ihn öffnen.*

Behandeln Sie die Adresse entsprechend:

* Verschicken Sie sie nur an die betroffene Person.
* Legen Sie über **Zugriff** fest, wer den Link öffnen darf, wenn der Eintrag vertraulich ist.
* Löschen Sie den Link, sobald er nicht mehr gebraucht wird.
  :::

**Zugriff** öffnet den Dialog **Wer darf diesen Link öffnen?** mit den Optionen **Alle**, **Nur angemeldete Nutzer**, **Nur Mitglieder dieses Spaces** und **Benutzername und Passwort**. → [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

Der Kreis lässt sich außerdem auf Gruppen Ihrer Organisation eingrenzen. → [Links auf Gruppen beschränken](/zusammenarbeit/gruppen#links-auf-gruppen-beschranken)

::: tip Kontoprüfung bei vertraulichen Vorgängen
Mit der Formular-Einstellung **Angemeldeten Personen eine Kontoprüfung zeigen** sehen angemeldete Ausfüllende, mit welchem Konto sie arbeiten: *Wer beim Öffnen eines öffentlichen Links angemeldet ist, sieht, um welches Konto es sich handelt, und kann es bestätigen oder vor dem Ausfüllen zu einem anderen wechseln.* An gemeinsam genutzten Geräten sorgt das dafür, dass jede Person unter dem eigenen Namen bestätigt.
:::

## Link entfernen

Einen Bearbeitungslink löschen Sie am Formular über **Teilen** → **Link löschen** oder in den Space-Einstellungen unter **Links**. → [Externe Links im Überblick](/zusammenarbeit/externe-links)

Ein Bearbeitungslink gilt für alle Einträge, deren Adressen über ihn erzeugt wurden. Löschen Sie ihn deshalb erst, wenn keine dieser Adressen mehr gebraucht wird.

::: tip Übersicht behalten
Geben Sie Bearbeitungslinks sprechende Namen, etwa nach ihrem Zweck. So erkennen Sie in den Space-Einstellungen unter **Links** auf einen Blick, welcher Link wozu gehört.
:::

## Weiter

* [Formular teilen](/formulare/formular-teilen)
* [Vorausgefüllte Links](/formulare/vorausgefuellte-links)
* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
