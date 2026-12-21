---
url: https://docs.apptivegrid.de/en/seiten/sichtbarkeit.md
description: Show and hide blocks, tabs and steps depending on what is entered on the page.
---

# Conditional visibility

With visibility rules a page reacts to what someone enters: follow-up questions appear only when needed, extra fields only for the people they concern. Pages stay short, and nobody has to skip fields that don't apply to them.

A rule can be set for a single block, for a whole [layout](/en/seiten/layout-bloecke) and for individual tabs and steps.

::: tip Depends on your plan
The interface says: *Visibility rules are available on the Pro plan and higher.* Existing rules keep working and stay listed in the overview. → [Space settings](/en/spaces/einstellungen)
:::

## Creating a rule

1. In the editor, open the block's menu and choose **Show when…**. **Visibility** opens.
2. Under **Show this block when**, choose a **Field**, a **Condition** and, where needed, a **Value**. You pick the field by the label of the input.
3. Save.

For a tab or step, you find **Show when…** in the menu of the open tab or step. Once a rule exists there, the entry reads **Edit rule…**.

**Always show** takes the rule back.

![The Visibility dialog with the rule email is not empty](/screenshots/en/seiten/sichtbarkeit/bedingung.webp)

## Combining several rules

Use **Add rule** to add further rules. Above them you decide how they work together:

| Choice | The block appears when |
|---|---|
| **all of these rules apply** | every single rule is met |
| **any of these rules applies** | at least one rule is met |

The combination applies to all rules of a block together.

## Available conditions

Which conditions are offered depends on the kind of input:

| Input | Conditions |
|---|---|
| Text | **is**, **is not**, **contains**, **is empty**, **is not empty** |
| Number | additionally **is greater than**, **is less than** |
| Date, date and time | additionally **is after**, **is before** |
| Checkmark, decision | **is true**, **is false**, **is**, **is not**, **is empty**, **is not empty** |
| Single select | **is**, **is not**, **is empty**, **is not empty**, with the options as value |
| Multi select | **contains**, **is empty**, **is not empty** |
| all others | **is empty**, **is not empty** |

## Feedback in the editor

You see what a rule does while setting it up:

* *With the current inputs this block is shown.* or *… hidden.* in the dialog itself. While a rule is incomplete it reads: *Complete every rule to see whether the block is shown.*
* Tabs and steps with a rule carry the **Conditional** badge. The open tab or step states the rule in words: *Shown when …*

::: tip Try it out in the editor
Enter test values in the editor and open the rule again. That way you check both cases without publishing the page.
:::

## All rules of a page at a glance

In the page's menu, **Visibility rules…** opens an overview of every rule. Each row shows:

| Column | Content |
|---|---|
| **What** | the block, tab or step |
| **Shown when** | the rule in words |
| **Now** | *shown*, *hidden* or *shown, parent hidden*, using the values currently entered in the editor |
| **Actions** | **Edit** and **Remove** |

With **Add rule for** you also create new rules from here. On larger pages this is the quickest way to see what depends on what.

## Showing and hiding entire sections

Set the rule on a [layout](/en/seiten/layout-bloecke), a tab or a step, and its whole content appears or disappears together.

::: tip Use a layout as a container
If five fields should appear together, put them in a layout and set the rule on it **once**. That is clearer and easier to change than five separate rules.
:::

Inputs in a hidden section are neither checked nor submitted. A required field in a hidden step therefore holds nobody up.

## Typical uses

| Goal | Rule |
|---|---|
| Follow-up only on rejection | *Decision* **is false** |
| Extra fields only for "Other" | *Category* **is** *Other* |
| Follow-up on a low rating | *Rating* **is less than** *3* |
| Details only when provided | *Order number* **is not empty** |
| Note for a short-notice date | *Preferred date* **is before** a date |

::: tip Short pages through conditional fields
Show a few fields first and reveal more only when needed. That makes filling in easier, especially on mobile devices.
:::

## Editing as an expression

For cases beyond the rules, switch to [ApptiveScript](/en/apptivescript/schreibweise) with **Edit as expression**. The placeholder shows the syntax:

```
formValues.get('key').isEqualTo('value')
```

Access goes through the input's **input key**, not its label. The expression must result in a truth value. **Back to rules** returns to the selection as long as the expression can be shown as rules.

More on this: [Referencing values](/en/apptivescript/werte-referenzieren) and the [function reference](/en/referenz/apptivescript-funktionen).

::: tip Keep an eye on input keys
Rules and expressions refer to the input key. In the page's menu, **Input keys…** shows all keys at a glance. If you change a key later, adjust the rules that use it. → [Input blocks](/en/seiten/eingabebloecke)
:::

::: warning When a block always appears
If a hand-written expression cannot be evaluated, the block stays visible. Check the syntax and the input keys used.
:::

## Good to know

* **Visibility is not access protection.** A rule controls what is displayed. To keep someone from seeing something, use [access restrictions](/en/zusammenarbeit/zugriff-beschraenken).
* **HTML blocks as a whole.** The rule applies to the [HTML block](/en/seiten/html-bloecke) as a whole, not to parts within it.
* **One combination per block.** "All" and "any" cannot be mixed within the rules. For that there is the expression with `logicalAnd` and `logicalOr`.

## Next

* [Input blocks](/en/seiten/eingabebloecke)
* [Layout blocks](/en/seiten/layout-bloecke)
* [Creating and editing a page](/en/seiten/seite-erstellen)
