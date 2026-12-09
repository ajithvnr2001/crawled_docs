---
url: https://docs.comfy.org/de/cloud/enterprise/budgets/
title: Workspace-Budgets, Warnungen und harte Obergrenzen festlegen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:59.246106+00:00
---

# Workspace-Budgets, Warnungen und harte Obergrenzen festlegen - ComfyUI

> Source: https://docs.comfy.org/de/cloud/enterprise/budgets/

## Auf dieser Seite

Nach oben

  * Festlegen, was erfasst wird
  * Monatliches Budget erstellen
  * Eine Warnung lesen
  * Hartes Limit erzwingen
    * Was beim Erreichen des Limits geschieht
    * Arbeit nach einem harten Limit fortsetzen
  * Budget überprüfen oder ändern



Enterprise

# Workspace-Budgets, Warnungen und harte Obergrenzen festlegen

Seite kopierenSeite kopieren

Legen Sie ein monatliches Credit-Budget für Workspace, Mitglied oder API-Schlüssel fest, prüfen Sie Warnungen und wie harte Obergrenzen die Arbeit stoppen.

Seite kopierenSeite kopieren

## Festlegen, was erfasst wird

Ein Workspace-Budget erfasst die Credits, die jeden Monat verbraucht werden. Es sendet Warnungen, wenn sich die Ausgaben dem von Ihnen festgelegten Betrag nähern. Mit **Send alerts only** läuft die Arbeit auch bei 100 % weiter.

  * Wählen Sie **Workspace** , um die Ausgaben des gesamten Teams zu erfassen, einschließlich der Arbeit, die über API-Schlüssel ausgeführt wird.
  * Wählen Sie **Member** , um zu erfassen, was eine Person im angemeldeten Zustand ausgibt. Über einen API-Schlüssel abgerechnete Beträge werden dem Schlüssel zugeordnet, auch wenn dieses Mitglied ihn erstellt hat.
  * Wählen Sie **API key** , um die Ausgaben einer einzelnen Integration zu erfassen, etwa eines Entwicklungsschlüssels. Die Inhaber des Workspace erhalten die Warnungen für diesen Schlüssel.

Verwenden Sie ein Inhaberkonto in einem aktiven kostenpflichtigen Workspace, um Budgets zu erstellen oder zu ändern. Mitglieder können ihr eigenes Mitgliedsbudget einsehen. ![Die Zeilen für Workspace- und Mitgliedsbudget zeigen die jeweils verbrauchten Credits im Verhältnis zum Limit.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/budget-rows.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=914bbad3db111ab5432bf47115b2444e)

## Benötigen Sie spezifischere Budgetsteuerungen?

Sprechen Sie mit dem Comfy-Enterprise-Team über Budgetsteuerungen, die über Workspace-, Mitglieder- und API-Schlüssel-Budgets hinausgehen.

Enterprise kontaktieren

## Monatliches Budget erstellen

  1. Öffnen Sie **Budgets** auf der Developer Platform. Sie erreichen die Seite auch über **Einstellungen** → **Abrechnung** → **Budgets**. Prüfen Sie den aktiven Workspace.
  2. Klicken Sie unter **Spending controls** auf **Add Budget**.
  3. Wählen Sie unter **Applies to** den Bereich aus, den Sie erfassen möchten. Wählen Sie für ein API-Key-Budget den Schlüssel aus. Wählen Sie für ein Mitgliederbudget eine oder mehrere Personen aus. Bei mehreren Personen erhält jede Person ein eigenes Budget über den von Ihnen eingegebenen Betrag.
  4. Geben Sie in **Spend limit** eine ganze Zahl von Credits größer als null ein. Klicken Sie auf **Save budget**.
  5. Suchen Sie die neue Zeile und öffnen Sie **View Details**. Prüfen Sie das Limit, **Usage period** , das Datum der Zurücksetzung und **Usage alerts**. Die Ausgaben gegenüber dem Budget werden monatlich zurückgesetzt:
     * **Monthly plans** werden am Abrechnungsdatum zurückgesetzt. Ein Workspace, der am 11. November einen Monatsplan abgeschlossen hat, wird beispielsweise am 11. Dezember zurückgesetzt.
     * **Yearly plans** werden am monatlichen Jahrestag des Abonnementstarts zurückgesetzt. Ein Jahresplan, der am 14. März begonnen hat, hat beispielsweise Budgetmonate, die vom 14. bis zum 14. laufen (UTC). Der letzte Budgetmonat endet mit dem Ende der jährlichen Laufzeit.

![Neues Budget im Comfy-Figma-Design hinzufügen. Die Option Workspace und das Feld Spend limit werden angezeigt.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/add-budget.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=e13a3acab298f03a84b437d2078ffda0) Ein Workspace-Budget von 10.000 Credits mit den Standardwarnungen bei 50 %, 80 % und 100 % löst beispielsweise Benachrichtigungen aus, wenn die Ausgaben 5.000, 8.000 und 10.000 Credits erreichen. Neue Budgets verwenden automatisch die Standardwarnstufen. Die Stufen eines bestehenden Budgets können Sie in dessen Details nachlesen.

## Eine Warnung lesen

E-Mails zu Workspace- und API-Schlüssel-Budgets gehen an die Workspace-Eigentümer. Ein Budget für Mitglieder benachrichtigt zusätzlich das betroffene Mitglied. Das Banner auf der Registerkarte **Budgets** zeigt die überschrittene Schwelle und die im Verhältnis zum Limit verbrauchten Credits. Prüfen Sie den Nutzungszeitraum und den Aktualisierungszeitpunkt, wenn Sie eine E-Mail mit dem aktuellen Guthaben abgleichen. Auf der Registerkarte **Budgets** eines Mitglieds zeigt **Alert levels** jede Schwelle, ob sie überschritten wurde und den E-Mail-Status. Der Status **Email sent** in der Zeile erfasst diese Benachrichtigung getrennt von der Überschreitung der Schwelle. Um die Aktivität hinter einem Anstieg zu ermitteln, [untersuchen Sie die Workspace-Ausgaben](https://docs.comfy.org/de/cloud/enterprise/spend).

## Hartes Limit erzwingen

Ein berechtigter Inhaber eines Enterprise-Workspace kann **Budgets** öffnen, ein Budget hinzufügen oder ein vorhandenes bearbeiten und ein **Spend limit** eingeben. Wählen Sie unter **When the budget is used up** die Option **Stop new work** und speichern Sie. **Send alerts only** ist die Standardeinstellung. Wenn **Stop new work** fehlt oder gesperrt ist, wenden Sie sich an Ihr Comfy-Accountteam, um die Verfügbarkeit zu klären. ![Einstellung für das harte Limit im Comfy-Figma-Design, mit ausgewähltem Stop new work.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/hard-cap-setting.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=eebc65c45373d73d955545449eec34de)

### Was beim Erreichen des Limits geschieht

  * **Neue Läufe.** Comfy lehnt das Absenden ab, wenn ein zutreffendes hartes Budget erschöpft ist. Ein Workspace-Limit gilt für den gesamten Workspace. Ein Limit für einen API-Schlüssel kann diese Integration blockieren, während andere Schlüssel weiter funktionieren. Der Inhaber kann die blockierenden Budgets und Beträge sehen. Ein Mitglied sieht, welche Art von Budget den Lauf blockiert hat und wann es zurückgesetzt wird.
  * **Aufträge in der Warteschlange.** Comfy prüft erneut, bevor ein Auftrag gestartet wird. Ein Auftrag, der vor dem Erreichen des Limits eingereicht wurde, kann in der Warteschlange ausgesetzt werden.
  * **Laufende Aufträge.** Ein Auftrag, der bereits ausgeführt wird, kann fertiggestellt werden. Wenn er einen kostenpflichtigen Partner-Node erreicht, der mehr des erschöpften Budgets benötigt, kann dieser Aufruf abgelehnt werden und der Auftrag kann an diesem Node fehlschlagen. Prüfen Sie den Auftragsstatus. E-Mails zu Schwellenwerten melden die Budgetnutzung; eine separate E-Mail für jeden gestoppten Auftrag ist derzeit nicht verfügbar.
  * **Benutzerdefinierte Bereitstellungen.** Wenn Bereitstellungslimits aktiviert sind, pausiert ein Bereitstellungslimit die betroffene Bereitstellung. Ein erschöpftes Workspace-Limit kann alle zugehörigen Bereitstellungen pausieren. Die Nutzung von Bereitstellungen wird stündlich gemeldet, sodass bis zu eine zusätzliche Stunde Nutzung anfallen kann, bevor eine Bereitstellung pausiert.



### Arbeit nach einem harten Limit fortsetzen

  1. Öffnen Sie **Budgets** und prüfen Sie das blockierende Limit und das Rücksetzungsdatum. Ein Inhaber kann das Limit über die aktuelle Ausgabensumme anheben, oder Sie warten auf den nächsten Zeitraum. Wenn mehrere harte Budgets gelten, muss jedes die Arbeit zulassen. Der Kauf zusätzlicher Credits oder das Aktivieren der automatischen Aufladung lässt diese Limits unverändert bestehen.
  2. Bei einer abgelehnten Einreichung senden Sie den Lauf erneut ab. Bei einem ausgesetzten Auftrag öffnen Sie die Auftragswarteschlange und wählen **Resume**. Um mehrere geeignete Aufträge freizugeben, verwenden Sie **Resume all** auf der Registerkarte **Budgets** , falls verfügbar, und bestätigen Sie. Dies kann Aufträge anderer Mitglieder einschließen. Prüfen Sie das Ergebnis für Aufträge, die weiterhin ausgesetzt sind. Das Anheben eines Limits oder das Erreichen des Rücksetzungsdatums setzt Aufträge nicht automatisch fort.
  3. Bei einem fehlgeschlagenen Lauf senden Sie einen neuen Lauf ab, sobald das Budget ihn zulässt. Bei einer pausierten Bereitstellung starten Sie diese erneut über die Bereitstellungsseite.

Wenn Comfy meldet, dass das Budget vorübergehend nicht geprüft werden kann, warten Sie die angegebene Zeit für einen erneuten Versuch ab und versuchen Sie es erneut. Diese Meldung bedeutet nicht, dass Sie das Budget aufgebraucht haben.

## Budget überprüfen oder ändern

Öffnen Sie **View Details** in der Zeile des Budgets. Unter **History** werden Änderungen mit den neuesten zuerst angezeigt, zusammen mit der Person oder dem System, die bzw. das sie vorgenommen hat. Bei einer Änderung des Limits werden der vorherige und der neue Betrag angezeigt. ![Zwei Limitänderungen im Bereich History. Jeder Eintrag zeigt das vorherige und das neue Credit-Limit.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/budget-history.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=dc24f907b2e4097ab48b9a35376c0ea1) Um den Betrag zu ändern, öffnen Sie das Menü **…** der Zeile, wählen Sie **Edit** , geben Sie das neue **Spend limit** ein und wählen Sie **Save changes**. Wenn Sie dieses Budget nicht mehr verfolgen und seine Warnungen nicht mehr senden möchten, wählen Sie **Delete** im selben Menü und bestätigen Sie.

Budget-Warnungen erfassen den Credit-Verbrauch. Die automatische Aufladung kauft Credits, wenn das verfügbare Guthaben unter Ihren Nachfüllschwellenwert fällt. Ein Warnungsbudget kann 100 % erreichen, während die automatische Aufladung weiterhin Credits kauft. Legen Sie das monatliche Aufladungslimit in Ihren Abrechnungseinstellungen fest, wenn Sie auch automatische Käufe begrenzen möchten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/cloud/enterprise/budgets.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/cloud/enterprise/budgets)

[Single Sign-on](https://docs.comfy.org/de/cloud/enterprise/sso)[Workspace-Ausgaben](https://docs.comfy.org/de/cloud/enterprise/spend)
