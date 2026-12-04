---
url: https://docs.comfy.org/de/tutorials/3d/triposplat/
title: TripoSplat in ComfyUI: Bild zu 3D-Gaussian-Splat - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.570062+00:00
---

# TripoSplat in ComfyUI: Bild zu 3D-Gaussian-Splat - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/triposplat/

## Auf dieser Seite

Nach oben

  * TripoSplat: Bild zu Gaussian Splat
  * Funktionsweise
  * Anleitung für Workflow-Nodes
    * LoadImage
    * TripoSplat (Subgraph)
    * CreateCameraInfo
    * RenderSplat
    * SplatToMesh
    * SaveGLB
    * SaveVideo
    * SplatToFile3D
    * CreateVideo
  * Schritte zum Ausführen
  * Ausgabeoptionen
  * Modelle herunterladen
    * Speicherort der Modelle



3D

# TripoSplat in ComfyUI: Bild zu 3D-Gaussian-Splat

Seite kopierenSeite kopieren

Erzeugen Sie hochwertige 3D-Gaussian-Splats aus einem einzelnen 2D-Bild mit TripoSplat, inklusive steuerbarer Dichte und Budget für das Rendering.

Seite kopierenSeite kopieren

**TripoSplat** ist ein Open-Source-Modell, das **3D-Gaussian-Splat** -Darstellungen direkt aus einem einzelnen 2D-Bild generiert. Es wurde von VAST-AI entwickelt und unter einer Open-Source-Lizenz veröffentlicht. Im Gegensatz zu traditionellen 3D-Rekonstruktionsmethoden, die mehrere Ansichten benötigen oder als primäre Ausgabe Meshes erzeugen, erstellt TripoSplat **Gaussian-Splat** -Darstellungen: eine Rendering-Technik, bei der Tausende farbige 3D-Gaussians im Raum platziert werden, um eine Szene darzustellen. Dieser Ansatz ermöglicht schnelles Rendering in hoher Qualität mit steuerbarer Dichte und Budget.

### TripoSplat: Bild zu Gaussian Splat

Laden Sie ein einzelnes 2D-Bild hoch. Generieren Sie eine hochwertige 3D-Gaussian-Splat-Darstellung mit steuerbarer Dichte und Budget für das Rendering. ![TripoSplat Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_triposplat_image_to_gaussian_splat-1.webp)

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

## Auf Comfy Cloud ausführen

Diesen Workflow sofort auf Comfy Cloud ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „TripoSplat: Image to Gaussian Splat“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## white-hotel-on-rocky-island.png

`LoadImage`-Node 99 · `white-hotel-on-rocky-island.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/white-hotel-on-rocky-island.png)

## Funktionsweise

TripoSplat nutzt eine **Feed-Forward-Architektur** , die ein einzelnes RGB-Bild entgegennimmt und direkt eine Menge von 3D-Gaussian-Primitiven vorhersagt. Die Pipeline umfasst folgende Schritte:

  1. **Bildkodierung** : Das Eingabebild wird von einem Vision-Encoder (DINOv2) verarbeitet.
  2. **Triplane-Generierung** : Die Merkmale werden in eine Triplane-Repräsentation dekodiert.
  3. **Gaussian-Vorhersage** : Die Triplane wird abgetastet, um Gaussian-Parameter zu erzeugen (Position, Skalierung, Drehung, Deckkraft, Farbe).
  4. **Rendering** : Die Gaussians werden mithilfe differenzierbaren Splattings aus beliebigen Blickwinkeln gerendert.



## Mehr über Subgraph erfahren

Dieser Workflow verwendet einen Subgraph-Node für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern können.

## Anleitung für Workflow-Nodes

### LoadImage

  * Lädt Ihr Eingabebild (PNG/JPG)
  * Beispielbild: `white-hotel-on-rocky-island.png` (verfügbar in der Vorlagenbibliothek)



### TripoSplat (Subgraph)

Der Haupt-Subgraph-Node verarbeitet das Bild und generiert den 3D-Gaussian-Splat. Verfügbare Parameter:

Parameter| Standard| Beschreibung  
---|---|---  
`switch`| —| Subgraph aktivieren/deaktivieren  
`num_gaussians`| —| Anzahl der zu generierenden Gauß-Primitive (steuert Qualität/Performance)  
`seed`| —| Zufälliger Seed für Reproduzierbarkeit  
`unet_name`| —| TripoSplat-Diffusionsmodell-Checkpoint  
`clip_name`| —| CLIP-Vision-Encoder-Modell  
`vae_name`| —| VAE zum Kodieren/Dekodieren (2 Einträge: einer für das Haupt-VAE, einer für den Encoder)  
`bg_removal_name`| —| Modell zur Hintergrundentfernung  
  
### CreateCameraInfo

  * Definiert die Kameraumlaufbahn für das Rendern des Ergebnisses
  * Parameter: Umlaufbahntyp, Winkel, Abstand, Sichtfeld usw.
  * Standard: Umlaufbahn bei 35° Höhenwinkel, Abstand 30, Zoom 2.5



### RenderSplat

  * Rendert den Gaussian-Splat aus dem definierten Kamerawinkel in ein 2D-Bild
  * Parameter: Ausgabeauflösung (Standard 1024×1024), Einstellungen zur Bildqualität



### SplatToMesh

  * Konvertiert den Gaussian-Splat in ein Mesh (optional)
  * Parameter: Mesh-Dichte, Glättung, Vereinfachung



### SaveGLB

  * Speichert das Ergebnis als GLB-3D-Datei



### SaveVideo

  * Speichert ein Video der gerenderten 3D-Szene



### SplatToFile3D

  * Exportiert den Gaussian-Splat im SPZ-Format



### CreateVideo

  * Erstellt ein Video aus den gerenderten Frames



## Schritte zum Ausführen

  1. **Bild laden** : Verwenden Sie den **LoadImage** -Node, um ein einzelnes 2D-Bild zu laden
  2. **TripoSplat-Subgraph ausführen** : Das Modell generiert eine Gaussian-Splat-Darstellung
  3. **Ausgabeformat wählen** : Exportieren Sie als GLB, SPZ oder Video, oder rendern Sie das Ergebnis zu einem Mesh
  4. **Ergebnisse ansehen** : Verwenden Sie die erstellte 3D-Datei oder die gerenderte Vorschau



## Ausgabeoptionen

Node| Format| Anwendungsfall  
---|---|---  
**SaveGLB**| `.glb`| Standardformat für 3D-Dateien, importierbar in 3D-Software  
**SplatToFile3D**| `.spz`| Komprimiertes Gaussian-Splat-Format für effiziente Speicherung  
**RenderSplat**|  2D-Bild| Schnelle Vorschau des Ergebnisses aus jedem Winkel  
**SplatToMesh**|  Mesh| Umwandlung in ein traditionelles Mesh für die weitere Bearbeitung  
  
## Modelle herunterladen

Laden Sie das TripoSplat-Modell und die erforderlichen Dateien herunter. Legen Sie sie in den jeweiligen `models/`-Unterordnern ab.

## TripoSplat Diffusion

triposplat_fp16.safetensors: Checkpoint des TripoSplat-Diffusionsmodells

## TripoSplat VAE-Decoder

triposplat_vae_decoder_fp16.safetensors: VAE-Decoder

## Flux2 VAE

flux2-vae.safetensors: FLUX.2 VAE für die latente Kodierung

## DINOv2 CLIP

dino_v3_vit_h.safetensors: CLIP-Vision-Encoder (DINOv2)

## BiRefNet Hintergrundentfernung

birefnet.safetensors: Modell zur Hintergrundentfernung für die Vorverarbeitung

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      └── triposplat_fp16.safetensors
    │   ├── 📂 vae/
    │   │      ├── triposplat_vae_decoder_fp16.safetensors
    │   │      └── flux2-vae.safetensors
    │   ├── 📂 clip_vision/
    │   │      └── dino_v3_vit_h.safetensors
    │   └── 📂 background_removal/
    │          └── birefnet.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/triposplat.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/triposplat)

[TRELLIS.2](https://docs.comfy.org/de/tutorials/3d/trellis2)[Hunyuan3D-2](https://docs.comfy.org/de/tutorials/3d/hunyuan3D-2)
