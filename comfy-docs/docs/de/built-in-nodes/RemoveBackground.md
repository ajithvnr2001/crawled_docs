---
url: https://docs.comfy.org/de/built-in-nodes/RemoveBackground/
title: Hintergrund entfernen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:03.538365+00:00
---

# Hintergrund entfernen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RemoveBackground/

Background Removal

# Hintergrund entfernen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Remove Background“ erzeugt eine Vordergrundmaske, die das Hauptmotiv vom Hintergrund eines Eingabebildes trennt.

Seite kopierenSeite kopieren

## Übersicht

Der Node „Remove Background“ erzeugt eine Vordergrundmaske, die das Hauptmotiv vom Hintergrund eines Eingabebildes trennt. Er verwendet ein Modell zur Hintergrundentfernung, um das Bild zu analysieren und eine Maske zu erzeugen, die die Vordergrundelemente hervorhebt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Wertebereich  
---|---|---|---|---  
`bg_removal_model`| Modell zur Hintergrundentfernung, das zur Erzeugung der Maske verwendet wird| BACKGROUND_REMOVAL_MODEL| Ja| N/A  
`image`| Eingabebild, aus dem der Hintergrund entfernt werden soll| IMAGE| Ja| N/A  
`resolution`| Quadratische Größe, auf die das Bild vor der Inferenz skaliert wird. Verwende die Größe, mit der das Modell trainiert wurde, z. B. 1024 für BiRefNet und 2048 für BiRefNet_HR. Erweiterte Option (Standard: 1024).| INT| Nein| 256 bis 4096 (Schritt 32)  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`mask`| Erzeugte Vordergrundmaske| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RemoveBackground/de.md)

* * *

**Source fingerprint (SHA-256):** `d756a39e427266373464f98990c670891be3836ef851709574a00301f87fe0f6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RemoveBackground.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RemoveBackground)

[Kontrast anpassen](https://docs.comfy.org/de/built-in-nodes/AdjustContrast)[Doppelte Bilder entfernen](https://docs.comfy.org/de/built-in-nodes/ImageDeduplication)
