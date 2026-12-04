---
url: https://docs.comfy.org/de/tutorials/utility/relayvsr/
title: RelayVSR: 2x- und 4x-Video-Upscaling in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.446981+00:00
---

# RelayVSR: 2x- und 4x-Video-Upscaling in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/relayvsr/

## Auf dieser Seite

Nach oben

  * Video-Upscale: RelayVSR 2x
  * Video-Upscale: RelayVSR 4x



Hochskalieren & Wiederherstellen

# RelayVSR: 2x- und 4x-Video-Upscaling in ComfyUI

Seite kopierenSeite kopieren

Mit RelayVSR in ComfyUI Footage 2x oder 4x hochskalieren: ein One-Step-Wan2.2-Modell, das Keyframes restauriert und alle Frames per Flash-Decoder ergänzt.

Seite kopierenSeite kopieren

RelayVSR skaliert echtes Filmmaterial in einem Durchgang hoch. Ein einstufiges Wan2.2-5B-Modell schreibt alle 15 Frames Referenz-Latents, und ein kleiner Flash-Decoder füllt die Frames dazwischen aus diesen Latents und dem ursprünglichen Clip in niedriger Qualität. Der Support in ComfyUI wurde mit [ComfyUI #17511](https://github.com/Comfy-Org/ComfyUI/pull/17511) eingeführt. Bildrate und Audio werden unverändert durchgereicht, sodass nur das Bild neu skaliert wird. Der Skalierungsfaktor stammt aus dem Checkpoint und nicht aus einem Widget: Ein 2x-Modell funktioniert nur mit dem 2x-VAE, und das Mischen von Paaren schlägt fehl.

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

## Video-Upscale: RelayVSR 2x

Upscalen Sie einen Clip mit dem folgenden Workflow um den Faktor 2. Der Upscaler läuft in einem Subgraph, daher zeigt der Canvas nur das Video, das hinein- und wieder herauskommt. ![Vorschau des RelayVSR 2x Video-Upscale-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_relayvsr_video_x2_upscale-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach “Video Upscale: RelayVSR 2x”

**Modelle** Laden Sie beide Dateien des 2x-Paares herunter und legen Sie jede in den Ordner, der auf ihrer Karte angegeben ist. Das Paar wurde von [LightX2V](https://huggingface.co/lightx2v/RelayVSR_X2) für den Schritt nach der Videogenerierung neu trainiert, daher wird aus einem 768 x 1344-Clip von MiniMax-H3 ein Ergebnis mit 1536 x 2688.

## Diffusionsmodell (2x)

relayvsr_x2_lightx2v_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## VAE (2x)

relayvsr_flash_vae_x2_fp32.safetensors → ComfyUI/models/vae/

**Eingabematerialien**

## utility_relayvsr_video_x2_upscale_input.mp4

`LoadVideo` · `utility_relayvsr_video_x2_upscale_input.mp4`

  1. Laden Sie Ihren Clip im Node `Load Video`. Die Vorlage schneidet ihn mit einem `Trim Video`-Node auf die ersten 5 Sekunden zu, daher sollten Sie diese Dauer für längere Clips erhöhen oder langes Material in mehreren Durchgängen upscalen.
  2. Führen Sie den Workflow aus. Das Ergebnis wird von `Save Video` unter `ComfyUI/output/video/` gespeichert.



## Video-Upscale: RelayVSR 4x

Die 4x-Vorlage verwendet denselben Graphen mit den originalen RelayVSR-Gewichten, daher ist das Ergebnisbild genau viermal so groß wie die Eingabe. ![Vorschau des RelayVSR 4x Video-Upscale-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_relayvsr_video_x4_upscale-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Video Upscale: RelayVSR 4x“

**Modelle** Laden Sie beide Dateien des 4x-Paars herunter und legen Sie jede in dem Ordner ab, der auf ihrer Karte angegeben ist.

## Diffusionsmodell (4x)

relayvsr_x4_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## VAE (4x)

relayvsr_flash_vae_x4_fp32.safetensors → ComfyUI/models/vae/

**Eingabematerialien**

## cyber_samurai_chainsaw_lunge_video.mp4

`LoadVideo` · `cyber_samurai_chainsaw_lunge_video.mp4`

  1. Laden Sie Ihren Clip im Node `Load Video`.
  2. Führen Sie den Workflow aus. `Save Video` schreibt das Ergebnis unter `ComfyUI/output/video/`.

Wenn bei einem Durchlauf der Speicher ausgeht, kürzen Sie den Clip und upscalen Sie ihn in mehreren Durchläufen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/relayvsr.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/relayvsr)

[SeedVR2](https://docs.comfy.org/de/tutorials/utility/seedvr2)[SAM 3.1-Segmentierung](https://docs.comfy.org/de/tutorials/utility/video-segment-sam3)
