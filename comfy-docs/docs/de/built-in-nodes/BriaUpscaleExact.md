---
url: https://docs.comfy.org/de/built-in-nodes/BriaUpscaleExact/
title: Bria Upscale Exact - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:08.854377+00:00
---

# Bria Upscale Exact - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BriaUpscaleExact/

Image

# Bria Upscale Exact - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Skalieren Sie ein Bild mit Bria Upscale Exact bis zu 4x hoch, wobei die ursprünglichen Details bewahrt werden, anstatt neue Textur zu erfinden.

Seite kopierenSeite kopieren

Skalieren Sie ein Bild mit Bria Upscale Exact bis zu 4x hoch, wobei die ursprünglichen Details bewahrt werden, anstatt neue Textur zu erfinden. Eingaben bis zu 16.777.216 Pixel (4096x4096) werden akzeptiert und das Ergebnis kann 70 Megapixel erreichen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das hochzuskalierende Bild. Genau ein Bild pro Durchlauf; ein Batch wird abgelehnt.| IMAGE| Ja| Einzelbild  
`upscale_factor`| Faktor, mit dem die Bildbreite und -höhe jeweils multipliziert werden. Die Ausgabe ist auf 70 Megapixel begrenzt. (Standard: 2.0)| FLOAT| Ja| 1.0 bis 4.0 (Schritt 0.1)  
`seed`| Der Seed steuert die feinen Details, die das Modell hinzufügt; derselbe Seed, dasselbe Bild und dieselben Einstellungen ergeben dasselbe Ergebnis. (Standard: 42)| INT| Ja| 1 bis 4294967295  
`auto_downscale`| Verringert den Faktor, wenn die Ausgabe 70 Megapixel überschreiten würde, und skaliert Bilder mit über 16,8 Megapixeln zunächst herunter. (Standard: False)| BOOLEAN| Ja| True  
False  
`moderation`| Moderationseinstellungen. Wenn er auf `"true"` gesetzt wird, werden `visual_input_moderation` und `visual_output_moderation` eingeblendet, die beide standardmäßig deaktiviert sind.| DYNAMIC_COMBO| Ja| `"false"`  
`"true"`  
  
Wenn `moderation` auf `"true"` gesetzt ist, erscheinen zwei Unteroptionen:

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`visual_input_moderation`| Aktiviert die Bria-Moderation des hochgeladenen Bildes; blockierte Bilder werden während der Verarbeitung abgelehnt. (Standard: False)| BOOLEAN| Ja| True  
False  
`visual_output_moderation`| Moderiert das hochskalierte Bild, bevor es zurückgegeben wird. (Standard: False)| BOOLEAN| Ja| True  
False  
  
**Einschränkungen:**

  * Die Bildeingabe muss genau ein Bild enthalten. Verbinden Sie ein einzelnes Bild, keinen Batch.
  * Die kurze Seite des Bildes muss mindestens 256 Pixel betragen, und das Seitenverhältnis darf höchstens 15,9:1 betragen. Schneiden Sie extrem langgestreckte Bilder zuerst zu, andernfalls stoppt der Node mit einem Fehler.
  * Bilder, die größer als 16.777.216 Pixel (4096x4096) sind, lösen einen Fehler aus, es sei denn, `auto_downscale` ist aktiviert; in diesem Fall wird das Bild vor dem Hochskalieren herunterskaliert.
  * Ein Ergebnis, das größer als 70 Megapixel ist, löst einen Fehler aus, es sei denn, `auto_downscale` ist aktiviert; in diesem Fall wird der Faktor automatisch verringert.



## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`IMAGE`| Das hochskalierte Bild.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaUpscaleExact/de.md)

* * *

**Source fingerprint (SHA-256):** `742dea806e8fd2ac108a17f4e9c75498b26eff92c4982de7b4b7ecbb4e6253a8`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BriaUpscaleExact.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BriaUpscaleExact)

[MiniMax H3 Image](https://docs.comfy.org/de/built-in-nodes/MinimaxH3ImageNode)[Anthropic Claude](https://docs.comfy.org/de/built-in-nodes/ClaudeNode)
