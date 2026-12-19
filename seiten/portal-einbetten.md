---
url: https://docs.apptivegrid.de/seiten/portal-einbetten.md
description: >-
  Eine geteilte Seite in die eigene Website einbinden, im Seitenfluss oder als
  Fenster.
---

# Portal einbetten

Eine geteilte Seite lässt sich in Ihre eigene Website einbinden. Ihre Besucher bleiben dabei auf Ihrer Website: Die Auftragsübersicht erscheint im Kundenbereich, das Rückmeldeformular öffnet sich über einen Button in der Ecke.

**Voraussetzung:** ein Link auf die Seite. → [Portal veröffentlichen](/seiten/portal-veroeffentlichen)

## Einbettungscode erzeugen

1. Öffnen Sie die Seite und klicken Sie auf **Teilen**.
2. Wählen Sie am gewünschten Link **Einbetten**. Der Dialog erklärt: *Füge diesen Code in eine Website ein, um die Seite dort anzuzeigen.*
3. Wählen Sie die **Einbindungsart** und passen Sie die Einstellungen an.
4. Übernehmen Sie den **Einbettungscode** mit **Code kopieren** und fügen Sie ihn in Ihre Website ein.

## Einbindungsart

| Art | Verhalten |
|---|---|
| **Inline (in der Seite)** | Die Seite sitzt fest im Seitenfluss, wie ein Bild oder ein Video |
| **Fenster (unten links)** | Ein Button in der Ecke öffnet die Seite in einem kleinen Fenster |
| **Fenster (unten rechts)** | dasselbe, rechts angeordnet |

### Inline

Für Inhalte, die zu Ihrer Website gehören: eine Übersicht im Kundenbereich, eine Anmeldung auf der Veranstaltungsseite, eine Preisliste.

| Einstellung | Wirkung |
|---|---|
| **Höhe (px)** | Höhe des Rahmens |
| **Höhe an die Seite anpassen** | *Fügt ein kleines Skript hinzu, das den Rahmen an den Seiteninhalt anpasst.* |

::: tip Höhe an die Seite anpassen
Mit diesem Schalter wächst der Rahmen mit dem Inhalt, etwa bei Tabs, Schritten oder längeren Listen. Ihre Besucher scrollen dann nur Ihre Website und nicht zusätzlich den Rahmen. Das ist besonders auf dem Smartphone angenehm.
:::

### Fenster

Für alles, was jederzeit erreichbar sein soll, ohne die Website zu bestimmen: Rückmeldungen, Support-Anfragen, Störungsmeldungen. Die Anwendung beschreibt es so:

> *Die Webseite zeigt in der Ecke einen runden Button, der die Seite in einem kleinen Fenster dieser Größe öffnet.*

| Einstellung | Wirkung |
|---|---|
| **Button-Text** | Beschriftung des Buttons, vorbelegt mit *Feedback* |
| **Button-Farbe** | Farbe des Buttons |
| **Breite (px)** / **Höhe (px)** | Größe des Fensters |

Der Dialog zeigt den Button gleich so, wie er auf Ihrer Website erscheint.

::: tip Position nach Layout wählen
Unten rechts ist der übliche Platz für Hilfe- und Chat-Elemente. Wählen Sie **Fenster (unten links)**, wenn rechts bereits ein anderes Element sitzt, etwa ein Chat oder ein Nach-oben-Button.
:::

## Was Sie auf Ihrer Website beachten sollten

* **Gestaltung:** Die eingebettete Seite behält ihr eigenes Aussehen. Sie gestalten sie in ApptiveGrid über das [Seitenlayout](/seiten/seitenlayout), unabhängig von den Stilen Ihrer Website.
* **Zugriff:** Für die eingebettete Seite gilt der Zugriff des Links. Für Inhalte, die alle Besucher Ihrer Website sehen sollen, eignet sich ein Link mit dem Zugriff **Alle**. → [Zugriff beschränken](/seiten/portal-veroeffentlichen#zugriff-beschranken)
* **Eigener Link für die Website:** Legen Sie für die Einbettung einen eigenen, benannten Link an, etwa `Website`. So bleibt die Einbettung bestehen, wenn Sie andere Links der Seite löschen.

::: warning Datenschutzhinweis prüfen
Beim Einbetten werden Inhalte von ApptiveGrid in Ihre Website geladen, und Besucher geben dort unter Umständen personenbezogene Daten ein. Prüfen Sie, ob Ihre Datenschutzerklärung das abdeckt, besonders bei einem Fenster, das auf jeder Seite Ihrer Website erscheint.
:::

## Wenn die Einbettung nicht wie erwartet aussieht

| Beobachtung | Lösung |
|---|---|
| Statt des Inhalts erscheint **Diese Seite ist nicht verfügbar** | Der Link wurde gelöscht. Legen Sie einen neuen Link an und tauschen Sie den Code aus |
| Besucher werden nach einer Anmeldung oder nach Zugangsdaten gefragt | Der Link ist beschränkt. Prüfen Sie den **Zugriff** des Links |
| Im Rahmen erscheint ein eigener Scrollbalken | Schalten Sie **Höhe an die Seite anpassen** ein oder vergrößern Sie **Höhe (px)** |
| Eine eingebettete Ansicht zeigt mehr als gewünscht | Filtern Sie die Ansicht und blenden Sie Felder aus → [Ansichten und Auswertungen einbetten](/seiten/auswertungen) |

## Formular oder Ansicht statt Seite einbetten

Auch Formulare und Ansichten lassen sich direkt einbetten. Für reine Datenerfassung oder eine einzelne Liste ist das der kürzere Weg.

→ [Formular teilen](/formulare/formular-teilen#auf-der-eigenen-website-einbinden) · [Ansicht teilen](/ansichten/ansicht-teilen#ansicht-in-eine-website-einbetten)

## Weiter

* [Portal veröffentlichen](/seiten/portal-veroeffentlichen)
* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
* [Seitenlayout](/seiten/seitenlayout)
