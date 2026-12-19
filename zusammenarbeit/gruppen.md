---
url: https://docs.apptivegrid.de/zusammenarbeit/gruppen.md
description: >-
  Mit Gruppen Ihrer Organisation Einträge zuordnen, Ansichten filtern und Links
  auf bestimmte Teams beschränken.
---

# Gruppen

Mit **Gruppen** bilden Sie die Teams Ihrer Organisation in ApptiveGrid ab — etwa *Außendienst*, *Lager* oder *Personalabteilung*. Einmal angelegt, lassen sich Gruppen an drei Stellen nutzen:

* **Einträge zuordnen:** Ein Feld vom Typ *Gruppe* hält fest, welches Team für einen Eintrag zuständig ist.
* **Ansichten filtern:** Jede Person sieht in derselben Ansicht nur die Einträge ihrer eigenen Gruppen.
* **Links beschränken:** Ein Formular, eine Seite oder eine Ansicht lässt sich nur für die Mitglieder bestimmter Gruppen öffnen.

So pflegen Sie Zuständigkeiten an einer Stelle, statt sie in jedem Space einzeln nachzubauen.

::: tip In den Tarifen Teams und Enterprise enthalten
Gruppen gehören zu einer **Organisation**, und die ist Teil der Tarife **Teams** und **Enterprise**. Sie stehen zur Verfügung, wenn Sie sich unter der [Adresse Ihrer Organisation](/zusammenarbeit/organisation#die-eigene-adresse-ihrer-organisation) anmelden — etwa `firma.apptivegrid.de` statt `app.apptivegrid.de`. Der Hinweis in der Oberfläche:

> *Organisationsgruppen gibt es, sobald du dich über den Login deiner Organisation anmeldest.*
> :::

## Gruppen ansehen

Öffnen Sie im Kontomenü die **Organisationseinstellungen** und dort den Reiter **Organisation**. Der Abschnitt **Gruppen** listet alle Gruppen Ihrer Organisation mit Name und Herkunft. Gruppen, denen Sie selbst angehören, tragen das Kennzeichen **Mitglied**.

In welchen Gruppen Sie sind, sehen Sie auch in Ihrem Profil unter **Organisationsgruppen**; **Zur Organisation** führt von dort zur Liste.

### Herkunft einer Gruppe

| Herkunft | Bedeutung |
|---|---|
| **ApptiveGrid** | In ApptiveGrid angelegt. Organisations-Admins pflegen Name und Mitglieder hier. |
| **SCIM · Identity Provider** | Aus dem Verzeichnis Ihrer Organisation übernommen. Diese Gruppen tragen ein Schloss und werden dort gepflegt. |

Zu übernommenen Gruppen sagt die Oberfläche:

> *Gruppen mit Schloss pflegt der Identity Provider der Organisation per SCIM; sie lassen sich hier nur ansehen.*

→ [Anmeldung mit Microsoft](/erste-schritte/anmeldung-mit-microsoft)

## Gruppen anlegen und pflegen

Gruppen anlegen und ändern können **Organisations-Admins**.

1. Öffnen Sie **Organisationseinstellungen** → **Organisation**.
2. Wählen Sie im Abschnitt **Gruppen** die Schaltfläche **Gruppe anlegen**.
3. Vergeben Sie einen Namen und bestätigen Sie mit **Anlegen**.

Ein Klick auf den Namen öffnet die Gruppe. Dort stehen:

* **Mitglied hinzufügen** — suchen Sie nach Name oder E-Mail und wählen Sie die Person aus. Zur Auswahl stehen die Konten Ihrer Organisation.
* **Entfernen** in der Mitgliederliste — die Person verlässt die Gruppe, ihr Konto bleibt bestehen.
* **Gruppe umbenennen**
* **Gruppe löschen** — die Rückfrage lautet:

> *„{name}“ und alle Mitgliedschaften werden gelöscht. Die Mitglieder behalten ihre Accounts.*

Wer kein Organisations-Admin ist, sieht die Gruppen und ihre Namen, aber nicht ihre Mitglieder:

> *Nur Organisations-Admins können die Mitglieder dieser Gruppe sehen und ändern.*

## Einträge einer Gruppe zuordnen

Zwei Feldtypen halten Gruppen in einem Grid fest:

| Feldtyp | Hält |
|---|---|
| **Gruppe** | genau eine Gruppe — etwa das zuständige Team |
| **Gruppen** | mehrere Gruppen — etwa alle Teams, die einen Eintrag sehen sollen |

Legen Sie das Feld wie jedes andere an und wählen Sie die Gruppe im Eintrag aus der Liste. → [Felder](/grids/felder)

Gruppenfelder stehen in Grids und Ansichten zur Verfügung; in Formularen werden sie nicht abgefragt.

## Ansichten nach Gruppen filtern

Gruppenfelder lassen sich wie andere Felder filtern:

| Feldtyp | Bedingungen |
|---|---|
| **Gruppe** | *ist*, *ist nicht*, *ist leer*, *ist nicht leer* |
| **Gruppen** | *enthält eines von*, *enthält keines von*, *enthält alle von*, *ist leer*, *ist nicht leer* |

Bei einem Feld vom Typ **Gruppen** wählen Sie zusätzlich, womit verglichen wird:

* **Feste Gruppen** — Sie wählen die Gruppen aus.
* **Gruppen des angemeldeten Nutzers** — der Filter richtet sich nach der Person, die die Ansicht gerade öffnet.

::: tip Eine Ansicht für alle Teams
Mit *enthält eines von* und **Gruppen des angemeldeten Nutzers** genügt eine einzige gespeicherte Ansicht: Der Außendienst sieht darin seine Einträge, das Lager die eigenen. Sie müssen nicht je Team eine eigene Ansicht pflegen.
:::

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren) · [Filterbedingungen](/referenz/filterbedingungen)

## Links auf Gruppen beschränken

Für geteilte Links legen Sie unter **Zugriff** fest, wer sie öffnen darf (*Wer darf diesen Link öffnen?*). Bei zwei Optionen lässt sich der Kreis zusätzlich auf Gruppen eingrenzen:

* **Nur angemeldete Nutzer**
* **Nur Mitglieder dieses Spaces**

Wählen Sie unter **Nur Mitglieder dieser Gruppen** eine oder mehrere Gruppen und bestätigen Sie mit **Zugriff speichern**. Die Erklärung in der Oberfläche:

> *Leer lassen, damit alle hinein dürfen, die diese Bedingung erfüllen. Mit Gruppen können nur Mitglieder einer davon den Link öffnen.*

Am Link zeigt danach ein Kennzeichen, für wen er gilt — etwa *Nutzer der Gruppe Außendienst*.

Die Optionen **Alle** und **Benutzername und Passwort** lassen sich nicht mit Gruppen verbinden, weil Gruppen eine Anmeldung voraussetzen.

→ [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

## Gruppen in Ausdrücken

In Ausdrücken liefert `loggedInUserGroups()` die Gruppen der angemeldeten Person. → [Werte referenzieren](/apptivescript/werte-referenzieren)

## Weiter

* [Organisation verwalten](/zusammenarbeit/organisation)
* [Rollen](/zusammenarbeit/rollen)
* [Personen einladen](/zusammenarbeit/personen-einladen)
