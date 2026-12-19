---
url: https://docs.apptivegrid.de/referenz/glossar.md
description: Alle Begriffe aus ApptiveGrid kompakt erklärt.
---

# Glossar

Die wichtigsten Begriffe aus ApptiveGrid in einem Satz oder zwei, jeweils mit dem Weg zur ausführlichen Seite. Die Namen folgen der Oberfläche der Anwendung.

\[\[toc]]

***

## Ansicht

Eine bestimmte Darstellung eines [Grids](#grid): welche Einträge sichtbar sind (Filter), in welcher Reihenfolge (Sortierung), wie sie gebündelt sind (Gruppierung) und welche Felder erscheinen.

Eine Ansicht verändert die Daten nicht. Es gibt sieben Ansichtstypen: Tabelle, Kanban, Kalender, Karte, Galerie, Liste und [Zeitleiste](#zeitleiste).

→ [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)

## ApptiveScript

Die Ausdruckssprache von ApptiveGrid. Sie steckt in [Formel](/grids/berechnete-felder#formel)-Feldern, in Regeln der bedingten Sichtbarkeit, in Bedingungen von Flows, in HTML-Blöcken zwischen doppelten geschweiften Klammern und im Filter des Flow-Schritts **Einträge eines Grids laden**. → [Was ist ApptiveScript](/apptivescript/was-ist-apptivescript)

## Auslöser

Das Ereignis, das einen [Flow](#flow) startet, etwa ein neuer Eintrag, ein abgeschicktes Formular oder ein fester Zeitpunkt. Jeder Flow hat genau einen Auslöser. → [Auslöser](/flows/trigger)

## Block

Baustein einer [Seite](#seite): Text, Überschrift, Bild, Eingabe, eingebettete Ansicht, Auswertung oder Layout. Layout-Blöcke wie Spalten, Tabs und Schritte enthalten andere Blöcke.

→ [Blocktypen](/referenz/blocktypen)

## Eingabeschlüssel

Der Name, unter dem die Antwort einer Eingabe auf einer [Seite](#seite) gespeichert und weitergegeben wird. Über ihn sprechen Regeln der bedingten Sichtbarkeit und [Flows](#flow) eine Eingabe an. Sie legen ihn im Blockmenü der Eingabe über **Schlüssel…** fest, alle Schlüssel einer Seite zeigt **Eingabeschlüssel…** im Seitenmenü.

Nicht zu verwechseln mit dem [Schlüssel eines Feldes](#schlussel).

→ [Der Eingabeschlüssel](/seiten/eingabebloecke#der-eingabeschlussel)

## Eintrag

Eine Zeile in einem [Grid](#grid), etwa ein Kunde, ein Auftrag oder eine Anmeldung. In manchen Hinweisen der Anwendung heißt ein Eintrag auch *Zeile*.

→ [Einträge anlegen und bearbeiten](/grids/eintraege)

## Feld

Eine Spalte eines [Grids](#grid). Jedes Feld hat einen [Spaltentyp](#spaltentyp). *Feld* und *Spalte* meinen dasselbe.

→ [Felder anlegen und ändern](/grids/felder)

## Filter

Regel in einer [Ansicht](#ansicht), die bestimmt, welche Einträge sichtbar sind. Eine Bedingung besteht aus Spalte, Operator und Wert. Mehrere Bedingungen lassen sich in Gruppen verknüpfen, bis zu drei Ebenen tief.

Ein **temporärer Filter** gilt nur für Sie, zusätzlich zum gespeicherten Filter, und wird nicht in der Ansicht gespeichert. Ein **gespeicherter Filter** gehört zur Ansicht und gilt für alle, die sie öffnen.

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren) · [Filterbedingungen](/referenz/filterbedingungen)

## Flow

Ein automatisierter Ablauf aus [Schritten](#schritt). Er beginnt mit genau einem [Auslöser](#ausloser), danach folgen Aktionen und Helfer. Jede Ausführung ist ein [Lauf](#lauf).

→ [Was ist ein Flow](/flows/was-ist-ein-flow)

## Formular

Eine Eingabemaske für ein [Grid](#grid). Es legt neue Einträge an oder bearbeitet bestehende. Ausfüllende brauchen kein ApptiveGrid-Konto, sofern der Zugriff nicht beschränkt ist.

→ [Formular erstellen](/formulare/formular-erstellen)

## Für jedes Element

Ein Helfer-Schritt im [Flow](#flow): *Führt die folgenden Schritte für jedes Element einer Liste aus.* So verschickt ein Flow etwa für jeden geladenen Eintrag eine eigene E-Mail. Mit **Durchläufe zusammenführen** geht es danach gemeinsam weiter.

→ [Für jedes Element](/flows/router-und-parallel#fur-jedes-element)

## Geplante Änderung

Eine Änderung an einem [Eintrag](#eintrag), die ApptiveGrid erst zu einem gewählten Zeitpunkt speichert, etwa ein neuer Preis ab dem Monatsersten. Sie planen sie in der Detailansicht des Eintrags über **Änderung planen…**. Der Reiter **Geplante Änderungen** in den Space-Einstellungen zeigt alle geplanten Änderungen eines [Space](#space).

Der Hinweis der Anwendung: *Geplante Änderungen gehören zum Pro-Plan. Wechsle auf Pro, um Änderungen zu einem späteren Zeitpunkt zu speichern.*

→ [Änderung planen](/grids/eintraege#anderung-planen)

## Grid

Eine Tabelle mit strukturierten Daten, der Datenspeicher eines [Space](#space). Jedes Feld hat einen festen Typ.

Nicht zu verwechseln mit der [Ansicht](#ansicht), die nur die Darstellung bestimmt.

→ [Ihr erstes Grid](/grids/grid-anlegen)

## Gruppe

Ein Team Ihrer [Organisation](#organisation), etwa *Außendienst* oder *Lager*. Gruppen ordnen Einträge über die Feldtypen *Gruppe* und *Gruppen* einem Team zu, filtern Ansichten nach den Gruppen der angemeldeten Person und beschränken Links auf bestimmte Teams.

Nicht zu verwechseln mit der [Gruppierung](#gruppierung) einer Ansicht und den Bedingungsgruppen eines Filters.

→ [Gruppen](/zusammenarbeit/gruppen)

## Gruppierung

Bündelt die Einträge einer Tabelle nach den Werten eines Feldes. In der Fußzeile jeder Gruppe lässt sich je Spalte eine Auswertung einblenden: **Summe**, **Durchschnitt**, **Minimum**, **Maximum**, **Ausgefüllt**, **Leer**, **Angehakt**, **Nicht angehakt**.

→ [Gruppieren](/ansichten/filtern-sortieren-gruppieren#gruppieren)

## Lauf

Eine einzelne Ausführung eines [Flows](#flow). Alle Läufe stehen im Reiter **Läufe** des Flows. Jeder Lauf hat einen Status: *Angelegt*, *Läuft*, *Wartet*, *Fertig* oder *Fehlgeschlagen*.

→ [Durchlaufhistorie](/flows/durchlaufhistorie)

## Link

Eine Adresse, über die Personen außerhalb eines Space ein Formular, eine Seite, eine Ansicht oder einen Flow öffnen. Der Reiter **Links** in den Space-Einstellungen zeigt *alle externen Links dieses Space*.

→ [Externe Links im Überblick](/zusammenarbeit/externe-links)

## Marke

Das Branding Ihrer [Organisation](#organisation): Logos, Farben, Kontaktdaten und die E-Mails, die in ihrem Namen verschickt werden. Sie finden es in den **Organisationseinstellungen** im Reiter **Marke**. Gehört zu den Tarifen **Teams** und **Enterprise**.

→ [Marke und Branding](/zusammenarbeit/marke)

## Organisation

Fasst die Konten Ihres Unternehmens zusammen: Mitglieder, Admins, Anmeldung und [Gruppen](#gruppe). Eine Organisation hat eine eigene Adresse, etwa `firma.apptivegrid.de`. Sie finden alles in den **Organisationseinstellungen** im Reiter **Organisation**. Gehört zu den Tarifen **Teams** und **Enterprise**.

→ [Organisation verwalten](/zusammenarbeit/organisation)

## Plan

Der Tarif, in dem ein [Space](#space) läuft. *Ein Space läuft immer im Plan seines Eigentümers.* Deshalb ändert nur der Eigentümer den Plan und die [Plätze](#platz). Den Plan eines Space sehen Sie in den Space-Einstellungen im Abschnitt **Plan**.

→ [Space-Einstellungen](/spaces/einstellungen#tarif)

## Platz

Ein Platz im [Plan](#plan) steht für eine Person mit Bearbeitungsrechten in einem [Space](#space). Die Anwendung fasst es so zusammen: *Plätze für Personen mit Bearbeitungsrechten. Leserechte sind kostenfrei.*

→ [Sitzplätze](/zusammenarbeit/sitzplaetze)

## Portal

Eine über einen Link geteilte [Seite](#seite). Besucher brauchen kein ApptiveGrid-Konto und sehen immer die aktuellen Daten. In der Anwendung heißt dieser Schritt **Teilen**.

→ [Portal veröffentlichen](/seiten/portal-veroeffentlichen)

## Rolle

Bestimmt, was eine Person in einem [Space](#space) darf. Es gibt vier Rollen: **Leser**, **Bearbeiter**, **Admin** und **Eigentümer**. Die ersten drei vergeben Sie beim Teilen, Eigentümer ist die Person, der der Space gehört.

*Leser* ist kostenfrei. Personen mit Bearbeitungsrechten belegen einen [Platz](#platz).

→ [Rollen](/zusammenarbeit/rollen)

## Schlüssel

Ein kurzer, lesbarer Bezeichner eines [Feldes](#feld), unabhängig von seinem Namen. Der Hinweis im Felddialog: *Für API und Formularlinks.* Sie tragen ihn unter **Erweiterte Einstellungen** ein, alle Schlüssel eines Grids pflegen Sie über **Feldschlüssel bearbeiten…**.

Nicht zu verwechseln mit dem [Eingabeschlüssel](#eingabeschlussel) auf Seiten.

→ [Feldkey](/grids/felder#feldkey)

## Schritt

Ein einzelnes Element eines [Flows](#flow). Die Auswahl **Schritt hinzufügen** gliedert sich in **Auslöser**, **Aktionen**, **Helfer** und **Integrationen**.

→ [Aktionen](/flows/aktionen)

## Seite

Eine aus [Blöcken](#block) zusammengesetzte Oberfläche, etwa ein Handbuch, ein Dashboard oder eine Eingabemaske. Über einen Link geteilt wird sie zum [Portal](#portal).

::: tip Dreifach belegt
„Seite" kommt in drei Bedeutungen vor:

1. **Seite**: dieser Eintrag
2. **Formularseite**: ein Abschnitt eines Formulars mit mehreren Seiten
3. **Flow-Formularseite**: der Flow-Schritt, der eine Seite anzeigt und auf die Eingabe wartet
   :::

→ [Was sind Seiten](/seiten/was-sind-seiten)

## Space

Die oberste Einheit in ApptiveGrid. Ein Space enthält Grids, Seiten und Flows. [Rollen](#rolle) gelten je Space, und jeder Space läuft im [Plan](#plan) seines Eigentümers.

→ [Space anlegen](/spaces/space-anlegen)

## Spaltentyp

Legt fest, welche Werte ein [Feld](#feld) aufnimmt, wie sie dargestellt und gefiltert werden und wie das Feld in Formularen abgefragt wird.

Drei Typen berechnen ihren Wert selbst: *Wert übernehmen*, *Summe berechnen* und *Formel*.

→ [Spaltentypen](/referenz/spaltentypen)

## Verknüpfung

Verbindung zwischen Einträgen zweier [Grids](#grid). Zwei Typen: *Eintrag verknüpfen* (ein Ziel) und *Mehrere Einträge verknüpfen* (mehrere Ziele). Verknüpfungen sind einstufig. Wie Sie Daten über mehrere Grids hinweg trotzdem zusammenbringen, steht unter [Die Grenze: keine verschachtelten Verknüpfungen](/grids/verknuepfungen#die-grenze-keine-verschachtelten-verknupfungen).

→ [Grids verknüpfen](/grids/verknuepfungen)

## Verzweigung

Ein Helfer-Schritt im [Flow](#flow), ein einfaches Wenn / Sonst: *Folgt genau einem Weg, je nach Bedingung.* Die **Mehrfachverzweigung** *folgt jedem Weg, dessen Bedingung zutrifft*.

→ [Verzweigung](/flows/router-und-parallel#verzweigung)

## Webhook

Zwei Bedeutungen, je nach Richtung:

* **Ausgehend**: ApptiveGrid ruft eine Adresse auf, wenn in einem Grid etwas passiert. Eingerichtet in den Space-Einstellungen im Reiter **Webhooks**.
* **Eingehend**: der Flow-Auslöser **Webhook**, über den ein anderes System einen Flow startet.

→ [Webhooks](/integrationen/webhooks) · [Flow per Webhook starten](/flows/webhook-trigger)

## Zeitleiste

Ein Ansichtstyp, der verknüpfte Einträge als Balken auf einem Zeitstrahl zeigt, eine Zeile je Raum, Person oder Maschine. Die Zeitleiste ist tarifabhängig.

→ [Zeitleiste](/ansichten/timeline)
