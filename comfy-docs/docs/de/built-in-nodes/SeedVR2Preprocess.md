---
url: https://docs.comfy.org/de/built-in-nodes/SeedVR2Preprocess/
title: SeedVR2-Eingabe vorverarbeiten - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:11.628040+00:00
---

# SeedVR2-Eingabe vorverarbeiten - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SeedVR2Preprocess/

Pre Processors

# SeedVR2-Eingabe vorverarbeiten - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node bereitet ein in der Größe angepasstes Bild oder Video für das SeedVR2-Modell vor, indem er es auf die Form auffüllt, die das Modell erwartet.

Seite kopierenSeite kopieren

Dieser Node bereitet ein in der Größe angepasstes Bild oder Video für das SeedVR2-Modell vor, indem er es auf die Form auffüllt, die das Modell erwartet. Pixelwerte werden auf den Bereich 0–1 begrenzt, Höhe und Breite werden auf Vielfache von 16 aufgefüllt, und die Frame-Anzahl wird durch Wiederholen des letzten Frames aufgefüllt, bis sie einem 4n+1-Muster (1, 5, 9, 13, …) folgt. Der Alpha-Kanal wird während der Verarbeitung entfernt; der zugehörige Node Post-Process SeedVR2 Output stellt ihn später aus dem ursprünglichen, in der Größe angepassten Bild wieder her.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`resized_images`| Das zu verarbeitende, in der Größe angepasste Bild.| IMAGE| Ja| -  
  
Hinweis: Die Eingabe kann ein einzelner Frame, eine Sequenz von Frames oder ein Batch von Videos sein (4-D- oder 5-D-IMAGE-Tensoren). Wenn sie mehr als 3 Kanäle hat, wird der Alpha-Kanal entfernt und nur RGB beibehalten. Die kürzere Kante der Eingabe muss mindestens 2 Pixel betragen. Räumliches Padding wird mit Schwarz (Wert 0) gefüllt, und gültige Frame-Anzahlen folgen einem 4n+1-Muster (1, 5, 9, 13, …).

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`images`| Das aufgefüllte Bild für die VAE-Kodierung.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedVR2Preprocess/de.md)

* * *

**Source fingerprint (SHA-256):** `f4fa433d299feba40696f27ff365c59988e5102112f09536724b5db5b09416bb`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SeedVR2Preprocess.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SeedVR2Preprocess)

[SeedVR2-Ausgabe nachbearbeiten](https://docs.comfy.org/de/built-in-nodes/SeedVR2PostProcessing)[GLSL Shader](https://docs.comfy.org/de/built-in-nodes/GLSLShader)
