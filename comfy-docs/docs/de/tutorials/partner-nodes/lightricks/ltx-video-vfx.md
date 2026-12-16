---
url: https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-video-vfx/
title: LTX Video VFX in ComfyUI: neu einrahmen, hochskalieren und SDR in HDR konvertieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:41.831092+00:00
---

# LTX Video VFX in ComfyUI: neu einrahmen, hochskalieren und SDR in HDR konvertieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-video-vfx/

## Auf dieser Seite

Nach oben

  * Reframe
  * Upscaling
  * SDR zu HDR
  * Layout to Render
  * AlphaGen
  * Loslegen



Lightricks

# LTX Video VFX in ComfyUI: neu einrahmen, hochskalieren und SDR in HDR konvertieren

Seite kopierenSeite kopieren

LTX Video VFX Partner-Nodes in ComfyUI: Seitenverhältnis ändern, auf 1080p bis 8K hochskalieren, SDR in HDR konvertieren oder Alpha-Matte erzeugen.

Seite kopierenSeite kopieren

**LTX Video VFX** ist eine Sammlung von Lightricks-Video-Nodes, die auf einem fertigen Clip arbeiten, statt einen neuen zu erzeugen. Ein Node ändert das Seitenverhältnis der Aufnahme, ein weiterer skaliert sie hoch, ein weiterer konvertiert sie von SDR zu HDR, ein weiterer erzeugt eine Graustufen-Alpha-Matte, und ein weiterer rendert ein 3D-Ton-Layout im Look eines Referenzbilds. Jeder Node bearbeitet einen Clip und gibt ein Video zurück. Dies sind Cloud-API-Nodes. Sie benötigen ein Comfy-Konto mit Credits und laden für die Inferenz selbst keine Modelldateien herunter. Reframe und Upscale bauen das Bild in der neuen Größe neu auf, statt die Quelle zu strecken, sodass Details den Wechsel überstehen. Die Preise pro Sekunde finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

## Reframe

Beim Reframing wird der Bereich außerhalb des Quellvideos so neu aufgebaut, dass er zum Video passt. So bleibt das Motiv im Bild, statt weggeschnitten zu werden. Damit können Sie einen vertikalen Clip in einen Breitbildausschnitt verwandeln oder Filmmaterial für eine andere Plattform neu anpassen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Reframe: LTX VFX“ suchen

## man_black_horse_surreal.mp4

In den `LoadVideo`-Node laden, der den LTX Video Reframe-Node speist

  * **Auflösung** : 720p- oder 1080p-Voreinstellungen in 1:1, 4:5, 5:4, 9:16 und 16:9. Standard ist 1080x1920 (9:16)
  * **Platzierung** : Standardmäßig `center`. `top`, `bottom`, `left` und `right` verankern die Quelle an dieser Kante, und `custom` übernimmt `x`, `y` und `width` als Bruchteile des Ausgabebilds. Die Quelle muss innerhalb des Rahmens bleiben und kann höchstens um das Zweifache vergrößert werden
  * **Grenzwerte** : bis zu 60 Sekunden und 1800 Frames, jede Seite 64 bis 4096 Pixel



## Upscaling

Upscaling rendert den Clip in einer größeren Größe und behält Seitenverhältnis, Bildrate und Audio bei. Die Ausgabe ist so groß, wie es in das gewählte Ziel passt, und wird bei Hochformat-Clips gedreht. ![LTX Video Upscale Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_upscale-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Upscale: LTX VFX“ suchen

## desert_cave_caravan.mp4

In den `LoadVideo`-Node laden, der den LTX Video Upscale-Node speist

  * **Auflösung** : `1080p`, `4k` (Standard) oder `8k`
  * **Grenzwerte** : kurze Seite mindestens 480 Pixel, bis zu 7680x4320. Bis zu 2401 Frames bei 1080p, 601 bei 4k und 241 bei 8k



## SDR zu HDR

SDR zu HDR wandelt einen Clip im Standard-Dynamic-Range in 10-Bit-HDR (BT.2020, HLG) mit unveränderter Auflösung um. Der Node gibt nur das Bild zurück, daher setzt die Vorlage den Clip mit dem Original-Audio aus dem Quellvideo wieder zusammen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „SDR to HDR: LTX VFX“ suchen

## sky_citadel_ring_collapse.mp4

In den `LoadVideo`-Node laden, der den Node LTX Video SDR zu HDR versorgt

  * **Grenzen** : bis zu 3840x2160 in beiden Ausrichtungen. Bis zu 273 Frames bei 1080p, 193 bei 1440p und 65 bei 4K



## Layout to Render

Layout to Render verwandelt ein grobes 3D-Layout, etwa einen Ton-Playblast, in einen fertigen Shot. Das Layout legt Kamera, Bewegung und Timing fest, und ein Look-Bild legt Materialien, Beleuchtung und Stil fest. Die Ausgabe behält Größe, Bildrate, Frameanzahl und Audio des Layouts bei.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Layout to Render: LTX VFX“ suchen

**Eingabematerialien**

## whale_sky_sea_layout.mp4

Laden Sie sie in den Node `LoadVideo`. Ein 6 Sekunden langes Ton-Layout, 1280x720 bei 24 fps

## whale_sky_sea_look.png

Laden Sie sie in den Node `LoadImage`. Das erste Frame des Layouts, gerendert im finalen Look

  * **Look-Bild** : Der Look wird zum ersten Frame des Ergebnisses und mittig auf das Video zugeschnitten. Halten Sie Größe, Pose und Position des Motivs mit dem ersten Frame des Layouts deckungsgleich
  * **Keyframes** : `keyframes` fixiert 0 bis 3 zusätzliche Layout-Frames. Legen Sie den Frame-Index und ein im selben Look gerendertes Standbild fest; ein `strength`-Wert nahe 1 hält das Standbild fest, und unter 0.5 kann ein Standbild, das vom Look abweicht, aufblitzen
  * **Prompt** : Beschreiben Sie die Aktion, das Licht und die Atmosphäre. Im Prompt genannte Objekte wie Seevögel können erscheinen, selbst wenn das Layout keine enthält
  * **Grenzwerte** : Layout-Video mit 20 bis 60 fps, bis zu 385 Frames, lange Seite höchstens 1920 px und kurze Seite mindestens 512 px. Platzhalter-Geometrie wird neu gestaltet, nicht ersetzt



## AlphaGen

AlphaGen extrahiert eine Graustufen-Matte, die der Eingabe Frame für Frame entspricht, wobei Weiß den Vordergrund bildet. Senden Sie bis zu fünf Maskierungen, um auszuwählen, welches Motiv maskiert werden soll; ohne Maskierungen wird das Hauptmotiv maskiert. Die Ausgabe ist ein Video; senden Sie es daher durch **Get Video Components** und **Image to Mask** , um es als Maskierung zu verwenden. Die Audiospur wird nicht beibehalten. ![LTX Video AlphaGen Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_alpha_gen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „AlphaGen: LTX VFX“ suchen

Die Vorlage erstellt die Maskierung ab Frame 0 mit dem WeVisOne-VL-Segmentierungs-Subgraph. Ändern Sie `query` des Subgraphs, um ein anderes Motiv auszuwählen, und prüfen Sie die Maskierung vor der Ausführung in der Vorschau.

## woman_holding_lilies.mp4

Laden Sie den Clip in den Node `LoadVideo`. Der zu maskierende Clip

## wevisone_vl_2b_int8_convrot.safetensors

Das Segmentierungsmodell, das der Maskierungs-Subgraph lädt → ComfyUI/models/text_encoders/

  * **Maskierungen** : Legen Sie `mask_count` von 1 bis 5 fest, um Maskierungen auf ausgewählten Frames zu senden, oder lassen Sie den Wert bei 0, um das Hauptmotiv zu maskieren. Jede Maskierung ist Weiß über dem Motiv, das behalten werden soll, und Schwarz über dem Rest. Verwenden Sie reines Weiß und Schwarz, da graue Bereiche in die Matte durchschlagen.
  * **Grenzen** : maximal 3840x2160 in beiden Ausrichtungen, die kurze Seite mindestens 480 und die lange Seite höchstens 32:9 davon. Bis zu 3072 Frames bei 1080p, 2800 bei 1440p und 720 bei 4K.



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Öffnen Sie die Vorlagenbibliothek, suchen Sie nach `LTX VFX` und ziehen Sie eine Vorlage in den Canvas
  3. Ersetzen Sie den Beispielclip im Node **Load Video** durch Ihren eigenen. Legen Sie für Reframe und Upscale die Zielauflösung fest und klicken Sie dann auf **Queue**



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

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/lightricks/ltx-video-vfx.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/lightricks/ltx-video-vfx)

[Ltx 2 5](https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-2-5)[Luma Text to Video](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-video)
