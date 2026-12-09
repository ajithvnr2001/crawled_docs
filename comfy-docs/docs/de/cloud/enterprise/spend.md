---
url: https://docs.comfy.org/de/cloud/enterprise/spend/
title: Workspace-Ausgaben untersuchen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:58.946920+00:00
---

# Workspace-Ausgaben untersuchen - ComfyUI

> Source: https://docs.comfy.org/de/cloud/enterprise/spend/

## Auf dieser Seite

Nach oben

  * Den Zeitraum der Änderung finden
  * Produkt und Modell identifizieren
  * Verbrauch einem Mitglied, einem Deployment oder einem API-Schlüssel zuordnen
  * Prüfen, welche Daten erfasst werden



Enterprise

# Workspace-Ausgaben untersuchen

Seite kopierenSeite kopieren

Verfolgen Sie Änderungen beim Credit-Verbrauch bis zu Mitglied, Modell, Deployment oder API-Schlüssel im Usage-Dashboard der Developer Platform.

Seite kopierenSeite kopieren

## Den Zeitraum der Änderung finden

Öffnen Sie **Usage** auf der Developer Platform, wählen Sie den Workspace Ihres Teams aus und wählen Sie **All credit usage**. Verwenden Sie ein Konto eines Workspace-Inhabers, um die Ausgaben über alle Mitglieder hinweg zu untersuchen. Ein Mitglied mit Zugriff nur auf die eigenen Ausgaben sieht eine persönliche Aufschlüsselung.

  1. Wählen Sie einen Datumsbereich aus, der die Erhöhung enthält. Wählen Sie beispielsweise **7d** , wenn Ihnen diese Woche eine Änderung aufgefallen ist.
  2. Lesen Sie **Spend over time** , um den Tag zu finden, an dem die Erhöhung begonnen hat. Prüfen Sie die Aktualisierungszeit, bevor Sie die heutigen Zahlen untersuchen. Bei einem Zeitraum, der mit **In progress** markiert ist, kann weiterhin Nutzung anfallen.
  3. Wählen Sie einen benutzerdefinierten Zeitraum um die Tage herum aus, die Sie untersuchen möchten. Zeiträume verwenden UTC. Behalten Sie Zeitraum und Einheit bei, während Sie zwischen den Aufschlüsselungen wechseln.

![Der Prototyp des Usage-Dashboards mit ausgewähltem Member. Spend over time schlüsselt die Tagessumme nach Person auf.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/usage-spend-over-time.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=f7663bbac7c3cb8ebff0d7d8c294e569)

## Produkt und Modell identifizieren

Wählen Sie **Product line**. Die Tabelle zeigt, wie sich die Ausgaben des Workspace auf die Produkte verteilen. Vergleichen Sie jede Zeile mit dem vorherigen Zeitraum. Der größte Anstieg kann zu einem anderen Produkt gehören als dem mit den höchsten Gesamtausgaben. Erweitern Sie die Produktlinie, die gewachsen ist. Bei der Nutzung von Partnermodellen zeigen die Modellzeilen dieser Produktlinie, welches Modell die meisten Credits beigetragen hat. Um dieses Modell weiter zu untersuchen, öffnen Sie **All product lines** , wählen Sie die Produktlinie und dann das Modell aus. Ihr Diagramm und Ihre Tabelle zeigen nun diese Auswahl.

## Verbrauch einem Mitglied, einem Deployment oder einem API-Schlüssel zuordnen

  * **Mitglied** beantwortet die Frage „Wessen Nutzung hat sich geändert?“. Erweitern Sie die Zeile eines Mitglieds, um die zugehörigen Quellen zu sehen. Um ein Mitglied ausgewählt zu lassen, während Sie andere Aufschlüsselungen vergleichen, wählen Sie diese Person unter **All members** aus.
  * **Quelle** beantwortet die Frage „Wie wurde die Arbeit ausgeführt?“. Mit **All sources** wählen Sie ein bestimmtes Deployment oder einen API-Schlüssel aus. Erweitern Sie die Zeile einer Quelle, um ihre Produktlinien zu sehen. **Angemeldet** kennzeichnet die Nutzung aus einer angemeldeten Sitzung.
  * **Filter löschen** bringt Sie zurück zum vollständigen Workspace für die ausgewählten Daten. Die Aufschlüsselungen beschreiben denselben Verbrauch aus unterschiedlichen Blickwinkeln. Würde man ihre Summen addieren, würde dieselbe Nutzung mehrfach gezählt.

![Verbrauch nach Mitglied im Dashboard-Prototyp, mit Credits, Veränderung gegenüber dem vorherigen Zeitraum und Anteil am Verbrauch des Workspace.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/usage-spend-by-member.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=c2ac41dd78acf35d78bfefeac60fc6e6) Im obigen Beispiel hat Ava die meisten Credits verbraucht (1,749), aber ihr Verbrauch blieb unverändert. Carla verbrauchte 1,507 Credits, ein Plus von 95 %. Um den Anstieg zu untersuchen, beginnen Sie mit Carla und vergleichen Sie ihre Quellen für dieselben Daten. Wenn zum Beispiel der Verbrauch von Partner-Modellen während einer Lieferwoche gestiegen ist, wählen Sie das Modell, das zugelegt hat, und wechseln Sie dann zu **Source**. Wenn ein API-Schlüssel den größten Teil des Anstiegs ausmacht, notieren Sie den angezeigten Namen des Schlüssels, das Modell, die Daten und die Credits. Damit erhält der Inhaber der Integration ein konkretes Ausführungsfenster, das er prüfen kann.

## Prüfen, welche Daten erfasst werden

Die Seite zeigt, wann die detaillierte Aufzeichnung für Ihren Workspace begonnen hat. Frühere Kosten können zusammen in einer Zeile **VOR** erscheinen. Wählen Sie einen Zeitraum, der am oder nach dem angezeigten Datum beginnt, um Mitglieder, Quellen und Modelle aufzuschlüsseln. Wenn auf der Seite angegeben wird, dass die Zuordnung zu Mitgliedern oder Quellen nicht verfügbar ist, verwenden Sie für diesen Zeitraum die Produktaufschlüsselung. Um Ihre Ergebnisse weiterzugeben, wählen Sie **Export CSV**. Prüfen Sie im Exportdialog Datumsbereich, Aufteilung und Filter, bevor Sie herunterladen. Um künftige Ausgaben einem monatlichen Betrag gegenüberzustellen, [legen Sie ein Workspace-Budget fest](https://docs.comfy.org/de/cloud/enterprise/budgets).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/cloud/enterprise/spend.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/cloud/enterprise/spend)

[Budgets und Warnungen](https://docs.comfy.org/de/cloud/enterprise/budgets)[Text zu Bild](https://docs.comfy.org/de/tutorials/basic/text-to-image)
