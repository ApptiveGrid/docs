---
url: https://docs.apptivegrid.de/apptiveteams/tabs.md
description: Die untere Navigationsleiste der App über das Grid „tabs" zusammenstellen.
---

# Tabs einrichten

Jede Zeile im Grid mit dem Key `tabs` wird zu einem **Tab** in der unteren Navigationsleiste der App.

## Die Felder

| Feld-Key | Feldtyp | Pflicht | Beschreibung |
|---|---|---|---|
| `title` | Text | ja | Beschriftung des Tabs |
| `icon` | Anhang (SVG) | ja | Icon des Tabs |
| `type` | Text / Einzelauswahl | ja | `TilesGrid`, `CardList`, `WebView`, `TimeTracking`, `AddressBook` oder `Documents` |
| `gridUri` | Interne Verknüpfung | bei `TilesGrid`, `CardList`, `AddressBook` und `Documents` | Verweis auf das Grid mit den Inhalten |
| `uri` | Weblink | bei `WebView`, `TimeTracking`, `AddressBook` und `Documents` | Adresse, die im Tab angezeigt wird, bzw. Link einer geteilten Ansicht |
| `formUri` | Weblink | bei `TimeTracking` | Link des Formulars, das Zeiteinträge anlegt |

::: tip Einzelauswahl statt Freitext für `type`
Legen Sie `type` als **Einzelauswahl** mit genau diesen Werten an. Das verhindert Tippfehler — ein Tab mit dem Wert `Tilesgrid` statt `TilesGrid` wird stillschweigend übersprungen.
:::

## Die Tab-Typen

| Typ | Zeigt | Braucht |
|---|---|---|
| **`TilesGrid`** | ein Raster aus Kacheln | `gridUri` |
| **`CardList`** | eine Liste aus Karten | `gridUri` |
| **`WebView`** | eine eingebettete Webseite | `uri` |
| **`TimeTracking`** | die Zeiterfassung mit Kommen, Pause und Gehen | `uri` oder `gridUri`, dazu `formUri` |
| **`AddressBook`** | ein Firmen-Adressbuch mit Suche und Abteilungsfilter | `gridUri` oder `uri` |
| **`Documents`** | Dokumente mit Suche, Kategorien und Kenntnisnahme | `gridUri` oder `uri` |

`TilesGrid` und `CardList` beziehen ihre Inhalte aus einem verknüpften Grid — je eine Zeile pro Kachel bzw. Karte.

→ [Kacheln und Karten](/apptiveteams/kacheln-und-karten)

### WebView-Tab

Ein Tab vom Typ `WebView` bettet eine Webseite direkt in die App ein. Statt einer Grid-Verknüpfung tragen Sie im Feld `uri` die gewünschte Adresse ein — etwa Ihr Intranet, einen Schichtplan oder ein externes Portal.

::: warning Nicht jede Seite lässt sich einbetten
Manche Websites verbieten die Anzeige in eingebetteten Ansichten. Der Tab bleibt dann leer. Prüfen Sie jede Adresse in der App, bevor Sie den Tab an die Belegschaft ausrollen.
:::

### Zeiterfassungs-Tab

Ein Tab vom Typ `TimeTracking` zeigt die Zeiterfassung. Die Zeiten liegen in einem Grid, auf das die Belegschaft keinen Zugriff braucht: `uri` ist der Link einer geteilten, auf die angemeldete Person gefilterten Ansicht, `formUri` der Link des Formulars, das Einträge anlegt. Die Einrichtung mit Grid, Formular, Ansicht und Flow steht auf einer eigenen Seite.

→ [Zeiterfassung einrichten](/apptiveteams/zeiterfassung)

### Adressbuch-Tab

Ein Tab vom Typ `AddressBook` zeigt Kontakte aus einem Grid als Firmen-Adressbuch, mit Offline-Kopie auf dem Gerät. Die Quelle steht in `gridUri` oder, für ein Grid außerhalb des Team Space, als geteilter Ansichts-Link in `uri`.

→ [Adressbuch einrichten](/apptiveteams/adressbuch)

### Dokumente-Tab

Ein Tab vom Typ `Documents` zeigt Dokumente aus einem Grid – mit Suche, Kategorien, Fristen und Kenntnisnahme. Ein Tab zeigt eine Quelle; für „Meine Dokumente“ und „Unternehmen“ legen Sie zwei Zeilen an. Die Quelle steht in `gridUri` oder als geteilter Ansichts-Link in `uri`.

→ [Dokumente einrichten](/apptiveteams/dokumente)

## Icons

Tab-Icons müssen **SVG-Dateien** sein. Die App färbt sie in Ihrer Primärfarbe ein — verwenden Sie deshalb **einfarbige** SVGs ohne eigene Farbflächen.

## Die Navigationsleiste erscheint erst ab zwei Tabs

::: warning Ein einzelner Tab bekommt keine Leiste
Die untere Navigationsleiste wird erst ab **zwei gültigen Tabs** angezeigt. Bei genau einem Tab füllt dessen Inhalt den Bildschirm — das ist beabsichtigt und kein Fehler.
:::

## Zeilen mit Lücken werden übersprungen

Fehlt einer Zeile ein Pflichtfeld, überspringt die App sie — ohne Meldung.

::: tip Tab vorübergehend ausblenden
Das lässt sich nutzen: Leeren Sie den Titel einer Zeile, verschwindet der Tab aus der App, ohne dass Sie die Zeile und ihre Konfiguration löschen müssen. Zum Wiedereinblenden tragen Sie den Titel erneut ein.

Sauberer ist der Weg über eine gefilterte Ansicht als `tabs`-Grid — dort steuern Sie die Sichtbarkeit über ein eigenes Häkchenfeld, ohne Daten zu leeren.
:::

## Weiter

* [Kacheln und Karten](/apptiveteams/kacheln-und-karten)
* [Team Space einrichten](/apptiveteams/team-space)
* [Tipps und Fehlerbehebung](/apptiveteams/fehlerbehebung)
