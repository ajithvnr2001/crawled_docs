---
url: https://docs.comfy.org/de/tutorials/partner-nodes/tripo/model-generation/
title: Tripo in ComfyUI: 3D-Generierung aus Text, Bildern und mehreren Ansichten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.422548+00:00
---

# Tripo in ComfyUI: 3D-Generierung aus Text, Bildern und mehreren Ansichten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/tripo/model-generation/

## Auf dieser Seite

Nach oben

  * Was Tripo Model Generation besonders gut kann
  * Text-zu-Modell-Workflow
    * 2\. Workflow-Ausführung Schritt für Schritt abschließen
  * Workflow „Image to Model“
    * 2\. Workflow-Ausführung Schritt für Schritt abschließen
  * Workflow für die Multi-View-Modellgenerierung
    * 2\. Workflow-Ausführung Schritt für Schritt abschließen
  * Nachfolgende Verarbeitung für dieselbe Aufgabe



Tripo

# Tripo in ComfyUI: 3D-Generierung aus Text, Bildern und mehreren Ansichten

Seite kopierenSeite kopieren

Erzeugen Sie 3D-Modelle in ComfyUI aus Text, Bildern oder mehreren Ansichten mit den Tripo Partner-Nodes und führen Sie Folgeschritte über dieselbe Task-ID aus.

Seite kopierenSeite kopieren

Tripo AI ist ein Unternehmen, das sich auf generative KI-3D-Modellierung spezialisiert hat. Es bietet benutzerfreundliche Plattformen und API-Dienste, die Text-Prompts oder 2D-Bilder (einzeln oder mehrere) schnell in hochwertige 3D-Modelle umwandeln können. ComfyUI hat die entsprechende Tripo API inzwischen nativ integriert, sodass Sie die zugehörigen Nodes in ComfyUI bequem für die Modellgenerierung nutzen können.

## Was Tripo Model Generation besonders gut kann

Derzeit unterstützen die Partner-Nodes von ComfyUI die folgenden Funktionen zur Modellgenerierung mit Tripo:

  * Text zu Modell
  * Bild zu Modell
  * Modellgenerierung aus mehreren Ansichten
  * Modell riggen
  * Geriggtes Modell retargeten



Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

## Text-zu-Modell-Workflow

Generieren Sie mit den Text-zu-Modell-Funktionen von Tripo ein 3D-Modell aus einem Text-Prompt. ![Tripo Text-zu-Modell-Workflow Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_text_to_model-1.webp)

## Text-zu-Modell auf Comfy Cloud ausführen

Testen Sie den Text-zu-Modell-Workflow direkt in Comfy Cloud.

## Text-zu-Modell-Workflow herunterladen

Laden Sie die JSON-Datei herunter, um sie lokal in ComfyUI auszuführen.

### 2\. Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Tripo Text to Model Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/api_nodes/tripo/tripo_text_to_model_step_guide.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=b25199fbdd5c00f3fd8a1b587586bbed) Anhand der Zahlen im Bild können Sie die grundlegende Ausführung des Text-zu-Modell-Workflows abschließen:

  1. Geben Sie im Node `Tripo: Text to Model` Ihren Prompt in das Feld `prompt` ein 
     * model: Sie können verschiedene Modelle auswählen
     * style: Sie können verschiedene Styles festlegen
     * texture_quality: Sie können verschiedene Texturqualitäten festlegen
  2. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Modellgenerierung auszuführen. Nach Abschluss des Workflows wird das entsprechende Modell automatisch im Verzeichnis `ComfyUI/output/` gespeichert
  3. Klicken Sie im Node `Preview 3D`, um das Menü zu erweitern
  4. Wählen Sie `Export`, um das entsprechende Modell direkt zu exportieren



## Workflow „Image to Model“

Generieren Sie ein 3D-Modell aus einem einzelnen Bild als Eingabe. ![Vorschau des Tripo-Workflows „Image to Model“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_image_to_model-1.webp)

## Image to Model in Comfy Cloud ausführen

Testen Sie den Workflow „Image to Model“ direkt in Comfy Cloud.

## Image-to-Model-Workflow herunterladen

Laden Sie die JSON-Datei herunter, um den Workflow lokal in ComfyUI auszuführen.

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/tripo/image_to_model/panda.jpg)

### 2\. Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Tripo Text to Model Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/tripo/tripo_image_to_model_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=302a46095bbb73ea478f441fa489b763) Anhand der Nummern im Bild können Sie die grundlegende Ausführung des Image-to-Model-Workflows abschließen:

  1. Im Node `Load Image` laden Sie das bereitgestellte Eingabebild
  2. Im Node `Tripo: Image to Model` passen Sie die entsprechenden Parametereinstellungen an 
     * model: Sie können verschiedene Modelle auswählen
     * style: Sie können verschiedene Stile festlegen
     * texture_quality: Sie können verschiedene Texturqualitäten festlegen
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Modellgenerierung auszuführen. Nach Abschluss des Workflows wird das entsprechende Modell automatisch im Verzeichnis `ComfyUI/output/` gespeichert
  4. Wie Sie das Modell herunterladen, erfahren Sie in den Anweisungen im Abschnitt Text to Model



## Workflow für die Multi-View-Modellgenerierung

Generieren Sie ein 3D-Modell aus mehreren Ansichtsbildern für eine höhere Genauigkeit. ![Vorschau des Tripo-Workflows zur Multi-View-Modellgenerierung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_multiview_to_model-1.webp)

## Multiview-to-Model in der Cloud ausführen

Testen Sie den Multiview-to-Model-Workflow direkt in Comfy Cloud.

## Multiview-to-Model-Workflow herunterladen

Laden Sie die JSON-Datei herunter, um sie lokal in ComfyUI auszuführen.

![Vorderansicht](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/tripo/multiview_to_image/front.jpg) ![Rückansicht](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/tripo/multiview_to_image/back.jpg)

### 2\. Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Tripo Text-to-Model-Schrittführung](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/api_nodes/tripo/tripo_multiview_to_model_step_guide.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=5c4abf93f36e2ea96202c7cdb92d9917) Anhand der Nummern im Bild können Sie die grundlegende Ausführung des Multi-View-to-Model-Workflows abschließen:

  1. Laden Sie in den `Load Image`-Nodes jeweils die bereitgestellten Eingabebilder
  2. Passen Sie im Node `Tripo: Image to Model` die entsprechenden Parametereinstellungen an 
     * model: Sie können verschiedene Modelle auswählen
     * style: Sie können verschiedene Stile festlegen
     * texture_quality: Sie können verschiedene Texturqualitäten festlegen
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Modellgenerierung auszuführen. Nach Abschluss des Workflows wird das entsprechende Modell automatisch im Verzeichnis `ComfyUI/output/` gespeichert
  4. Für weitere Ansichtseingaben können Sie sich an der Schrittdarstellung orientieren und den Modus des jeweiligen Nodes auf `Always` setzen, um ihn zu aktivieren
  5. Zum Herunterladen des Modells beachten Sie bitte die Anweisungen im Abschnitt Text-to-Model



## Nachfolgende Verarbeitung für dieselbe Aufgabe

Die entsprechenden Nodes von Tripo bieten die nachfolgende Verarbeitung für dieselbe Aufgabe. Sie müssen lediglich die entsprechende `model_task_id` in den relevanten Nodes eingeben. Die passenden Nodes haben wir außerdem in den relevanten Vorlagen bereitgestellt, und Sie können den Modus des entsprechenden Nodes bei Bedarf ändern, um ihn zu aktivieren. ![Tripo-Aufgabenverarbeitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/tripo/other_nodes.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ad7966d458e1d327c98d2b21eccdd7a4)

Generierte Modelle werden in Ihr Ausgabeverzeichnis heruntergeladen, sobald die Aufgabe abgeschlossen ist, sodass die Modelldatei unabhängig von Tripo erhalten bleibt. Die Aufgaben-IDs hingegen nicht. Tripo bewahrt eine Aufgabenaufzeichnung 7 Tage nach Abschluss der Aufgabe auf (gültig ab 1. Dezember 2026). Wenn Sie einen gespeicherten Workflow mehr als 7 Tage später mit einer älteren `model_task_id` erneut ausführen, schlägt dies am nachfolgenden Node fehl. Um fortzufahren, verbinden Sie `Tripo: Import Model` mit der Modelldatei in Ihrem Ausgabeverzeichnis und verwenden Sie deren neue `model_task_id`.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/tripo/model-generation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/tripo/model-generation)

[Tripo 3.1](https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-3-1)[Überblick](https://docs.comfy.org/de/tutorials/partner-nodes/audio/overview)
