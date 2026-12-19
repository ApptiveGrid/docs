---
url: https://docs.apptivegrid.de/fehlerbehebung/fehlende-schaltflaechen.md
description: >-
  Warum Bedienelemente in ApptiveGrid fehlen oder gesperrt sein können und wie
  Sie die Ursache finden.
---

# Ich sehe eine Schaltfläche nicht

„Bei mir sieht das anders aus als bei dir" ist eine der häufigsten Rückfragen zu ApptiveGrid. Die Ursache ist fast immer schnell gefunden: die Rolle, der Plan oder eine Voraussetzung, die noch fehlt.

::: tip Das Grundprinzip
ApptiveGrid zeigt eine Funktion in der Regel **nur an, wenn Ihre Rolle sie erlaubt**. Die Oberfläche bleibt dadurch übersichtlich.

Hängt eine Funktion am Plan, bleibt sie dagegen meist **sichtbar, ist aber gesperrt**. Ein Hinweis erklärt dann, welcher Plan sie freischaltet.
:::

## Die vier häufigsten Ursachen

### 1 · Ihre Rolle im Space

Der häufigste Grund. Ihre [Rolle](/zusammenarbeit/rollen) entscheidet, was Sie sehen. Die Anwendung fasst die Rollen so zusammen:

> *Leser sieht alles, Bearbeiter bearbeitet Zeilen, Admin ändert auch Struktur und Einstellungen.*

| Rolle | Nicht angeboten werden Funktionen zum … |
|---|---|
| **Leser** | Bearbeiten von Einträgen, Ändern der Struktur, Verwalten der Space-Einstellungen |
| **Bearbeiter** | Ändern der Struktur, Verwalten der Space-Einstellungen |
| **Admin** | Löschen des Space, Ändern von Plan und Plätzen |

**So klären Sie das:** Die Rollen verwalten Admins und der Eigentümer unter **Space-Einstellungen → Freigaben**. Dort und oben rechts im Space unter **Personen mit Zugriff** sehen sie alle Personen mit ihrer Rolle. Arbeiten Sie als *Leser* oder *Bearbeiter*, bitten Sie einen Admin oder den Eigentümer, Ihre Rolle nachzusehen und bei Bedarf anzupassen. Wer einen Space mit Ihnen geteilt hat, steht in der Space-Übersicht an der Karte des Space: *Mit dir geteilt von {Name}*.

An einigen Stellen bleibt ein Bereich sichtbar und ist nur zum Lesen geöffnet. Die Anwendung sagt das dann dazu, zum Beispiel:

* bei einem Flow-Schritt: *Du kannst diesen Schritt ansehen, aber nicht ändern.*
* bei den zentralen Werten: *Du kannst die Werte sehen, aber nur Admins dieses Space können sie ändern.*

### 2 · Der Plan

Manche Funktionen gehören zu einem bestimmten Plan. Sie sind dann sichtbar, aber gesperrt, und ein Hinweis nennt den Grund. Beispiele:

| Sie möchten … | Hinweis der Anwendung |
|---|---|
| eine weitere Person mit Bearbeitungsrechten hinzufügen | *Alle Plätze deines Plans für Personen, die bearbeiten dürfen, sind belegt. Wechsle in einen höheren Plan, um weitere hinzuzufügen. Leser sind kostenlos.* |
| eigene Farben für einen Space verwenden | *Eigene Farben gibt es ab dem Plus-Tarif.* |
| den QR-Code als SVG herunterladen | *Der Download des QR-Codes als SVG gehört zum Plus-Plan und höher.* |

Solche Hinweise führen über **Plan upgraden** oder **Jetzt upgraden** zu *Tarif & Abrechnung*.

::: tip In einem geteilten Space zählt der Plan des Eigentümers
Ein Space läuft immer im Plan seines Eigentümers. In einem Space, der mit Ihnen geteilt wurde, gilt also nicht Ihr eigener Plan. Die Space-Einstellungen sagen dazu: *Nur der Eigentümer kann den Plan und die Plätze dieses Space ändern. Dein eigener Plan gilt hier nicht.*
:::

### 3 · Eine Voraussetzung fehlt noch

Manche Funktionen bauen auf etwas auf, das im Grid schon vorhanden sein muss. Die Anwendung nennt dann den nächsten Schritt:

| Sie möchten … | Hinweis der Anwendung |
|---|---|
| ein Feld vom Typ **Wert übernehmen** oder **Summe berechnen** einrichten | *Leg zuerst ein Verknüpfungsfeld in diesem Grid an.* |
| eine Kanban-Ansicht einrichten | *Leg zuerst ein Einzelauswahl-Feld im Grid an.* |
| eine Kalender-Ansicht einrichten | *Leg zuerst ein Datumsfeld im Grid an.* |
| eine Karten-Ansicht einrichten | *Leg zuerst ein Standort- oder Adressfeld im Grid an.* |
| eine Zeitleiste einrichten | *Leg zuerst ein Feld an, das mehrere Einträge verknüpft.* |
| einen Eintrag über **Eintrag teilen** weitergeben | *Dieses Grid hat noch kein Formular. Erstelle zuerst ein Formular, dann kannst du Einträge darüber teilen.* |

→ [Verknüpfungen](/grids/verknuepfungen)

### 4 · Die Ansicht zeigt nicht alles

Fehlen Spalten oder Einträge, liegt es oft an der Ansicht selbst:

| Sie vermissen … | Prüfen Sie |
|---|---|
| Spalten in einer Ansicht | Sind sie in dieser Ansicht ausgeblendet? |
| Einträge | Filtert die Ansicht sie heraus? |

→ [Spalten verwalten](/ansichten/spalten-verwalten) · [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

## Vorgehen zur Eingrenzung

1. **Sieht eine Kollegin mit der Rolle Admin die Funktion?** Dann ist es die Rolle.
2. **Ist die Funktion sichtbar, aber gesperrt, und nennt ein Hinweis einen Plan?** Dann ist es der Plan.
3. **Nennt die Anwendung einen nächsten Schritt, etwa ein fehlendes Feld?** Dann fehlt eine Voraussetzung.
4. **Sind Sie in der richtigen Ansicht, und ist dort nichts ausgeblendet oder gefiltert?**

## Typische Fälle

**„Ich kann keine Spalte hinzufügen."**
Felder gehören zur Struktur. Dafür brauchen Sie die Rolle *Admin*.

**„Ich finde die Space-Einstellungen nicht."**
Die Space-Einstellungen mit Freigaben, Links und Webhooks stehen Admins und dem Eigentümer offen. Für *Leser* werden sie nicht angeboten.

**„Ich sehe den Schalter zum Ein- und Ausschalten eines Flows nicht."**
Den [Schalter](/flows/was-ist-ein-flow#ein-und-ausschalten) zeigt die Anwendung nur, wenn Ihre Rolle das Ändern des Flows erlaubt.

**„Unter dem Grid stehen bei mir keine Formulare."**
Für *Leser* erscheinen die Formulare eines Grids nicht in der Seitenleiste. Zum Ausfüllen genügt der [Link des Formulars](/formulare/formular-teilen).

**„Die Schaltfläche Teilen ist in den Freigaben gesperrt."**
Alle Plätze für Personen mit Bearbeitungsrechten sind belegt. Teilen Sie mit der Rolle *Leser* oder lassen Sie den Eigentümer Plätze buchen. → [Sitzplätze](/zusammenarbeit/sitzplaetze)

**„Ich kann den Plan nicht ändern."**
Das kann nur der Eigentümer des Space: *Nur der Eigentümer kann den Plan und die Plätze dieses Space ändern.*

**„Der Kollege sieht mehr Spalten als ich."**
Sie arbeiten in unterschiedlichen Ansichten, oder in Ihrer Ansicht sind Spalten ausgeblendet. Ausgeblendete Spalten gelten je Ansicht, nicht je Person.

## Wenn nichts davon passt

Der Support hilft gern weiter. Öffnen Sie in der Anwendung **Hilfe und Support**; dort finden Sie die Wege zum Support. → [Hilfe und Support](/erste-schritte/oberflaeche#hilfe-und-support)

## Weiter

* [Rollen](/zusammenarbeit/rollen)
* [Häufige Fehlermeldungen](/fehlerbehebung/haeufige-fehlermeldungen)
* [Spalten verwalten](/ansichten/spalten-verwalten): ausgeblendete Spalten
