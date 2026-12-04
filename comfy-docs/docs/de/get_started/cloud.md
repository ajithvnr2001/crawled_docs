---
url: https://docs.comfy.org/de/get_started/cloud/
title: Comfy Cloud: Offizielle ComfyUI-Cloud-Plattform mit RTX 6000 Pro - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:29.025248+00:00
---

# Comfy Cloud: Offizielle ComfyUI-Cloud-Plattform mit RTX 6000 Pro - ComfyUI

> Source: https://docs.comfy.org/de/get_started/cloud/

## Auf dieser Seite

Nach oben

  * Was ist Comfy Cloud?
    * Wichtige Funktionen
  * Cloud vs. lokal
    * Custom Nodes auf Comfy Cloud
  * Preise und Abonnement
    * Grenzen für die Parallelität
    * Grenzen für Laufzeit und Warteschlange
  * Firewall-Allowlist für Comfy Cloud
  * ComfyUI Cloud verwenden
  * Feedback
    * Comfy Cloud stoppen oder beenden
  * Häufig gestellte Fragen
  * Nächste Schritte



Lokal (Self-Hosted)

# Comfy Cloud: Offizielle ComfyUI-Cloud-Plattform mit RTX 6000 Pro

Seite kopierenSeite kopieren

Führen Sie ComfyUI-Workflows online mit Comfy Cloud aus, der offiziellen Cloud-Plattform mit NVIDIA RTX 6000 Pro GPUs. Keine lokale Installation erforderlich.

Seite kopierenSeite kopieren

## Auf Comfy Cloud zugreifen

Klicken Sie hier, um direkt auf ComfyUI Cloud zuzugreifen

## Was ist Comfy Cloud?

ComfyUI Cloud ist die Cloud-Version von ComfyUI mit denselben Funktionen wie die lokale Version. Alles ist vorinstalliert und sofort einsatzbereit.

### Wichtige Funktionen

## Keine Einrichtung nötig

Keine Installation erforderlich. Alle Modelle und Custom Nodes sind vorinstalliert und sofort einsatzbereit

## Leistungsstarke GPUs

Führen Sie Workflows schnell auf unseren leistungsstarken Server-GPUs aus, ohne eigene Hardware zu benötigen

## Immer aktuell

Bleibt automatisch auf dem neuesten Stand der ComfyUI-Releases und -Funktionen

## Überall verfügbar

Nutzen Sie ComfyUI von jedem Gerät mit Internetverbindung - keine lokale Installation nötig

## Zusammenarbeit im Team

Erstellen Sie Team-Arbeitsbereiche, um mit Ihren Teammitgliedern zusammenzuarbeiten. Teilen Sie Abonnements, Credits und Workflows.

## Cloud vs. lokal

ComfyUI bietet sowohl eine offizielle Cloud-Version, [Comfy Cloud](https://comfy.org/cloud), als auch eine selbst gehostete Open-Source-Version. Wenn Sie über eine leistungsstarke GPU verfügen, ist der lokale Betrieb von ComfyUI eine gute Option. Die Cloud-Version hingegen ist ein Online-Dienst, der sofort einsatzbereit ist: URL öffnen, keine Installation und keine Einrichtung erforderlich.

Kategorie| Comfy Cloud| Selbst gehostet (lokales ComfyUI)  
---|---|---  
**Kosten**|  Kostenloser Tarif und kostenpflichtige Abonnement-Pläne| Kostenlos  
**GPU**|  Leistungsstarke Blackwell RTX 6000 Pro| Sie bringen Ihre eigene GPU mit  
**Technisches Wissen**|  Keine technischen Kenntnisse erforderlich.| Desktop- und Portable-Versionen bieten Ihnen einen einfachen Einstieg, bei der Installation von Custom Nodes und lokalen Installationsproblemen müssen Sie jedoch selbst Fehlerbehebung betreiben.  
**Custom Nodes**|  Verwenden Sie vorinstallierte Custom Nodes und machen Sie sich keine Gedanken über Kompatibilitätsprobleme, oder fügen Sie eigene mit [Custom Builds](https://docs.comfy.org/de/development/deploy/cloud-custom-builds) hinzu.| Installieren Sie beliebige Custom Nodes, Sie müssen diese aber selbst verwalten.  
**Modelle**|  Verwenden Sie vorinstallierte Modelle. Importieren Sie Modelle von Civitai und Hugging Face.| Verwenden Sie beliebige Modelle, Sie müssen sie jedoch zuerst herunterladen.  
**Wichtige Unterschiede**|  Einfache Einarbeitung Ihres Teams mit [Workspaces](https://docs.comfy.org/de/cloud/workspace)| Funktioniert offline und ist unbegrenzt anpassbar  
**Loslegen**| [Run ComfyUI Cloud](https://comfy.org/cloud)| [ComfyUI lokal installieren](https://docs.comfy.org/de/installation/system_requirements)  
  
### Custom Nodes auf Comfy Cloud

Comfy Cloud führt einen festen Satz von Custom Nodes aus, die Comfy pflegt. Ein Workflow, der von einem Pack abhängt, das Cloud nicht enthält, läuft daher nicht unverändert. Comfy Cloud kennzeichnet die Nodes, die nicht ausgeführt werden können, an zwei Stellen: Sie werden auf dem Canvas markiert, und der Tab Issues der [rechten Seitenleiste](https://docs.comfy.org/de/interface/right-side-panel) listet sie unter **Unsupported Node Packs** auf. Diese Nodes werden automatisch gemeldet, damit die Packs für die Cloud-Unterstützung priorisiert werden können. Um den Workflow auszuführen, ersetzen Sie diese Nodes durch unterstützte Nodes, packen Sie die benötigten Packs in einen Custom Build oder öffnen Sie ihn in einer lokalen ComfyUI-Installation.

## Eigene Custom Nodes mit Custom Builds ausführen

Packen Sie Ihre Custom Nodes, LoRAs und Modelle in einen Build und führen Sie Ihre Workflows damit im Comfy Cloud-Editor aus.

## Preise und Abonnement

## Preise ansehen

Preise und Abonnementoptionen für Comfy Cloud ansehen

### Grenzen für die Parallelität

Die Comfy Cloud UI unterstützt nicht das gleichzeitige Ausführen von mehr als einem Workflow. Jede Person kann im Editor jeweils einen Workflow ausführen; weitere Workflows warten in der Warteschlange und werden nacheinander ausgeführt. Mehrere Aufträge parallel auszuführen wird nur unterstützt, wenn Sie Workflows über die API absenden, was ein kostenpflichtiges Abonnement erfordert. Details finden Sie unter [Grenzen für die Parallelität](https://docs.comfy.org/de/development/deploy/cloud-usage#parallelit%C3%A4tslimits) in der Entwicklerdokumentation. Bei den Tarifen Team und Enterprise gilt die Parallelität pro Mitglied: Jedes Mitglied im Workspace hat seine eigene Parallelität, sodass die laufenden Workflows eines Mitglieds nie die eines anderen blockieren. Aufträge auf einer Bereitstellung mit [Custom Build](https://docs.comfy.org/de/development/deploy/cloud-custom-builds) haben ihre eigenen Grenzen und zählen nicht zu Ihrer Cloud-Parallelität. Siehe [Parallelität bei Custom-Build-Bereitstellungen](https://docs.comfy.org/de/development/deploy/cloud-usage#parallelit%C3%A4t-bei-benutzerdefinierten-build-deployments).

### Grenzen für Laufzeit und Warteschlange

Jeder Standard-Cloud-Workflow hat eine maximale Laufzeit, und eine Aufgabe, die diese überschreitet, wird automatisch abgebrochen. Diese Obergrenzen gelten nicht für Aufträge auf einer Bereitstellung mit [Custom Build](https://docs.comfy.org/de/development/deploy/cloud-custom-builds).

Tarif| Maximale Laufzeit  
---|---  
Standard| 30 Minuten  
Creator| 30 Minuten  
Pro| 1 Stunde  
  
Bis zu 150 Workflows können gleichzeitig in der Warteschlange warten. Unter [Grenzen für Laufzeit und Warteschlange](https://docs.comfy.org/de/development/deploy/cloud-usage#limits-f%C3%BCr-laufzeit-und-warteschlange) erfahren Sie, wie sich die Warteschlange verhält, wenn sie voll ist.

## Firewall-Allowlist für Comfy Cloud

Erlauben Sie ausgehenden HTTPS- und WebSocket-Datenverkehr über TCP 443 zu:

  * **App:** `cloud.comfy.org`, `api.comfy.org`, `cdn.comfy.org`
  * **Uploads und Ausgänge:** `comfy-hub-assets.comfy.org`, `storage.googleapis.com`
  * **Anmeldung:** `dreamboothy.firebaseapp.com`, `identitytoolkit.googleapis.com`, `securetoken.googleapis.com`, `apis.google.com`, `challenges.cloudflare.com`
  * **Weitere Funktionen:** `registry.comfy.org`, `*.algolia.net`, `media.comfy.org`



## ComfyUI Cloud verwenden

Die Verwendung von ComfyUI Cloud ist im Wesentlichen dieselbe wie die Verwendung Ihres lokalen ComfyUI. Wenn Sie ComfyUI zum ersten Mal verwenden, finden Sie hier einige kurze Tipps für den Einstieg:

1

Vorlage auswählen

Klicken Sie auf das Vorlagen-Symbol in der linken Seitenleiste, um die verfügbaren Workflows zu durchsuchen.![Vorlage für Workflow öffnen](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/open_template.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=a32875bb4e6d1c92ea4f893831aff925)

2

Workflow auswählen, den Sie ausführen möchten

Klicken Sie auf die Vorlage, die Sie ausführen möchten.![Workflow-Vorlage auswählen](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/template_library.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=b16043c4ad9372834eb7fe49c1180eee)

3

Eingänge der Vorlage aktualisieren

  1. Da in der Cloud-Version alle Modelle vorinstalliert sind, können alle Vorlagen direkt nach dem Laden ausgeführt werden.
  2. Wenn Sie Änderungen vornehmen möchten, müssen Sie nur Bildeingänge oder Text-Prompts angeben. Prüfen Sie den Node `Load Image` oder den Node `CLIP Text Encode`. ![Eingänge prüfen](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/workflow_input_or_loader.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=56ca79d24c79e666146c927263c96e99)



4

Führen Sie Ihren Workflow aus

Wenn alles korrekt ist, klicken Sie auf das Symbol „Run“ oder verwenden Sie die Tastenkombination „Ctrl + Enter“, um den Workflow auszuführen.![Workflow ausführen](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/workflow_run_workflow.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=546f1e0003941deba2006a36d8f9ed34)

5

Ausgabe ansehen

Nach dem Klick auf Run beginnt unser Dienst damit, eine Maschine für Ihren Workflow zuzuweisen. Den Ausführungsstatus des jeweiligen Workflows können Sie im Queue-Panel prüfen.![Warteschlange anzeigen](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/workflow_check_queue.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=4ac366407cf13fa84e55ef7948cff36e)

6

Inhalte lokal speichern

Nach Abschluss der Workflow-Ausführung können Sie die generierten Inhalte lokal speichern. Je nach Asset-Typ gehen Sie beim Speichern so vor:

  * Bilder speichern

  * Videos speichern

  * Audio speichern

  * 3D-Assets speichern




Klicken Sie im Queue-Panel oder am Node zum Speichern von Bildern mit der rechten Maustaste auf das generierte Bild und wählen Sie „Save image“, um das Bild lokal zu speichern.![Bild-Assets speichern](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_image_assets.jpg?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=a15e70a3649537fb8c6adc50689dfbe7)

Im Queue-Panel oder am Node zum Speichern von Videos:

  1. Klicken Sie auf die drei Punkte der Player-Komponente des Browsers, um das Menü zu öffnen
  2. Wählen Sie „Download“, um das Video lokal zu speichern. ![Video-Assets speichern](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_video_assets.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=2c987025c1c25e954a3065775ef5223d)



Im Queue-Panel oder am Node zum Speichern von Audio:

  1. Klicken Sie auf die drei Punkte der Player-Komponente des Browsers, um das Menü zu öffnen
  2. Wählen Sie „Download“, um die Audiodatei lokal zu speichern. ![Audio-Assets speichern](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_audio_assets.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=8d876d9c3b89b2ae9f1e84ba8b3e9887)



Wählen Sie im Menü des 3D-Browser-Nodes die Option „Exportieren“, wählen Sie das gewünschte Format, und die 3D-Datei wird lokal gespeichert.![3D-Assets speichern](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_3d_assets.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=5e121107826658a3e1725b8d9840d94b)

## Feedback

Wenn Sie Anmerkungen oder Vorschläge haben oder auf Probleme stoßen, klicken Sie einfach auf das Symbol „Feedback“. Damit wird Ihr Feedback direkt an uns gesendet. ![Feedback](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/feedback.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=f1306e3587e441fc9964ffc0f9e4cc73)

### Comfy Cloud stoppen oder beenden

Für Cloud-Sitzungen werden Ihnen nur Kosten berechnet, solange die GPU aktiv läuft. Wenn Sie den Browser-Tab schließen, wird die Sitzung automatisch beendet. Sie können sie jederzeit schließen, genau wie einen normalen Browser-Tab.

## Häufig gestellte Fragen

## Häufig gestellte Fragen anzeigen

Sehen Sie sich häufig gestellte Fragen und Antworten zu Comfy Cloud an, einschließlich Preisen, Funktionen, Einschränkungen und mehr

## Nächste Schritte

## Cloud API

Workflows programmatisch über die Cloud API ausführen

## Tutorials

Entdecken Sie Tutorials, um ComfyUI-Workflows kennenzulernen

## Support

Treten Sie unserer Discord-Community bei, um Hilfe zu erhalten

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/get_started/cloud.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/get_started/cloud)

[FAQ](https://docs.comfy.org/de/installation/desktop/faq)[Portable (Lokal)](https://docs.comfy.org/de/installation/comfyui_portable_windows)
