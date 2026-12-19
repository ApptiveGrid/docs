---
url: https://docs.apptivegrid.de/apptivescript/werte-referenzieren.md
description: >-
  Womit ein ApptiveScript-Ausdruck anfängt. Feldwerte, Eingaben einer Seite,
  Schrittergebnisse und zentrale Werte.
---

# Werte referenzieren

Ein Ausdruck arbeitet mit den Werten, die an seiner Stelle zur Verfügung stehen: den Feldern eines Eintrags, den Eingaben einer Seite oder den Ergebnissen früherer Flow-Schritte. Die Schreibweise ist überall dieselbe. Unterschiedlich ist der **Einstieg**, also der erste Wert, mit dem ein Ausdruck beginnt.

| Einstieg | Steht für | Die Auswahl bietet ihn an in |
|---|---|---|
| `fieldValue('<Feld-ID>')` | ein Feld des aktuellen Eintrags | Formel-Feldern |
| `formValues.get('<Eingabeschlüssel>')` | eine Eingabe auf einer Seite | Sichtbarkeitsregeln |
| `step('<Schritt-ID>')` | ein früherer Schritt eines Flows | Flows |
| `today()` · `now()` | heutiges Datum · aktueller Zeitpunkt | überall |
| `true` · `false` | feste Wahrheitswerte | überall |
| `owner` | Eigentümer des Space | überall |
| `loggedInUser()` | die angemeldete Person | Formel-Feldern, Flows |
| `loggedInUserGroups()` | die Organisationsgruppen der angemeldeten Person | Formel-Feldern, Flows |
| `space` | der Space mit seinen zentralen Werten | Flows |

Die rechte Spalte nennt, wo **Variable einfügen** den Einstieg anbietet. → [Der Ausdruckseditor](/apptivescript/editor)

::: warning Zuerst den Einstieg prüfen
Ein Einstieg, den es an einer Stelle nicht gibt, liefert ein leeres Ergebnis und keine Meldung. `fieldValue('…')` in einer Sichtbarkeitsregel bleibt deshalb ohne Wirkung. Bleibt ein Ergebnis unerwartet leer, prüfen Sie zuerst den Einstieg, dann die Funktion. Am sichersten fügen Sie Werte über **Variable einfügen** ein.
:::

## Felder eines Eintrags: `fieldValue`

In einem **Formel-Feld** greifen Sie auf die anderen Felder desselben Eintrags zu:

```
fieldValue('64f2a1c0b53ff00c6bdf1234').multiplyBy(1.19)
```

Der Wert in den Klammern ist die **ID** des Feldes, nicht sein Name.

::: tip Nie tippen, immer einfügen
Im Dialog des Formel-Feldes listet **Variable einfügen** im Reiter **Felder** die anderen Felder des Grids mit ihrem Namen auf. Ein Klick fügt `fieldValue('…')` mit der richtigen ID ein und zeigt es als farbigen Baustein mit dem Feldnamen. Dasselbe erreichen Sie, indem Sie den Anfang des Feldnamens tippen und den Vorschlag übernehmen.

Im Ausdruck sehen Sie also den Namen, gespeichert wird die ID. Der Schalter **Feld-IDs anzeigen** zeigt die gespeicherte Schreibweise.
:::

Dass die ID gespeichert wird, hat einen Vorteil: **Eine Formel bleibt gültig, wenn Sie das Feld umbenennen.** Löschen Sie ein Feld, das in einer Formel vorkommt, passen Sie die Formel an.

## Eingaben einer Seite: `formValues`

In der [bedingten Sichtbarkeit](/seiten/sichtbarkeit) eines Blocks kommen die Werte aus den
Eingabeblöcken derselben Seite:

```
formValues.get('alter').greaterThan(17)
```

Der Zugriff erfolgt über den **Eingabeschlüssel** des Eingabeblocks, nicht über seine Beschriftung. Alle Schlüssel einer
Seite sehen Sie im Menü der Seite über **Eingabeschlüssel…**. Im Dialog **Sichtbarkeit** bietet **Variable einfügen** sie im Reiter **Formularwerte** an. → [Eingabeblöcke](/seiten/eingabebloecke)

::: warning Schlüssel und Regel müssen zusammenpassen
Heißt der Schlüssel `age` und die Regel fragt `formValues.get('alter')`, ist die Bedingung nie erfüllt, und der Block bleibt ausgeblendet. Dasselbe gilt, wenn der Schlüssel nachträglich geändert wird.

Legen Sie sprechende Schlüssel fest, **bevor** Sie Bedingungen darauf bauen, und fügen Sie sie über die Auswahl ein.
:::

Lässt sich ein von Hand geschriebener Ausdruck nicht auswerten, bleibt der Block sichtbar. Ein Block, der immer erscheint, deutet also auf die Schreibweise; ein Block, der nie erscheint, auf den Schlüssel.

## Ergebnisse früherer Schritte: `step`

In einem [Flow](/flows/was-ist-ein-flow) liefert jeder Schritt ein Ergebnis, auf das die folgenden
zugreifen können:

```
step('66f13d06b53ff00c6bdf2769').output.get('email')
```

| Teil | Bedeutung |
|---|---|
| `step('…')` | der Schritt, erkannt an seiner ID |
| `.output` | das Ergebnis dieses Schritts |
| `.get('…')` | ein einzelnes Feld daraus |

Auch hier tippt niemand IDs: **Variable einfügen** zeigt im Reiter **Schritte** die Schritte des Flows mit ihren Ausgaben, und ein Klick fügt den passenden Ausdruck ein. Die Werte stammen aus dem letzten Lauf. Ist ein Schritt noch nicht gelaufen, zeigt die Auswahl Beispielwerte:

> *Noch kein Lauf: Die Werte zeigen, was dieser Schritt ausgeben wird.*

→ [Flows testen](/flows/testen) · [Daten zwischen Schritten](/flows/daten-zwischen-schritten)

::: tip Verschachtelte Daten mit mehreren `get`
Webhook-Daten und JSON-Antworten sind oft verschachtelt. Dann hängen Sie `get()` mehrfach aneinander:
`step('…').output.get('kunde').get('email')`. Jedes `get()` geht eine Ebene tiefer.
:::

## Datum, Person, Space

Diese Einstiege brauchen keinen Bezug zu einem Eintrag oder Schritt:

| Ausdruck | Ergebnis |
|---|---|
| `today()` | das heutige Datum, ohne Uhrzeit |
| `now()` | der aktuelle Zeitpunkt mit Uhrzeit |
| `loggedInUser()` | die angemeldete Person, mit `.email`, `.firstName`, `.lastName`, `.id` |
| `owner` | der Eigentümer des Space, mit `.email`, `.firstName`, `.lastName` |
| `space` | der Space mit seinen zentralen Werten, siehe unten |
| `loggedInUserGroups()` | die Organisationsgruppen der angemeldeten Person, als Liste |
| `true` · `false` | feste Wahrheitswerte |

```
fieldValue('frist').before(today())
loggedInUser().email.isEqualTo(fieldValue('bearbeiter'))
```

::: tip Wo die Auswahl diese Werte anbietet
**Variable einfügen** führt sie im Reiter **Globale Werte**: **Heutiges Datum**, **Aktuelles Datum und Uhrzeit**, **Angemeldete Person**, **Gruppen des angemeldeten Nutzers**, **Wahr** und **Falsch** sowie für den Eigentümer **E-Mail des Space-Owners**, **Vorname des Space-Owners** und **Nachname des Space-Owners**. Die angemeldete Person und ihre Gruppen stehen in Formel-Feldern und Flows zur Auswahl.
:::

### Zentrale Werte des Space

Werte, die in einem Space an mehreren Stellen gebraucht werden, etwa eine Absenderadresse oder ein Steuersatz, legen Sie einmal in den [Space-Einstellungen](/spaces/einstellungen#zentrale-werte) im Reiter **Zentrale Werte** an. Jeder Wert hat einen **Schlüssel**.

Für Flows zeigt die Anwendung den fertigen Ausdruck gleich an zwei Stellen:

* Im Reiter **Zentrale Werte** der Space-Einstellungen steht unter **In Flows verwenden** zu jedem Wert der Ausdruck, mit **Kopieren** daneben. Die Anwendung erklärt dazu: *Mit diesen Ausdrücken liest ein Flow die Werte. Kopiere einen Ausdruck in ein Feld eines Flow-Schritts.*
* Im Flow-Editor führt **Variable einfügen** die Werte im Reiter **Globale Werte** in der Gruppe **Zentrale Werte**, jeweils mit ihrem Namen.

Der Ausdruck hat diese Form:

```
space.variables.get('absender')
```

::: tip Tarifabhängig
Die Anwendung weist darauf hin: *Zentrale Werte anlegen gehört zum Pro-Tarif. Vorhandene Werte kannst du weiter bearbeiten.*
:::

### Gruppen der angemeldeten Person

`loggedInUserGroups()` liefert die Organisationsgruppen, denen die angemeldete Person angehört, als
Liste. Eine Gruppe hat eine `.id`; einen Namen trägt sie im Ausdruck nicht. Die Gruppen kommen aus der
Organisation: Sie werden dort in den Organisationseinstellungen angelegt oder aus dem Verzeichnis der
Organisation übernommen. Wer keiner Organisation angehört, bekommt eine leere Liste.
→ [Gruppen](/zusammenarbeit/gruppen)

```
loggedInUserGroups().isNotEmpty()
loggedInUserGroups().size()
```

::: tip Wer ist bei einem Flow angemeldet?
`loggedInUser()` ist die Person, die die Aktion ausgelöst hat. Läuft ein Flow über einen
[Webhook](/flows/webhook-trigger) oder ein öffentliches Formular, ist das nicht zwangsläufig ein
Mitglied des Space. Für Zuordnungen ist ein ausdrücklich gefülltes Feld verlässlicher als der
angemeldete Benutzer.
:::

## Welcher Typ kommt heraus

In einem **Formel-Feld** wählen Sie unter **Ergebnistyp**, als was das Ergebnis dargestellt wird. Die Anwendung erklärt: *Angeboten werden nur die Typen, die zum Ergebnis der Formel passen.*

| Ausdruck ergibt | wählbare Ergebnistypen |
|---|---|
| Wahrheitswert | Häkchen |
| Zahl | Zahl, Kommazahl, Währung |
| Kommazahl | Kommazahl, Währung |
| Text | Text |
| Datum | Datum, Datum und Uhrzeit, Erstellt am |
| Datum und Uhrzeit | Datum und Uhrzeit, Erstellt am |

::: tip Warum die Auswahl manchmal auf einen Eintrag zusammenschrumpft
Bleibt nur ein Ergebnistyp übrig, wählt ihn der Dialog selbst. Zeigt die Auswahl dagegen alle Typen, steht der Typ des Ausdrucks noch nicht fest, etwa weil die Formel noch unvollständig ist.
:::

Der Typ entscheidet auch darüber, welche Funktionen als Nächstes möglich sind. Der Editor schlägt nach einem Punkt die passenden vor.
→ [Funktionsreferenz](/referenz/apptivescript-funktionen)

## Weiter

* [Schreibweise](/apptivescript/schreibweise): Punkt, Klammern, Anführungszeichen
* [Bedingungen bauen](/apptivescript/bedingungen): Vergleiche, UND/ODER, Verzweigungen
* [Der Ausdruckseditor](/apptivescript/editor): Werte einfügen, Vorschläge, Beispielergebnis
* [Funktionsreferenz](/referenz/apptivescript-funktionen): alle Funktionen je Typ
* [Berechnete Felder](/grids/berechnete-felder) · [Bedingte Sichtbarkeit](/seiten/sichtbarkeit) · [Eingabeblöcke](/seiten/eingabebloecke)
