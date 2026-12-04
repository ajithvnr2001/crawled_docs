---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-causal-forcing/
title: Causal Forcing in ComfyUI: Wan2.1 Bild zu Video in 1 bis 4 Schritten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.884601+00:00
---

# Causal Forcing in ComfyUI: Wan2.1 Bild zu Video in 1 bis 4 Schritten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-causal-forcing/

## Auf dieser Seite

Nach oben

  * So funktioniert es
    * Causal Forcing vs Causal Forcing++
  * Workflow verwenden
    * Eingänge
    * Parameter des WAN-I2V-Subgraphs
  * Schritte zur Ausführung
  * Modelle herunterladen
    * Wan2.1 I2V
    * CLIP und VAE
    * Speicherort der Modelle



Wan2.1

# Causal Forcing in ComfyUI: Wan2.1 Bild zu Video in 1 bis 4 Schritten

Seite kopierenSeite kopieren

Erzeugen Sie mit Causal Forcing oder Causal Forcing++ auf Wan2.1 in ComfyUI aus einem Bild ein zeitlich konsistentes Video in nur 1 bis 4 Schritten.

Seite kopierenSeite kopieren

**Causal Forcing** ist eine Videogenerierungstechnik, die während der Inferenz **rekurrente Konditionierung** anwendet: Jedes generierte Frame wird zurück in das Modell gespeist, um das nächste Frame vorherzusagen. So entstehen aus einem einzigen Startbild in nur **1 bis 4 Inferenzschritten** glatte, zeitlich konsistente Videos. Dieser Workflow verwendet **Wan2.1** und unterstützt sowohl den Modus **Causal Forcing** (Standard) als auch **Causal Forcing++** (erweitert). ![Causal Forcing I2V-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_causal_forcing_i2v-1.webp)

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

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Causal Forcing: Image to Video“ suchen

**Eingabematerialien**

## girl_riding_a_wolf.png

Eingabebild für das erste Frame. Laden Sie dieses Bild herunter und verwenden Sie es, oder ersetzen Sie es durch Ihr eigenes.

## So funktioniert es

Anders als die standardmäßige Videogenerierung, bei der alle Frames parallel verarbeitet werden, behandelt Causal Forcing die Videogenerierung als **sequenziellen Prozess** :

  1. Das Modell verwendet ein Eingabebild als **erstes Frame**.
  2. Es generiert das nächste Frame, konditioniert auf das vorherige.
  3. Jedes neue Frame wird zur Eingabe für die nächste Vorhersage.
  4. Dies wiederholt sich für die gewünschte Anzahl der Frames.

Dieser rekurrente Ansatz erzeugt eine **starke zeitliche Konsistenz** : Jedes Frame folgt auf natürliche Weise aus dem vorherigen. Damit lassen sich hochwertige Ergebnisse mit sehr wenigen Inferenzschritten (1 bis 4) erzielen.

## Über Subgraph

Dieser Workflow verwendet einen Subgraph-Node für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern können.

### Causal Forcing vs Causal Forcing++

Modus| Beschreibung  
---|---  
**Causal Forcing**|  Standardmäßige rekurrente Konditionierung. Gute Qualität mit 2–4 Schritten.  
**Causal Forcing++**|  Erweiterter Modus, der zusätzliche Konditionierung für eine bessere zeitliche Kohärenz anwendet. Funktioniert gut mit nur 1–2 Schritten.  
  
## Workflow verwenden

### Eingänge

Der Workflow akzeptiert ein einzelnes Eingabebild (den ersten Frame) sowie einen Text-Prompt, der den gewünschten Videoinhalt beschreibt (optional).

Einstellung| Beschreibung  
---|---  
**first_frame** (erforderlich)| Das Startbild für das Video. Laden Sie ein PNG/JPG über den **LoadImage** -Node.  
**positive_prompt** (optional)| Eine Textbeschreibung des gewünschten Videoinhalts. Lassen Sie das Feld leer, um keine Konditionierung zu verwenden.  
**duration** (optional)| Die Anzahl der Frames, die generiert werden sollen. Standard: Anzahl der Frames in der erwarteten Ausgabe des Modells.  
  
### Parameter des WAN-I2V-Subgraphs

Diese werden als Steuerelemente am Blueprint-Subgraph-Node bereitgestellt:

Parameter| Standard| Beschreibung  
---|---|---  
`unet_name`| -| Der zu verwendende Checkpoint des Wan2.1-I2V-Modells  
`clip_name`| -| Das CLIP- oder Text-Encoder-Modell für den Prompt  
`vae_name`| -| Das VAE-Modell zum Kodieren/Dekodieren  
`width`| -| Breite des Ausgabevideos  
`height`| -| Höhe des Ausgabevideos  
`noise_seed`| -| Seed für die Reproduzierbarkeit  
  
## Schritte zur Ausführung

  1. **Bild laden** : Verwenden Sie den Node **LoadImage** , um Ihr Startbild zu laden.
  2. **Prompt schreiben** (optional): Beschreiben Sie den gewünschten Videoinhalt.
  3. **Dauer festlegen** : Anzahl der zu generierenden Frames.
  4. **Modelle auswählen** : Wählen Sie den Wan2.1 I2V Checkpoint, CLIP und VAE aus.
  5. **Modus wählen** : Causal Forcing oder Causal Forcing++ (festgelegt über die interne Konfiguration des Subgraphs oder eine Causal-Forcing-spezifische Eingabe, falls verfügbar).
  6. **Run** : Frames werden nacheinander generiert und in `ComfyUI/output/` gespeichert.



## Modelle herunterladen

Laden Sie das Wan2.1 I2V Modell und die erforderlichen Dateien herunter. Legen Sie sie in den entsprechenden Unterordnern von `models/` ab.

### Wan2.1 I2V

## Wan2.1 I2V 14B

wan2.1_i2v_480p_14B_fp16.safetensors - Wan2.1 I2V 14B Checkpoint

## Wan2.1 I2V 1.3B

wan2.1_t2v_1.3B_fp16.safetensors - Wan2.1 1.3B Checkpoint (mindestens 8GB VRAM)

### CLIP und VAE

## CLIP (google-bert)

google-bert/bert-base-uncased - CLIP-Textencoder

## VAE (Wan2.1)

Wan2.1_VAE_bf16.safetensors - Wan2.1 VAE

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      └── wan2.1_i2v_480p_14B_fp16.safetensors (or 1.3B variant)
    │   ├── 📂 text_encoders/
    │   │      └── bert-base-uncased (folder with model.safetensors)
    │   └── 📂 vae/
    │          └── Wan2.1_VAE_bf16.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-causal-forcing.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-causal-forcing)

[InfiniteTalk](https://docs.comfy.org/de/tutorials/video/wan/wan-infinitetalk)[Wan2.1 VACE](https://docs.comfy.org/de/tutorials/video/wan/vace)
