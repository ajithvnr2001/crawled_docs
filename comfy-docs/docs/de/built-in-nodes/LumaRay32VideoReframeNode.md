---
url: https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoReframeNode/
title: Luma Ray 3.2 Video neu einrahmen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:45.106260+00:00
---

# Luma Ray 3.2 Video neu einrahmen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoReframeNode/

Luma

# Luma Ray 3.2 Video neu einrahmen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ändert das Seitenverhältnis eines vorhandenen Videos mit Luma Ray 3.2

Seite kopierenSeite kopieren

Dieser Node ändert das Seitenverhältnis eines vorhandenen Videos mit Luma Ray 3.2, wodurch die neu freigelegten Leinwandbereiche mit generierten Inhalten gefüllt werden. Das Quellvideo kann bis zu 10 Sekunden lang sein, und die Abrechnung erfolgt pro Sekunde der Ausgabe.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Quellvideo, das neu gerahmt werden soll. Bis zu 10 Sekunden.| VIDEO| Ja| -  
`Prompt`| Beschreibt, wie die neu freigelegten Leinwandbereiche gefüllt werden sollen.| STRING| Ja| Min. Länge: 1 Zeichen  
Max. Länge: 6000 Zeichen  
`Seitenverhältnis`| Das Zielseitenverhältnis für das neu gerahmte Video (Standard: “16:9”).| STRING| Ja| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9”  
`Auflösung`| Die Ausgabeauflösung des neu gerahmten Videos (Standard: “720p”).| STRING| Ja| ”360p"  
"540p"  
"720p"  
"1080p”  
`Seed`| Seed für reproduzierbare Generierung.| INT| Ja| -  
  
**Hinweis:** Die `1080p`-Auflösung ist bei vertikalen Seitenverhältnissen (`9:16` und `3:4`) beim Neu-Rahmen nicht verfügbar.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Das neu gerahmte Video mit dem neuen Seitenverhältnis und gefüllten Leinwandbereichen.| VIDEO  
`generation_id`| Der eindeutige Bezeichner für die Generierungsanfrage.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32VideoReframeNode/de.md)

* * *

**Source fingerprint (SHA-256):** `e265f3d5245fb3d56778e4e0e72be7bd05f9a1b5dcb37b71cefe6386b4ba934b`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LumaRay32VideoReframeNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LumaRay32VideoReframeNode)

[Luma Ray 3.2 Videobearbeitung](https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoEditNode)[LumaVideoNode](https://docs.comfy.org/de/built-in-nodes/LumaVideoNode)
