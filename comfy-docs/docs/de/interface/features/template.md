---
url: https://docs.comfy.org/de/interface/features/template/
title: Vorlagen - Integrierte Workflow-Vorlagen in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.015712+00:00
---

# Vorlagen - Integrierte Workflow-Vorlagen in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/interface/features/template/

## Auf dieser Seite

Nach oben

  * Vorlagen in ComfyUI öffnen
  * Vorlagen verwenden
    * Modelleinrichtung in der Desktop-App
    * Fehlende Modelle im Browser
  * Vorlagen aktualisieren
  * Vorlagen zum ComfyUI-Repository beitragen
  * Vorlagen für Custom Nodes
  * Vorlagen für Custom Nodes hinzufügen



Funktionskomponenten

# Vorlagen - Integrierte Workflow-Vorlagen in ComfyUI

Seite kopierenSeite kopieren

Entdecken Sie ComfyUI Workflow-Vorlagen: native Modell-Workflows, Custom-Node-Beispiele und Anleitungen zum Öffnen, Laden und Herunterladen benötigter Modelle.

Seite kopierenSeite kopieren

Workflow Templates ist der Browser für die von ComfyUI nativ unterstützten Modell-Workflows sowie für einige Beispiel-Workflows aus Custom Nodes. In den Workflow Templates von ComfyUI finden Sie:

  * Nativ unterstützte Modell-Workflows
  * Beispiel-Workflows aus Custom Nodes

![Vorlage](https://mintcdn.com/dripart/EeFKEryMLH5667kk/images/interface/features/template/template_library.png?fit=max&auto=format&n=EeFKEryMLH5667kk&q=85&s=666049389fbe24cda29d1231ae6e4510)

## Vorlagen in ComfyUI öffnen

Klicken Sie auf das Symbol **Vorlagen** in der Seitenleiste, um die Workflow-Vorlagen zu öffnen. Sie können sie auch über das Menü **Workflow** → **Durchsuchen von Workflow-Vorlagen** öffnen. ![Vorlage](https://mintcdn.com/dripart/7m9lukFrTCZs7Mhj/images/interface/features/template/template.png?fit=max&auto=format&n=7m9lukFrTCZs7Mhj&q=85&s=36d5b46c782c6235ec56bfba9d1ff346)

## Vorlagen verwenden

  1. Vorlage laden: Klicken Sie auf eine beliebige Vorlage, um ihren Workflow zu laden.
  2. Modelle herunterladen: Beim Laden einer Vorlage prüft ComfyUI automatisch, ob alle erforderlichen Modelldateien vorhanden sind. Fehlt etwas, werden Sie aufgefordert, die Modelle herunterzuladen.
  3. Workflow ausführen: Sobald alle Anforderungen wie Modelle, Eingabebilder und Prompts bereit sind, klicken Sie auf die Schaltfläche Run, um den Workflow zu verwenden.



### Modelleinrichtung in der Desktop-App

Jede Workflow-Vorlage enthält Links zu den erforderlichen Modellen. In der Desktop-App öffnet das Laden einer Vorlage, deren Modelle nicht installiert sind, vor dem Laden des Workflows eine Ansicht **Vorlagenanforderungen** , sodass Sie sehen, was fehlt, während noch nichts ausgeführt wird. Die Ansicht öffnet sich mit einer Liste **Modelle** : jede Modelldatei, die die Vorlage lädt, mit ihrem Dateinamen, dem Ordner unter `ComfyUI/models`, in den sie gehört, ihrer Dateigröße und den Nodes, die sie verwenden. Wenn jede Datei eine Größe angibt, zeigt die Kopfzeile der Liste die Gesamtsumme an. Vorlagen, die Beispielmedien mitliefern, erhalten zusätzlich eine Liste **Eingabe-Assets** mit den Beispielbild-, Video- oder Audiodateien, sodass Sie sehen, was der Workflow erwartet, bevor Sie ihn ausführen. Jede Modellzeile zeigt einen dieser Zustände:

Zeilenstatus| Bedeutung| Vorgehen  
---|---|---  
**Installiert**|  Die Datei befindet sich bereits im passenden Ordner| Nichts, die Zeile ist vollständig  
**Modell herunterladen**|  Die Vorlage enthält einen Hugging Face- oder Civitai-Link, den ComfyUI abrufen kann| Klicken Sie darauf, um diese Datei in den angezeigten Ordner herunterzuladen  
**Manuell beziehen**|  Die Datei liegt in einem Repository mit Zugriffsbeschränkung| Öffnen Sie den Repository-Link, akzeptieren Sie die Lizenz, laden Sie die Datei herunter und legen Sie sie im angezeigten Ordner ab  
**Nicht verfügbar**|  Die Datei fehlt und die Vorlage enthält keinen Link, den ComfyUI herunterladen kann, zum Beispiel ein nicht unterstütztes Format| Laden Sie die Datei selbst herunter und legen Sie sie im angezeigten Ordner ab  
**Unbekannt**|  ComfyUI hat das Scannen Ihrer Modellordner noch nicht abgeschlossen, oder Dateigröße und Quelle konnten nicht gelesen werden| Öffnen Sie die Vorlage und prüfen Sie die Loader-Nodes, oder schauen Sie nach Abschluss des Scans erneut vorbei  
  
Die Schaltflächen am unteren Rand der Ansicht steuern, was als Nächstes passiert:

  * **Jetzt öffnen** lädt den Workflow, ohne etwas herunterzuladen. Fehlende Dateien bleiben unaufgelöst.
  * **Modelle herunterladen & öffnen** startet die fehlenden Downloads und öffnet den Workflow sofort, sodass die Übertragungen im Hintergrund weiterlaufen, während Sie arbeiten. Sobald jede ausstehende Datei eine Größe angibt, zeigt die Schaltfläche an, was übertragen wird, zum Beispiel **Modelle herunterladen & öffnen (6.46 GB)**. Die Zahl zählt nur die Dateien, die dieser Klick startet, sodass Modelle, die Sie bereits haben, nicht enthalten sind. Die Schaltfläche erscheint nur, wenn mindestens eine fehlende Datei heruntergeladen werden kann; müssen alle fehlenden Dateien manuell bezogen werden, wird nur **Jetzt öffnen** angeboten.

Während ein Download läuft, meldet die zugehörige Zeile **In der Warteschlange** , **Wird gestartet** , **Wird heruntergeladen** , **Pausiert** , **Heruntergeladen** , **Download fehlgeschlagen** oder **Download abgebrochen**. Eine fehlgeschlagene Zeile behält den Grund bei und bietet **Erneut versuchen** an. Heruntergeladene Dateien werden in den passenden Ordnern `ComfyUI/models/...` gespeichert. Wenn die Beispiel-Eingabemedien nicht vorbereitet werden können, öffnet sich der Workflow trotzdem, und Sie können am Eingabe-Node eine eigene Datei auswählen.

### Fehlende Modelle im Browser

In der selbst gehosteten Browserversion gibt es keine Einrichtungsansicht. Beim Laden einer Vorlage mit fehlenden Modellen wird der Workflow geöffnet, und ComfyUI führt dann Folgendes aus:

  1. Hebt die betroffenen Loader-Nodes auf dem Canvas rot hervor.
  2. Zeigt ein kleines Banner wie **N Probleme gefunden** mit **Details anzeigen**.
  3. Öffnet die Details in der [Rechten Seitenleiste](https://docs.comfy.org/de/interface/right-side-panel) im Tab **Probleme** unter **Einrichtung erforderlich** / **Fehlende Modelle**.

![Fehlende Modelle für eine Vorlage: Einrichtung erforderlich listet jede Datei mit Ordner und Größe auf, Herunterladen pro Zeile und Alle herunterladen](https://mintcdn.com/dripart/cWths51SAUr51YVL/images/interface/features/template/missing_models.jpg?fit=max&auto=format&n=cWths51SAUr51YVL&q=85&s=f10eb949eacf08ae5b6c08307df3c8b0) In dieser Liste können Sie eine einzelne Datei **Herunterladen** , **Alle herunterladen** , **Aktualisieren** oder die Steuerung zum Lokalisieren verwenden, um zu dem Node zu springen, der das Modell benötigt. Die gleiche Gruppe **Fehlende Modelle** bleibt im Tab Probleme verfügbar, während Sie arbeiten. In einem selbst gehosteten Browser startet **Herunterladen** einen Browser-Download, wenn eine URL verfügbar ist. Legen Sie jede Datei im passenden Ordner ab. Beispiel für die Vorlage Qwen Image im Screenshot:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── Qwen-Image-Lightning-8steps-V1.0.safetensors
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_fp8_e4m3fn.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    

Die Erkennung fehlender Dateien vergleicht den ausgewählten Wert jedes Loaders mit den Dateien, die dieser Loader auflistet. Ein Wert in einem Unterordner wie `wan_video/model.safetensors` stimmt daher weiterhin überein. Wenn Sie wissen möchten, wie Modell-Links eingebettet werden: Wir fügen ein Feld `models` unter den `properties` des Nodes hinzu. Unten sehen Sie einen vollständigen Ausschnitt eines `DualCLIPLoader`-Nodes mit eingebetteten Modellinformationen:
    
    
        {
          "id": 40,
          "type": "DualCLIPLoader",
          "pos": [
            -320,
            290
          ],
          "size": [
            270,
            130
          ],
          "flags": {},
          "order": 0,
          "mode": 0,
          "inputs": [],
          "outputs": [
            {
              "name": "CLIP",
              "type": "CLIP",
              "links": [
                64
              ]
            }
          ],
          "properties": {
            "Node name for S&R": "DualCLIPLoader",
            "cnr_id": "comfy-core",
            "ver": "0.3.40",
            "models": [
              {
                "name": "clip_l.safetensors",
                "url": "https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/clip_l.safetensors",
                "directory": "text_encoders"
              },
              {
                "name": "t5xxl_fp16.safetensors",
                "url": "https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/t5xxl_fp16.safetensors",
                "directory": "text_encoders"
              }
            ]
          },
          "widgets_values": [
            "clip_l.safetensors",
            "t5xxl_fp16.safetensors",
            "flux",
            "default"
          ]
        }
    

Das Feld `models` innerhalb von `properties` enthält `name`, `url` und `directory`.

  * `name`: der Dateiname des Modells
  * `url`: ein direkter Downloadlink zur Datei (keine Repository-Seite)
  * `directory`: der Unterordner unter `ComfyUI/models`, in dem die Datei gespeichert wird, z. B. `vae` bedeutet `ComfyUI/models/vae`

Derzeit werden nur Links von Hugging Face und Civitai unterstützt. Das Modellformat muss ein sicheres Format wie `.safetensors` oder `.sft` sein. Dateien wie `.gguf` werden nicht automatisch heruntergeladen, aber die Zeile des fehlenden Modells behält eine Steuerung zum Kopieren des Links, sodass Sie sie von Hand abrufen können. Mit [diesem Werkzeug](https://comfyui-wiki.github.io/ComfyUI-Workflow-JSON-Editor/) können Sie die Modellinformationen in Workflow-Vorlagen bearbeiten. Derzeit fügt [@ComfyUI-Wiki](https://github.com/ComfyUI-Wiki) nur Support für native Nodes hinzu.

## Vorlagen aktualisieren

Vorlagen werden als separate Abhängigkeit verwaltet und aktualisiert: [`comfyui-workflow-templates`](https://pypi.org/project/comfyui-workflow-templates/). Wenn Sie nach dem Aktualisieren von ComfyUI die Dokumentation oder neu angekündigte Vorlagen nicht sehen, müssen Sie möglicherweise die entsprechende Abhängigkeit aktualisieren. Die Versionen können Sie in [`ComfyUI/requirements.txt`](https://github.com/Comfy-Org/ComfyUI/blob/master/requirements.txt) prüfen. In der Regel werden die folgenden drei Abhängigkeiten zusammen aktualisiert, wenn ComfyUI aktualisiert wird:
    
    
    comfyui-frontend-package==1.24.4
    comfyui-workflow-templates==0.1.52
    comfyui-embedded-docs==0.2.4
    

Wenn Sie sich nicht sicher sind, wie Sie dabei korrekt vorgehen, lesen Sie [ComfyUI aktualisieren](https://docs.comfy.org/de/installation/update_comfyui), um zu erfahren, wie Sie ComfyUI und seine Abhängigkeiten aktualisieren.

## Vorlagen zum ComfyUI-Repository beitragen

Alle Vorlagen werden im Repository [workflow_templates](https://github.com/Comfy-Org/workflow_templates/) gehostet. Sie können Vorlagen beitragen, indem Sie einen PR einreichen. Für offizielle Vorlagen setzen wir Folgendes voraus:

  1. Verwenden Sie keine Nodes von Drittanbietern (um zusätzliche Installationen für Nutzer zu vermeiden, denen diese Nodes fehlen).
  2. Die Vorlage darf keine bestehenden Vorlagen duplizieren und sollte auf unterstützte Modellfunktionen ausgerichtet sein.
  3. Sie können im Repository ein Issue eröffnen, um Fragen zu stellen.



## Vorlagen für Custom Nodes

Wenn ein Autor von Custom Nodes Vorlagen und Beispiel-Workflows bereitstellt, finden Sie diese auch im Vorlagen-Browser. In der Regel finden Sie alle Vorlagen, indem Sie die nach dem Node benannte Kategorie aufrufen. Wenn Sie Autor von Custom Nodes sind, beachten Sie, dass derzeit nur eine einzige Verzeichnisebene unter dem Ordner `templates` unterstützt wird (keine verschachtelten Unterverzeichnisse) und nur Vorlagen im JSON-Format unterstützt werden.

## Vorlagen für Custom Nodes hinzufügen

Unter [Custom Node Templates](https://docs.comfy.org/de/custom-nodes/workflow_templates) erfahren Sie, wie Sie Workflow-Vorlagen für Ihre Custom Nodes hinzufügen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/features/template.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/features/template)

[Hilfe-Center](https://docs.comfy.org/de/interface/help-center)[App-Modus](https://docs.comfy.org/de/interface/app-mode)
