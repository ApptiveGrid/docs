---
url: https://docs.apptivegrid.de/formulare/erfolgsseite.md
description: Festlegen, was nach dem Absenden eines Formulars passiert.
---

# Erfolgsseite und Weiterleitung

Nach dem Absenden möchten Ausfüllende wissen, dass alles angekommen ist und wie es weitergeht. Der Abschnitt **Nach dem Absenden** im Reiter **Einstellungen** des Formular-Editors bestimmt, was sie dann sehen: eine Bestätigung, die Möglichkeit für eine weitere Antwort oder eine Weiterleitung auf Ihre Website.

## Bestätigungstext

| Einstellung | Voreinstellung |
|---|---|
| **Erfolgstitel** | *Vielen Dank!* |
| **Erfolgsmeldung** | *Deine Antwort ist bei uns angekommen.* |

::: tip Sagen Sie, wie es weitergeht
Die Voreinstellung bestätigt den Eingang. Noch hilfreicher ist, was als Nächstes passiert: „Wir melden uns innerhalb von zwei Werktagen.“ oder „Sie erhalten gleich eine Bestätigung per E-Mail.“

Das beantwortet viele Rückfragen im Voraus, besonders wenn ein [Flow](/flows/was-ist-ein-flow) im Hintergrund eine Bestätigungsmail verschickt.
:::

![Die Bestätigung nach dem Absenden mit eigenem Titel und eigener Meldung](/screenshots/de/formulare/erfolgsseite/erfolgsseite.webp)

## Aktion nach dem Absenden

Unter **Danach** wählen Sie, wie es nach der Bestätigung weitergeht:

| Auswahl | Verhalten |
|---|---|
| **Weitere Antwort anbieten** | Das Formular lässt sich noch einmal ausfüllen |
| **Auf eine Website weiterleiten** | Weiterleitung auf eine angegebene **Website** |
| **Nichts** | Es bleibt bei der Erfolgsmeldung |

### Erneut ausfüllen

**Weitere Antwort anbieten** passt, wenn dieselbe Person mehrere Eingaben hintereinander macht: Inventuren, Erfassung mehrerer Positionen, Anmeldung mehrerer Personen.

Der Button dafür heißt für Ausfüllende voreingestellt *Weitere Antwort senden*. Einen eigenen Text tragen Sie unter **Button-Beschriftung** ein.

### Auf Webseite weiterleiten

**Auf eine Website weiterleiten** führt auf eine Adresse Ihrer Wahl, etwa auf Ihre Website, eine Dankesseite oder eine Terminbuchung. Die Adresse tragen Sie im Feld **Website** ein.

Der Button dafür heißt voreingestellt *Weiter*. Auch ihn benennen Sie über **Button-Beschriftung** um.

::: tip Tarifabhängig
Der Hinweis der Anwendung: *Die Weiterleitung nach dem Absenden gibt es ab dem Plus-Tarif.*
:::

## Auslösen durch

Bei *Weitere Antwort anbieten* und *Auf eine Website weiterleiten* bestimmen Sie zusätzlich den **Auslöser**:

| Auswahl | Verhalten |
|---|---|
| **Button** | Die Person entscheidet selbst und klickt auf den Button unter der Erfolgsmeldung |
| **Automatisch** | Es geht von selbst weiter, nach der eingestellten **Verzögerung (Sekunden)** |

Mit einer Verzögerung bleibt die Erfolgsmeldung so lange stehen. Bei einer Weiterleitung steht darunter *Du wirst in … Sekunden weitergeleitet…*.

::: tip Der Bestätigung einen Moment geben
Ohne Verzögerung geht es sofort weiter, und die Erfolgsmeldung ist kaum zu sehen. Ein paar Sekunden reichen, damit die Bestätigung gelesen wird. Die Weiterleitung erfolgt trotzdem automatisch.
:::

::: tip Button-Text sagt, wohin es geht
Beim Auslöser *Button* lässt sich die Beschriftung frei wählen. „Zur Terminbuchung“ ist hilfreicher als „Weiter“, weil die Person weiß, was sie erwartet.
:::

## Produkthinweis

**„Made in ApptiveGrid“ ausblenden** entfernt das ApptiveGrid-Logo unter dem öffentlichen Formular. Tarifabhängig. Der Hinweis der Anwendung: *Das ApptiveGrid-Logo auszublenden ist ab dem Plus-Plan möglich.*

## Zusammenspiel mit anderen Einstellungen

| Einstellung | Wechselwirkung |
|---|---|
| **Absende-Button** | Eigene Beschriftung für den Absende-Button, im selben Abschnitt |
| **Absende-Button ausblenden** | *Für Formulare, die eine einbettende Seite absendet.* |
| **Automatisch absenden** | Sind alle Werte vorhanden, wird das Formular beim Öffnen gesendet und die Erfolgsseite erscheint direkt. Wählen Sie hier den Auslöser *Automatisch*, schaltet die Anwendung *Automatisch absenden* aus. |
| [Für später speichern](/formulare/speichern-und-fortsetzen) | Gesendet wird erst beim Absenden. Erst dann erscheint die Erfolgsseite. |
| [Mehrsprachigkeit](/formulare/mehrsprachig) | Titel, Nachricht und Button-Texte nach dem Absenden sind übersetzbar |

## Was Ausfüllende sonst noch sehen

| Element | Text |
|---|---|
| Absenden | *Absenden* |
| Während des Sendens | *Wird gesendet…* |
| Wenn das Senden nicht klappt | *Deine Antwort konnte nicht gesendet werden* mit dem Button *Zurück zum Formular* |

## Weiter

* [Formular erstellen](/formulare/formular-erstellen)
* [Speichern und später fortsetzen](/formulare/speichern-und-fortsetzen)
* [Gestaltung](/formulare/gestaltung)
