---
url: https://docs.comfy.org/de/development/deploy/cloud-usage/
title: Nutzung und Limits - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.831330+00:00
---

# Nutzung und Limits - ComfyUI

> Source: https://docs.comfy.org/de/development/deploy/cloud-usage/

## Auf dieser Seite

Nach oben

  * Credits und Nutzung
  * Parallelitätslimits
    * Parallelität bei benutzerdefinierten Build-Deployments
  * Limits für Laufzeit und Warteschlange
  * Abrechnung für Deployments
    * Fallen Kosten für die Speicherung nicht deployter Builds an?
    * Wie werden Always-warm-Worker abgerechnet?
  * Bestehende v1-Integrationen
  * Nächste Schritte



Comfy Cloud

# Nutzung und Limits

Seite kopierenSeite kopieren

Credits, parallele Aufträge, Laufzeitlimits und die Abrechnung von GPU-Zeit und Modellspeicher bei benutzerdefinierten Build-Deployments.

Seite kopierenSeite kopieren

Workflows, die über die Comfy Cloud API übermittelt werden, nutzen dieselben Credits und Parallelitätslimits wie andere Cloud-Workflows. Aufträge in einer benutzerdefinierten Build-Bereitstellung haben ihre eigenen Parallelitäts- und Laufzeitlimits. Weitere Informationen finden Sie unter Parallelität bei benutzerdefinierten Build-Bereitstellungen.

## Credits und Nutzung

API-Anfragen greifen auf dieselbe monatliche Credit-Zuweisung zurück wie die Comfy Cloud Web-UI. Es gibt keinen separaten API-Credit-Pool. Die in jedem Tarif enthaltenen Credits, Aufladeoptionen und Laufzeitbeschränkungen pro Workflow gelten für API-Aufträge genauso wie für UI-Aufträge. Die monatlichen Credit-Mengen und Aufladeoptionen finden Sie auf der [Preisseite](https://www.comfy.org/cloud/pricing?utm_source=docs&utm_campaign=cloud-api). Aufladungen können Sie über Ihr Konto-Dashboard erwerben.

## Parallelitätslimits

Sie können mehrere Workflows absenden, ohne auf den Abschluss vorheriger Aufträge zu warten. Aufträge laufen parallel, bis zum Limit Ihres Abonnement-Tarifs:

Plan| Gleichzeitige Workflows  
---|---  
Standard| 1  
Creator| 3  
Pro| 5  
  
Team-Tarife führen mehr gleichzeitige Workflows pro Mitglied aus als Pro. Informationen zur Parallelität Ihres Kontos finden Sie auf [platform.comfy.org](https://platform.comfy.org). Weitere Aufträge werden in die Warteschlange gestellt und ausgeführt, sobald Slots frei werden. Ist die Warteschlange voll, wiederholen die SDKs den Vorgang innerhalb eines begrenzten Budgets, bevor sie `QueueFull` auslösen. Bei Team- und Enterprise-Tarifen gilt die Parallelität pro Mitglied: Jedes Mitglied im Workspace hat sein eigenes Parallelitätslimit, sodass laufende Aufträge eines Mitglieds nie die eines anderen blockieren.

Mehr als einen Auftrag gleichzeitig auszuführen, wird nur über die API unterstützt. Die Comfy Cloud UI führt pro Person jeweils einen Workflow aus, und im Editor in die Warteschlange gestellte Workflows werden in ihrer Reihenfolge ausgeführt. Details zu den Abonnements finden Sie unter [Preispläne](https://www.comfy.org/cloud/pricing?utm_source=docs&utm_campaign=cloud-api).

### Parallelität bei benutzerdefinierten Build-Deployments

Aufträge, die auf einem [benutzerdefinierten Build-Deployment](https://docs.comfy.org/de/development/deploy/cloud-custom-builds) ausgeführt werden, zählen nicht zum Parallelitätslimit von Comfy Cloud. Jedes Deployment hat sein eigenes Limit:

Plan| Gleichzeitige Aufträge pro Deployment  
---|---  
Standard| 2  
Creator| 2  
Pro| 10  
Team| 20  
  
Die Laufzeitgrenzen der Comfy Cloud im nächsten Abschnitt gelten nicht für Deployment-Aufträge, sodass diese länger als 30 Minuten oder 1 Stunde laufen können. Deployment-Aufträge verbrauchen weiterhin Ihre Comfy Credits, wobei GPU-Zeit und Modellspeicher statt der Standard-Cloud-Nutzung abgerechnet werden. Siehe Deployment-Abrechnung.

## Limits für Laufzeit und Warteschlange

Jeder Cloud-Workflow hat eine maximale Laufzeit. Eine Aufgabe, die das Limit überschreitet, wird automatisch abgebrochen:

Tarif| Maximale Laufzeit  
---|---  
Standard| 30 Minuten  
Creator| 30 Minuten  
Pro| 1 Stunde  
  
Sie können bis zu 150 Workflows gleichzeitig in die Warteschlange einreihen. Bei den Tarifen Team und Enterprise gilt das Warteschlangenlimit pro Mitglied und Workspace: Jedes Mitglied erhält seine eigenen 150, nicht eine gemeinsame teamweite Warteschlange. Ein Mitglied, das an dieses Limit stößt, blockiert im Rahmen dieses Limits keine Einreichungen anderer Mitglieder. Um ein Parallelitätslimit für Team zu erhöhen, [kontaktieren Sie den Support](https://support.comfy.org/).

## Abrechnung für Deployments

Ein [Deployment](https://docs.comfy.org/de/development/serverless/overview) eines benutzerdefinierten Builds wird über Comfy Credits mit GPU-Zeit für seine Worker und Speicher für seine Modelle abgerechnet.

### Fallen Kosten für die Speicherung nicht deployter Builds an?

Nein. Builds und ihre Versionen werden kostenlos gespeichert. Die Speicherabrechnung beginnt mit dem Deployment:

  * Wenn Sie eine Version deployen, kopiert Comfy Cloud ihre Modelle auf Netzwerkspeicher, den die Worker des Deployments gemeinsam nutzen. Comfy Cloud berechnet den Speicher pro GB und Monat, solange ein Deployment des Builds in dieser Region existiert, auch während das Deployment gestoppt ist. Modelle, die eine Aufgabe aus Ihrer [Workspace-Bibliothek](https://docs.comfy.org/de/development/deploy/cloud-custom-builds#add-your-own-lora-or-model) verwendet, werden nicht dorthin kopiert. Der Worker lädt sie für die Aufgabe herunter. 
    * Modelle, die Sie [zu einem Deployment hinzufügen](https://docs.comfy.org/de/development/serverless/overview#add-a-model-to-a-running-deployment), werden ebenfalls dorthin kopiert und werden auf diesen Speicher angerechnet.
  * Der lokale Datenträger auf jedem Worker verursacht über den GPU-Preis hinaus keine zusätzlichen Kosten.
  * Wenn Sie ein Deployment löschen, wird dessen Compute freigegeben. Die Abrechnung des Netzwerkspeichers endet, wenn Sie das letzte Deployment löschen, das ihn verwendet.

Die Preise für Speicher und GPU finden Sie unter [**Limits**](https://platform.comfy.org/settings/limits) auf der Developer Platform. Prüfen Sie dort **Deployment pricing**. Das Panel **Estimated cost** im Deploy-Dialog zeigt außerdem die GPU-Zeit und den Modellspeicher eines Deployments.

### Wie werden Always-warm-Worker abgerechnet?

[Always-warm-Worker](https://docs.comfy.org/de/development/serverless/overview#worker-skalieren) (`--min` in comfy-cli) werden mit GPU-Zeit abgerechnet, solange sie laufen, unabhängig davon, ob sie Aufträge verarbeiten. Worker über dieser Anzahl, bis zu **Max workers** (`--max`), starten, wenn Aufträge eintreffen. Sie werden ab dem Moment ihres Starts mit GPU-Zeit abgerechnet, während ihrer Aufträge und für die Leerlaufzeit nach ihrem letzten Auftrag, bevor sie freigegeben werden. Standardmäßig bleibt ein Worker 3 Minuten nach seiner letzten Aufgabe aktiv. Sie können diese Zeit, von 30 Sekunden bis 20 Minuten, in **Keep worker up after a job** festlegen, wenn Sie das Deployment auf der Developer Platform erstellen. Mit `0` Always-warm-Workern endet die GPU-Abrechnung, sobald diese Leerlaufzeit abläuft und jeder Worker freigegeben ist. Die nächste Aufgabe wartet, während eine GPU startet. Wenn Ihr Workspace keine Credits mehr hat, werden seine Deployments gestoppt. Die GPU-Preise finden Sie unter [**Limits**](https://platform.comfy.org/settings/limits) auf der Developer Platform. Prüfen Sie dort **Deployment pricing**. Die Preise gelten pro Worker und pro Stunde Laufzeit.

## Bestehende v1-Integrationen

Die veraltete [v1 Cloud API](https://docs.comfy.org/de/development/cloud/overview) funktioniert ebenfalls mit Comfy Cloud. Verwenden Sie sie für bestehende Integrationen oder Cloud-Funktionen, die in [Comfy API v2](https://docs.comfy.org/de/api-reference/v2/overview) noch nicht verfügbar sind. Ausführbare Beispiele finden Sie in der veralteten [Cloud API-Referenz](https://docs.comfy.org/de/development/cloud/api-reference).

## Nächste Schritte

## Auf Comfy Cloud bereitstellen

Richten Sie das SDK ein und führen Sie Ihren ersten Cloud-Workflow aus.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/deploy/cloud-usage.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/deploy/cloud-usage)

[Stop a deployment](https://docs.comfy.org/de/api-reference/deploy/stop-a-deployment)[Hosting-Optionen](https://docs.comfy.org/de/development/deploy/self-hosting)
