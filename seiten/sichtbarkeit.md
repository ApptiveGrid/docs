---
url: https://docs.apptivegrid.de/seiten/sichtbarkeit.md
description: >-
  Blöcke, Tabs und Schritte abhängig von den Eingaben auf der Seite ein- und
  ausblenden.
---

# Bedingte Sichtbarkeit

Mit Sichtbarkeitsregeln reagiert eine Seite auf das, was jemand einträgt: Rückfragen erscheinen nur bei Bedarf, Zusatzfelder nur für die, die sie betreffen. So bleiben Seiten kurz, und niemand muss Felder überspringen, die für ihn nicht gelten.

Eine Regel gibt es für einzelne Blöcke, für ganze [Layouts](/seiten/layout-bloecke) und für einzelne Tabs und Schritte.

::: tip Tarifabhängig
In der Oberfläche heißt es: *Sichtbarkeitsregeln gibt es ab dem Pro-Plan.* Bestehende Regeln wirken weiter und bleiben in der Übersicht sichtbar. → [Space-Einstellungen](/spaces/einstellungen)
:::

## Regel anlegen

1. Öffnen Sie im Editor das Menü des Blocks und wählen Sie **Anzeigen wenn…**. Es öffnet sich **Sichtbarkeit**.
2. Wählen Sie unter **Zeige diesen Block, wenn** ein **Feld**, eine **Bedingung** und, wo nötig, einen **Wert**. Das Feld wählen Sie über die Beschriftung der Eingabe.
3. Speichern Sie.

Für einen Tab oder Schritt finden Sie **Anzeigen wenn…** im Menü des geöffneten Tabs oder Schritts. Gibt es dort bereits eine Regel, heißt der Eintrag **Regel bearbeiten…**.

Mit **Immer zeigen** nehmen Sie die Regel wieder zurück.

![Der Dialog Sichtbarkeit mit der Regel E-Mail ist nicht leer](/screenshots/de/seiten/sichtbarkeit/bedingung.webp)

## Mehrere Regeln verknüpfen

Über **Regel hinzufügen** ergänzen Sie weitere Regeln. Darüber legen Sie fest, wie sie zusammenwirken:

| Auswahl | Der Block erscheint, wenn |
|---|---|
| **alle diese Regeln zutreffen** | jede einzelne Regel erfüllt ist |
| **eine dieser Regeln zutrifft** | mindestens eine Regel erfüllt ist |

Die Verknüpfung gilt für alle Regeln eines Blocks gemeinsam.

## Verfügbare Bedingungen

Welche Bedingungen zur Auswahl stehen, richtet sich nach der Art der Eingabe:

| Eingabe | Bedingungen |
|---|---|
| Text | **ist**, **ist nicht**, **enthält**, **ist leer**, **ist nicht leer** |
| Zahl | zusätzlich **ist größer als**, **ist kleiner als** |
| Datum, Datum und Uhrzeit | zusätzlich **ist nach**, **ist vor** |
| Häkchen, Entscheidung | **ist wahr**, **ist falsch**, **ist**, **ist nicht**, **ist leer**, **ist nicht leer** |
| Auswahl | **ist**, **ist nicht**, **ist leer**, **ist nicht leer**, mit den Optionen als Wert |
| Mehrfachauswahl | **enthält**, **ist leer**, **ist nicht leer** |
| alle anderen | **ist leer**, **ist nicht leer** |

## Rückmeldung im Editor

Schon beim Einrichten sehen Sie, was die Regel bewirkt:

* *Mit den aktuellen Eingaben wird dieser Block gezeigt.* beziehungsweise *… ausgeblendet.* im Dialog selbst. Solange eine Regel unvollständig ist, steht dort: *Vervollständige jede Regel, um zu sehen, ob der Block gezeigt wird.*
* Tabs und Schritte mit Regel tragen die Kennzeichnung **Bedingt**. Im geöffneten Tab oder Schritt steht die Regel in Worten: *Angezeigt, wenn …*

::: tip Im Editor durchspielen
Tragen Sie im Editor testweise Werte ein und öffnen Sie die Regel erneut. So prüfen Sie beide Fälle, ohne die Seite zu veröffentlichen.
:::

## Alle Regeln einer Seite im Blick

Im Menü der Seite öffnet **Sichtbarkeitsregeln…** eine Übersicht aller Regeln. Sie zeigt je Zeile:

| Spalte | Inhalt |
|---|---|
| **Was** | der Block, Tab oder Schritt |
| **Wird angezeigt, wenn** | die Regel in Worten |
| **Jetzt** | *sichtbar*, *versteckt* oder *sichtbar, Elternelement versteckt*, mit den Werten, die gerade im Editor eingetragen sind |
| **Aktionen** | **Bearbeiten** und **Entfernen** |

Über **Regel hinzufügen für** legen Sie von hier aus auch neue Regeln an. Bei größeren Seiten ist das der schnellste Weg, um zu sehen, was wovon abhängt.

## Ganze Bereiche ein- und ausblenden

Setzen Sie die Regel auf ein [Layout](/seiten/layout-bloecke), einen Tab oder einen Schritt, erscheint oder verschwindet der gesamte Inhalt gemeinsam.

::: tip Layout als Container nutzen
Sollen fünf Felder gemeinsam erscheinen, legen Sie sie in ein Layout und setzen die Regel **einmal** darauf. Das ist übersichtlicher und leichter zu ändern als fünf einzelne Regeln.
:::

Eingaben in einem ausgeblendeten Bereich werden beim Absenden weder geprüft noch abgeschickt. Ein Pflichtfeld in einem ausgeblendeten Schritt hält also niemanden auf.

## Typische Anwendungen

| Ziel | Regel |
|---|---|
| Rückfrage nur bei Ablehnung | *Entscheidung* **ist falsch** |
| Zusatzfelder nur bei „Sonstiges" | *Kategorie* **ist** *Sonstiges* |
| Nachfrage bei niedriger Bewertung | *Bewertung* **ist kleiner als** *3* |
| Details nur bei Angabe | *Auftragsnummer* **ist nicht leer** |
| Hinweis bei kurzfristigem Termin | *Wunschtermin* **ist vor** einem Datum |

::: tip Kurze Seiten durch bedingte Felder
Zeigen Sie zunächst wenige Felder und blenden Sie Zusätzliches nur bei Bedarf ein. Das macht das Ausfüllen leichter, besonders auf Mobilgeräten.
:::

## Als Ausdruck bearbeiten

Für Fälle, die über die Regeln hinausgehen, wechseln Sie mit **Als Ausdruck bearbeiten** zu [ApptiveScript](/apptivescript/schreibweise). Der Platzhalter zeigt die Schreibweise:

```
formValues.get('key').isEqualTo('value')
```

Der Zugriff erfolgt über den **Eingabeschlüssel** der Eingabe, nicht über ihre Beschriftung. Der Ausdruck muss einen Wahrheitswert ergeben. Mit **Zurück zu den Regeln** kehren Sie zur Auswahl zurück, solange sich der Ausdruck als Regeln darstellen lässt.

Mehr dazu: [Werte referenzieren](/apptivescript/werte-referenzieren) und die [Funktionsreferenz](/referenz/apptivescript-funktionen).

::: tip Eingabeschlüssel im Blick behalten
Regeln und Ausdrücke beziehen sich auf den Eingabeschlüssel. Im Menü der Seite zeigt **Eingabeschlüssel…** alle Schlüssel auf einen Blick. Ändern Sie einen Schlüssel nachträglich, passen Sie die Regeln an, die ihn verwenden. → [Eingabeblöcke](/seiten/eingabebloecke)
:::

::: warning Wenn ein Block immer erscheint
Lässt sich ein von Hand geschriebener Ausdruck nicht auswerten, bleibt der Block sichtbar. Prüfen Sie dann die Schreibweise und die verwendeten Eingabeschlüssel.
:::

## Gut zu wissen

* **Sichtbarkeit ist kein Zugriffsschutz.** Eine Regel steuert, was angezeigt wird. Wer etwas nicht sehen darf, wird über [Zugriffsbeschränkungen](/zusammenarbeit/zugriff-beschraenken) ausgeschlossen.
* **HTML-Blöcke als Ganzes.** Die Regel wirkt auf den [HTML-Block](/seiten/html-bloecke) insgesamt, nicht auf Teile darin.
* **Eine Verknüpfung je Block.** „Alle" und „eine" lassen sich in den Regeln nicht mischen. Dafür gibt es den Ausdruck mit `logicalAnd` und `logicalOr`.

## Weiter

* [Eingabeblöcke](/seiten/eingabebloecke)
* [Layout-Blöcke](/seiten/layout-bloecke)
* [Seite erstellen und bearbeiten](/seiten/seite-erstellen)
