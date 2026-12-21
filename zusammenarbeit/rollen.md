---
url: https://docs.apptivegrid.de/zusammenarbeit/rollen.md
description: Die vier Rollen in einem ApptiveGrid-Space und was sie erlauben.
---

# Rollen

Mit Rollen geben Sie jeder Person genau so viel Spielraum, wie sie für ihre Arbeit braucht: Die Geschäftsführung liest mit, das Team pflegt die Einträge, und wer den Space aufbaut, gestaltet auch seine Struktur. Jede Person in einem Space hat genau eine **Rolle**.

Beim [Teilen eines Space](/zusammenarbeit/personen-einladen) wählen Sie die Rolle aus. Die Anwendung fasst die Auswahl so zusammen:

> *Leser sieht alles, Bearbeiter bearbeitet Zeilen, Admin ändert auch Struktur und Einstellungen.*

## Die vier Rollen

| Rolle | Wofür |
|---|---|
| **Eigentümer** | die Person, der der Space gehört. In ihrem Plan läuft der Space |
| **Admin** | bearbeitet Inhalte, ändert die Struktur und verwaltet die Einstellungen des Space |
| **Bearbeiter** | bearbeitet Einträge, legt aber keine Felder, Grids, Ansichten, Flows oder Links an |
| **Leser** | sieht die Inhalte, ohne sie zu ändern |

*Leser*, *Bearbeiter* und *Admin* vergeben Sie beim Teilen. *Eigentümer* ist die Person, in deren Konto der Space liegt.

::: tip Admin im Space, Admin bei den API-Zugangsdaten
Auch bei den [API-Zugangsdaten](/integrationen/api-zugangsdaten) gibt es eine Stufe *Admin*. Das sind zwei getrennte Dinge: Rollen gelten für Personen in einem Space, API-Zugangsdaten für den technischen Zugriff auf Ihre Spaces.
:::

## Was die Rollen dürfen

Die Trennlinie verläuft zwischen **Inhalt** und **Struktur**:

* **Inhalt** sind die Einträge in den Grids.
* **Struktur** ist der Aufbau des Space: Grids, Felder, Ansichten, Formulare, Seiten, Flows und Links.

| | Leser | Bearbeiter | Admin | Eigentümer |
|---|:---:|:---:|:---:|:---:|
| Inhalte des Space ansehen | ✓ | ✓ | ✓ | ✓ |
| Einträge bearbeiten | – | ✓ | ✓ | ✓ |
| Struktur ändern, zum Beispiel Felder, Grids, Ansichten, Formulare, Flows und Links anlegen | – | – | ✓ | ✓ |
| Space-Einstellungen verwalten: Freigaben, Links, Webhooks, zentrale Werte | – | – | ✓ | ✓ |
| Space löschen | – | – | – | ✓ |
| Plan und Plätze ändern | – | – | – | ✓ |

Für Plan und Plätze sagt die Anwendung das ausdrücklich: *Nur der Eigentümer kann den Plan und die Plätze dieses Space ändern.*

::: tip Bearbeiter: Daten pflegen, ohne den Aufbau zu verändern
Die Rolle *Bearbeiter* ist für alle gedacht, die täglich mit den Daten arbeiten und Einträge bearbeiten. Felder, Grids, Ansichten, Flows und Links legt weiterhin ein *Admin* an. So bleibt der Aufbau des Space stabil, auch wenn viele Personen mitarbeiten.
:::

::: tip Leser und Formulare
Die Formulare eines Grids gehören zur Struktur und erscheinen für *Leser* nicht in der Seitenleiste. Soll eine Person mit der Rolle *Leser* ein Formular ausfüllen, geben Sie ihr den [Link des Formulars](/formulare/formular-teilen).
:::

## Wenn eine Schaltfläche fehlt

ApptiveGrid zeigt Funktionen in der Regel nur an, wenn die Rolle sie erlaubt. Die Oberfläche bleibt dadurch übersichtlich: Ein *Leser* findet zum Beispiel keinen Eintrag **Space-Einstellungen**.

An einigen Stellen bleibt ein Bereich sichtbar und ist nur zum Lesen geöffnet. Die Anwendung sagt das dann dazu, etwa bei einem Flow-Schritt: *Du kannst diesen Schritt ansehen, aber nicht ändern.*

Sieht es bei einer Kollegin anders aus als bei Ihnen, prüfen Sie zuerst die Rolle.

→ [Ich sehe eine Schaltfläche nicht](/fehlerbehebung/fehlende-schaltflaechen)

## Rolle und Kosten

Die Rolle **Leser** ist kostenfrei. Personen mit Bearbeitungsrechten belegen einen Platz im Plan des Eigentümers.

> *Plätze für Personen mit Bearbeitungsrechten. Leserechte sind kostenfrei.*

::: tip Im Zweifel mit „Leser" beginnen
Vergeben Sie Bearbeitungsrechte dort, wo sie gebraucht werden. Wer Daten nur lesen soll, belegt keinen Platz. Die Rolle lässt sich später jederzeit anheben.
:::

→ [Sitzplätze](/zusammenarbeit/sitzplaetze)

## Rolle ändern

Öffnen Sie **Space-Einstellungen → Freigaben** und ändern Sie die Rolle in der Liste **Personen mit Zugriff**. Die Änderung wird beim Auswählen gespeichert.

Wer die Rolle *Leser* bekommt, belegt keinen Platz mehr.

## Rollen im Blick behalten

Oben rechts im Space öffnen Admins und der Eigentümer die Liste **Personen mit Zugriff**. Sie nennt alle Personen mit E-Mail-Adresse und Rolle. Von dort führt **Space teilen** zu den Freigaben.

## Rollen und Gruppen

Arbeitet Ihr Unternehmen mit einer Organisation (Tarife **Teams** und **Enterprise**), kommen Gruppen hinzu. Rollen regeln, was eine Person im Space darf. Mit Gruppen ordnen Sie Einträge Teams zu, filtern Ansichten und beschränken Links auf bestimmte Teams. → [Gruppen](/zusammenarbeit/gruppen)

## Weiter

* [Personen einladen](/zusammenarbeit/personen-einladen)
* [Sitzplätze](/zusammenarbeit/sitzplaetze)
* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
