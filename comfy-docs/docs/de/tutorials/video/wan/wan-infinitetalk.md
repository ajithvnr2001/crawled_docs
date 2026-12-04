---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-infinitetalk/
title: Wan2.1 InfiniteTalk in ComfyUI: Audiogesteuertes Lip-Sync - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.749123+00:00
---

# Wan2.1 InfiniteTalk in ComfyUI: Audiogesteuertes Lip-Sync - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-infinitetalk/

## Auf dieser Seite

Nach oben

  * InfiniteTalk-Workflow für Bild zu Video
  * Modelle installieren
    * Speicherort der Modelle
    * Beispieldateien für die Eingabe
  * Workflow-Schritte
    * Videolänge erweitern



Wan2.1

# Wan2.1 InfiniteTalk in ComfyUI: Audiogesteuertes Lip-Sync

Seite kopierenSeite kopieren

InfiniteTalk ist ein audiogesteuertes Full-Body-Dubbing-Modell auf Basis von Wan2.1 für Lip-Sync und Körpermotion.

Seite kopierenSeite kopieren

**Wan2.1 InfiniteTalk** ist ein quelloffenes, audiogesteuertes Videogenerierungsmodell auf Basis von Wan2.1, das von [MeiGen-AI](https://github.com/MeiGen-AI/InfiniteTalk) entwickelt wurde. Damit können Sie Ganzkörpervideos einer sprechenden Person aus einem einzigen Referenzbild und einer Audioeingabe generieren. Die Mund- und Körperbewegungen der Figur werden automatisch mit dem bereitgestellten Audio synchronisiert. **Wichtige Funktionen** :

  * **Audiogesteuerter Lip-Sync** : Generiert natürliche Mundbewegungen, die zum eingegebenen Audio passen
  * **Ganzkörperbewegung** : Bewahrt Identität, Hintergrund und Kamerabewegung und ergänzt synchronisierte Körperbewegungen
  * **Dualer Modus** : Unterstützt sowohl Szenarien mit einer als auch mit mehreren Personen
  * **ComfyUI Native** : Integrierter `WanInfiniteTalkToVideo`-Node, keine Custom Nodes erforderlich

**Weiterführende Links** :

  * [InfiniteTalk-GitHub-Repository](https://github.com/MeiGen-AI/InfiniteTalk)
  * [Wan2.1-Code-Repository](https://github.com/Wan-Video/Wan2.1)
  * [Wan2.1-Modell-Repository](https://huggingface.co/Wan-AI)



## Über Subgraph informieren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern können.

## InfiniteTalk-Workflow für Bild zu Video

## In Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „InfiniteTalk: Audio-Driven Full-Body Video Dubbing“ suchen

![Vorschau des Wan2.1 InfiniteTalk Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_1_infinitetalk-1.webp)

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

## Modelle installieren

Die folgenden Modelle müssen heruntergeladen und in die richtigen Verzeichnisse gelegt werden: **diffusion_models**

  * [Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors](https://huggingface.co/Kijai/WanVideo_comfy_fp8_scaled/resolve/main/I2V/Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors)

**text_encoders**

  * [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors)

**model_patches**

  * [wan2.1_infiniteTalk_single_fp16.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/model_patches/wan2.1_infiniteTalk_single_fp16.safetensors): Für Szenarien mit einer einzelnen Person
  * [wan2.1_infiniteTalk_multi_fp16.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/model_patches/wan2.1_infiniteTalk_multi_fp16.safetensors): Für Szenarien mit mehreren Personen

**audio_encoders**

  * [wav2vec2-chinese-base_fp16.safetensors](https://huggingface.co/Kijai/wav2vec2_safetensors/resolve/main/wav2vec2-chinese-base_fp16.safetensors)

**vae**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan2_1_VAE_bf16.safetensors)

**loras**

  * [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors)



### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 model_patches/
    │   │   ├── wan2.1_infiniteTalk_single_fp16.safetensors
    │   │   └── wan2.1_infiniteTalk_multi_fp16.safetensors
    │   ├── 📂 audio_encoders/
    │   │   └── wav2vec2-chinese-base_fp16.safetensors
    │   ├── 📂 vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   └── 📂 loras/
    │       └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    

### Beispieldateien für die Eingabe

Laden Sie diese Beispieldateien für die Eingabe herunter und ziehen Sie sie in die entsprechenden Nodes:

## Beispielbild herunterladen

Referenzbild der Personen

## Audio von Sprecher 1 herunterladen

Audiospur für Person 1

## Audio von Sprecher 2 herunterladen

Audiospur für Person 2

## Workflow-Schritte

  1. **Eingabebild laden** : Ziehen Sie das Referenzbild der Figur auf den Node `Load Image`. Für Szenarien mit mehreren Figuren verwenden Sie den Maskeneditor, um für jede Figur eine Maskierung zu zeichnen.
  2. **Audiospuren laden** : Verbinden Sie Audiodateien mit den Nodes `Load Audio` (eine pro Figur).
  3. **Load Diffusion Model** : Stellen Sie sicher, dass der Node `Load Diffusion Model` `Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors` verwendet.
  4. **Modell-Patches laden** : Laden Sie den passenden InfiniteTalk-Patch (Variante `single` oder `multi`) über den Node `ModelPatchLoader`.
  5. **InfiniteTalk konfigurieren** : Passen Sie die Parameter des Nodes `WanInfiniteTalkToVideo` an, etwa `length` (Videolänge in Frames), `motion_frame_count` (vorherige Frames, die als Bewegungskontext dienen) und `audio_scale`.
  6. **Generieren** : Führen Sie den Workflow aus. Das Modell erzeugt ein Ganzkörper-Video einer sprechenden Person, das mit dem eingegebenen Audio synchronisiert ist.



### Videolänge erweitern

Jede Gruppe **Video Extend** verlängert das Video um etwa 3,24 Sekunden (81 Frames bei 25 fps). Wenn Ihr Audio länger ist, können Sie:

  1. Die Gruppe „Video Extend“ per Rechteckauswahl markieren
  2. `Ctrl-C` drücken (Kopieren), dann `Ctrl-Shift-V` (Einfügen mit Verbindungen)
  3. Den `IMAGE`-Ausgang des vorherigen Nodes `InfiniteTalk (Base Generation)` mit dem Eingang `previous_frames` des neuen Nodes `WanInfiniteTalkToVideo` verbinden
  4. Den `IMAGE`-Ausgang des Nodes `Batch Images` mit dem Bild-Eingang des neuen Nodes `Batch Images` verbinden



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-infinitetalk.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-infinitetalk)

[Wan2.1](https://docs.comfy.org/de/tutorials/video/wan/wan-video)[Causal Forcing I2V](https://docs.comfy.org/de/tutorials/video/wan/wan-causal-forcing)
