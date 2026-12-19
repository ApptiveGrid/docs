---
url: https://docs.apptivegrid.de/zusammenarbeit/organisation.md
description: >-
  Mitglieder, Admins, Anmeldung und Gruppen Ihrer Organisation an einer Stelle
  verwalten.
---

# Organisation verwalten

Die **Organisation** fasst die Konten Ihres Unternehmens zusammen. An einer Stelle sehen Sie, wer dazugehört, wer verwalten darf und wie sich Ihre Kolleginnen und Kollegen anmelden — unabhängig davon, in welchen Spaces sie arbeiten.

Sie finden alles im Kontomenü unter **Organisationseinstellungen** im Reiter **Organisation**:

| Abschnitt | Wofür |
|---|---|
| **Admins** | wer die Organisation verwalten darf |
| **Mitglieder** | die Konten, die zur Organisation gehören |
| **Anmeldung** | wie sich die Konten anmelden und ob neue Konten entstehen können |
| **SCIM-Provisionierung** | Konten und Gruppen aus dem Verzeichnis Ihres Unternehmens übernehmen |
| **Gruppen** | die Teams der Organisation → [Gruppen](/zusammenarbeit/gruppen) |

::: tip In den Tarifen Teams und Enterprise enthalten
Die Organisation mit eigener Adresse, Mitgliederverwaltung, Anmeldeeinstellungen und Gruppen gehört zu den Tarifen **Teams** und **Enterprise**.
:::

## Die eigene Adresse Ihrer Organisation

Eine Organisation bekommt eine eigene Adresse. Ihre Kolleginnen und Kollegen melden sich dann nicht mehr unter `app.apptivegrid.de` an, sondern unter dem Namen Ihres Unternehmens — etwa `firma.apptivegrid.de`. Dort gelten die Anmeldeeinstellungen Ihrer Organisation, und dort erscheint Ihr [Branding](/zusammenarbeit/marke).

Der Reiter **Organisation** erscheint, wenn Sie über diese Adresse angemeldet sind. Sonst lautet der Hinweis:

> *Du bist nicht für eine Organisation angemeldet*

Melden Sie sich in diesem Fall unter der Adresse Ihrer Organisation an.

## Wer was sieht

* **Alle Mitglieder** sehen den Namen der Organisation und ihre Gruppen.
* **Organisations-Admins** sehen zusätzlich Admins, Mitglieder, Anmeldung und SCIM-Provisionierung und pflegen Mitglieder und Gruppen.
* Einzelne Einstellungen sind **Tenant-Admins** vorbehalten — das sind die Personen, die Ihre Organisation eingerichtet haben. Die Oberfläche weist an der jeweiligen Stelle darauf hin, etwa mit *Nur Tenant-Admins können diese Einstellungen ändern.* Wenden Sie sich in diesem Fall an Ihre Ansprechperson oder an **support@apptivegrid.de**.

## Name der Organisation

Organisations-Admins ändern den Namen über **Organisation umbenennen**. Unter dem Namen steht die [Adresse Ihrer Organisation](#die-eigene-adresse-ihrer-organisation); **Hostname kopieren** übernimmt sie in die Zwischenablage — praktisch, um sie neuen Kolleginnen und Kollegen zu schicken.

## Admins

Der Abschnitt **Admins** listet die Konten mit Admin-Rolle. Ihr eigenes Konto ist mit **Du** gekennzeichnet.

Über **Admin per E-Mail hinzufügen** wird ein Konto der Organisation zum Admin; **Entfernen** nimmt die Rolle wieder weg. Die Rückfrage dazu:

> *{name} bleibt in der Organisation, kann sie aber nicht mehr verwalten.*

Admins zu ernennen und zu entfernen ist Tenant-Admins vorbehalten:

> *Nur Tenant-Admins können Organisations-Admins ernennen oder entfernen.*

## Mitglieder

Der Abschnitt **Mitglieder** zeigt die Konten, die zur Organisation gehören, mit Name und E-Mail. Admins tragen das Kennzeichen **Admin**.

**Entfernen** nimmt ein Konto aus der Organisation:

> *{name} verliert die Mitgliedschaft in dieser Organisation und in ihren Gruppen. Das Konto selbst bleibt bestehen.*

Zwei Fälle schützt ApptiveGrid dabei:

* Der letzte Admin lässt sich nicht entfernen: *Dieses Konto ist der letzte Admin der Organisation. Ernenne zuerst einen anderen Admin.*
* Konten aus dem Verzeichnis Ihres Unternehmens werden dort verwaltet: *Dieses Konto kam über den Identity-Provider (SCIM) und kann nur dort entfernt werden.*

Neue Konten nimmt ein Tenant-Admin über **Konto hinzufügen** auf. Werden die Konten per SCIM verwaltet, entstehen sie automatisch:

> *Die Konten dieser Organisation verwaltet der Identity-Provider (SCIM). Sie lassen sich hier nicht hinzufügen.*

## Anmeldung

Der Abschnitt **Anmeldung** legt fest, *wie sich die Konten dieser Organisation anmelden und ob neue Konten angelegt werden können*:

| Einstellung | Bedeutung |
|---|---|
| **Neue Konten erlauben** | *Personen können sich registrieren oder bekommen bei der ersten Anmeldung über einen Anbieter ein Konto.* |
| **Anmeldung mit Passwort erlauben** | *Konten können sich mit E-Mail-Adresse und Passwort anmelden.* |
| **Anmeldeanbieter** | Anmeldung über **Microsoft**, **Google** oder **Apple** |

Für Microsoft und Google lässt sich die Anmeldung auf Ihr Unternehmen eingrenzen:

* **Entra-Tenant-ID (optional)** — *Nur Konten dieses Microsoft-Entra-Tenants können sich anmelden. Persönliche Microsoft-Konten werden abgelehnt.*
* **Google-Workspace-Domain (optional)** — *Nur Konten dieses Google Workspace können sich anmelden. Gmail-Konten werden abgelehnt.*

So stellen Sie sicher, dass nur Konten Ihres Unternehmens Zugang bekommen.

ApptiveGrid achtet darauf, dass sich niemand aussperrt. Eine Einstellung, mit der sich niemand mehr anmelden könnte, lässt sich nicht speichern (*Niemand könnte sich anmelden*), und vor dem Abschalten der Passwort-Anmeldung steht ein Hinweis:

> *Wer sich mit Passwort anmeldet, kommt nach dem Speichern nicht mehr hinein, auch du, wenn du dich so anmeldest.*

Organisations-Admins sehen die Einstellungen; ändern können sie Tenant-Admins.

→ [Anmeldung mit Microsoft](/erste-schritte/anmeldung-mit-microsoft)

## SCIM-Provisionierung

Mit SCIM legt das Verzeichnis Ihres Unternehmens Konten und Gruppen in ApptiveGrid selbst an und hält sie aktuell. Neue Kolleginnen und Kollegen haben ihr Konto, sobald sie im Verzeichnis stehen, und wer das Unternehmen verlässt, verliert den Zugang dort.

Der Abschnitt zeigt den **SCIM-Endpunkt** und den Stand: **Noch kein SCIM.** oder **SCIM aktiv**. Die Einrichtung erfolgt gemeinsam mit uns — Anfragen an **support@apptivegrid.de**.

→ [Anmeldung mit Microsoft](/erste-schritte/anmeldung-mit-microsoft)

## Weiter

* [Gruppen](/zusammenarbeit/gruppen)
* [Marke und Branding](/zusammenarbeit/marke)
* [Rollen](/zusammenarbeit/rollen)
