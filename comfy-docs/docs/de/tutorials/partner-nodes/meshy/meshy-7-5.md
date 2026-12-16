---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7-5/
title: Meshy 7.5 in ComfyUI: Text, Bild und Multi-Image zu 3D - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:32.659460+00:00
---

# Meshy 7.5 in ComfyUI: Text, Bild und Multi-Image zu 3D - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7-5/

## Auf dieser Seite

Nach oben

  * Was Meshy 7.5 gut kann
  * Meshy 7.5 Text-to-Modell-Workflow
  * Meshy 7.5 Image-to-Modell-Workflow
  * Meshy 7.5 Multi-Image-zu-Modell-Workflow
  * Meshy 7.5 Toolset
  * Node-Steuerelemente
  * Loslegen



Meshy

# Meshy 7.5 in ComfyUI: Text, Bild und Multi-Image zu 3D

Seite kopierenSeite kopieren

Texturierte 3D-Modelle mit Meshy 7.5 in ComfyUI: Text-to-3D, Image-to-3D und Multi-Image-Workflows sowie Ultra Mode mit 2k oder 4k.

Seite kopierenSeite kopieren

Meshy 7.5 ist das neueste Meshy-3D-Generierungsmodell, das über die Meshy Partner-Nodes verfügbar ist. Es ist die Option `meshy-7.5` bei **Meshy: Text to Model** , **Meshy: Image to Model** , **Meshy: Multi-Image to Model** und **Meshy: Refine Draft Model** , und dafür werden drei Workflow-Vorlagen mitgeliefert: Text to Model, Image to Model und Multi-Image to Model. Alle drei Vorlagen starten mit `meshy-7.5`. Für die älteren Modelloptionen und die übrigen Meshy-Nodes siehe [Meshy 7](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7).

## Was Meshy 7.5 gut kann

  * **Text, Bild und Multi-Image zu 3D** : Erstellen Sie ein Mesh aus einem Text-Prompt, einem einzelnen Bild oder zwei bis vier Ansichten desselben Motivs
  * **Ultra Mode** : Ein zusätzlicher Verfeinerungsdurchgang für Geometrie mit höherer Wiedergabetreue und feineren Oberflächendetails. Text to Model und Image to Model führen ihn mit `2k` (2048³) oder `4k` (4096³) aus; Multi-Image to Model bietet ebenfalls beide Einstellungen an, wobei `4k` auf Meshy 7.5 und `latest` beschränkt ist
  * **PBR-Texturierung** : Generieren Sie Metallic-, Roughness- und Normal-Maps mit 2K- bis 8K-Base-Color-Texturen
  * **Vollständige Asset-Pipeline** : Die Vorlagen enthalten eine umgangene Meshy Toolset-Gruppe zum Verfeinern, Texturieren, Riggen und Animieren des generierten Modells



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

## Meshy 7.5 Text-to-Modell-Workflow

Beschreiben Sie das Objekt in einem Prompt, und Meshy 7.5 erstellt ein Entwurfs-Mesh, das die Vorlage als GLB-Datei speichert. Die Vorlage startet mit `meshy-7.5`, deaktiviertem `ultra_mode` und `ultra_resolution` auf `2k`.

## Auf Comfy Cloud ausführen

Führen Sie den Text-to-Modell-Workflow sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die Workflow-JSON-Datei für die lokale Nutzung herunter.

![Vorschau des Meshy 7.5 Text-to-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_text_to_model-1.webp)

## Meshy 7.5 Image-to-Modell-Workflow

Konvertieren Sie ein einzelnes 2D-Bild in ein 3D-Modell. Die Texturierung ist standardmäßig aktiviert und kann mit 2K, 4K oder 8K ausgeführt werden; `ultra_mode` ist standardmäßig deaktiviert.

## Auf Comfy Cloud ausführen

Führen Sie diesen Image-to-Modell-Workflow sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die Workflow-JSON-Datei für die lokale Verwendung herunter.

![Vorschau des Meshy 7.5 Image-to-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_image_to_model-1.webp)

## Beispiel-Eingabebild herunterladen

Laden Sie das Beispiel-Eingabebild für diesen Workflow herunter.

## Meshy 7.5 Multi-Image-zu-Modell-Workflow

Verbinden Sie zwei bis vier Ansichten desselben Motivs, und Meshy 7.5 fügt sie zu einem einzigen texturierten Mesh zusammen, wobei es die Rück- und Seitenansichten nutzt, die ein einzelnes Bild erraten müsste. Die Vorlage verbindet drei Ansichten (vorne, Seite und hinten) und startet mit `ultra_mode` auf `4k`; auf diesem Node ist das auf Meshy 7.5 und `latest` beschränkt.

## Auf Comfy Cloud ausführen

Führen Sie den Multi-Image-zu-Modell-Workflow sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die JSON-Datei des Workflows für die lokale Nutzung herunter.

![Vorschau des Meshy 7.5 Multi-Image-zu-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_multi_image_to_model-1.webp)

## Vorderansicht herunterladen

Vorderansicht des Beispielmotivs.

## Seitenansicht herunterladen

Seitenansicht des Beispielmotivs.

## Rückansicht herunterladen

Rückansicht des Beispielmotivs.

## Meshy 7.5 Toolset

Jede Vorlage enthält eine Gruppe **Meshy Toolset** mit den Nodes **Meshy: Refine Draft Model** , **Meshy: Texture Model** , **Meshy: Rig Model** und **Meshy: Animate Model** , die standardmäßig umgangen werden. Verbinden Sie die `meshy_task_id` des Text-to-Model-Entwurfs mit Refine Draft Model und die `meshy_task_id` jedes Generierungs-Nodes mit Texture Model oder Rig Model. Texture Model benötigt außerdem entweder ein `text_style_prompt` oder ein `image_style`-Bild, da die Vorlage beide leer lässt. Rig Model akzeptiert nur ein texturiertes humanoides oder vierbeiniges Modell mit höchstens 380.000 Dreiecken (ein Quad zählt als zwei), also remeshen Sie einen dichteren Entwurf zuerst und führen Sie **Meshy: Rigging Check** aus, um zu bestätigen, dass er geriggt werden kann. Verbinden Sie dann den Ausgang `rig_task_id` von Rig Model mit Animate Model. Wählen Sie die Gruppe aus und drücken Sie Ctrl+B, um sie zu aktivieren. Der Generierungs-Node gibt außerdem `GLB`\- und `FBX`-Dateien aus.

## Node-Steuerelemente

Steuerelement| Werte| Gilt für| Wirkung  
---|---|---|---  
`model`| `meshy-7.5`, `meshy-7.1`, `meshy-7`, `meshy-6`, `latest`| alle vier Meshy-Nodes| Wählen Sie `meshy-7.5` für das Modell, das diese Seite behandelt  
`ultra_mode`| `true`, `false`| Text to Model, Image to Model, Multi-Image to Model| Fügt einen zusätzlichen Verfeinerungsdurchlauf für feinere Oberflächendetails hinzu  
`ultra_resolution`| `2k`, `4k`| Text to Model, Image to Model, Multi-Image to Model| Auflösung des Ultra-Durchlaufs: 2048³ oder 4096³. `4k` erfordert Meshy 7.5, Meshy 7.1 oder `latest` für Text to Model und Image to Model sowie ausschließlich Meshy 7.5 oder `latest` für Multi-Image to Model  
`should_texture`| `true`, `false`| Image to Model, Multi-Image to Model| Ob das Mesh nach der Generierung texturiert werden soll  
`enable_pbr`| standardmäßig aus| Image to Model, Multi-Image to Model, Texturierung aktiv| Fügt der Basisfarbe Metallic-, Rauheits- und Normal-Maps hinzu  
`texture_resolution`| `2k`, `4k`, `8k`| Image to Model, Multi-Image to Model, Texturierung aktiv| Auflösung der Basisfarbtextur  
`target_polycount`| 100 bis 300000, Standard 300000| Text to Model, Image to Model, Multi-Image to Model, Remeshing aktiv| Ziel-Polygonanzahl des Modells nach dem Remeshing  
`images`| zwei bis vier Bilder| Multi-Image to Model| Ansichten desselben Motivs aus verschiedenen Blickwinkeln  
`pose_mode`| `empty`, `A-pose`, `T-pose`| Text to Model, Image to Model, Multi-Image to Model| Legt die Haltung einer Figur fest  
  
Die Generierungs-Nodes geben `meshy_task_id`, `GLB` und `FBX` aus. Es handelt sich um Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden keine Modelldateien lokal herunter.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `Meshy 7.5`
  3. Wählen Sie Text to Model, Image to Model oder Multi-Image to Model aus. Wenn Sie von einer anderen Meshy-Vorlage starten, setzen Sie `model` auf `meshy-7.5`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-7-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-7-5)

[Hy3D 3.0](https://docs.comfy.org/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[Image to Relief](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-image-to-relief)
