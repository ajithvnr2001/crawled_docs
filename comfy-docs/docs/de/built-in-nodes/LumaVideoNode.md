---
url: https://docs.comfy.org/de/built-in-nodes/LumaVideoNode/
title: LumaVideoNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:45.668496+00:00
---

# LumaVideoNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LumaVideoNode/

Luma

# LumaVideoNode - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Generiert Videos synchron auf Grundlage eines Text-Prompts und der Ausgabeeinstellungen.

Seite kopierenSeite kopieren

Generiert Videos synchron auf Grundlage eines Text-Prompts und der Ausgabeeinstellungen. Dieser Node erstellt Videoinhalte anhand von Textbeschreibungen und verschiedenen Generierungsparametern und erzeugt die endgültige Videoausgabe, sobald der Generierungsprozess abgeschlossen ist. **Hinweis:** Dieser Node ist im Quellcode als veraltet markiert. Luma entfernt die Endpunkte, die dieser Node aufruft, am 24. Oktober 2026; verwenden Sie stattdessen die Luma Ray 3.2-Nodes.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`prompt`| Prompt für die Videogenerierung (Standard: leerer String). Muss mindestens 3 Zeichen lang sein.| STRING| Ja| -  
`model`| Das zu verwendende Videogenerierungsmodell.| COMBO| Ja| `"ray-1-6"`  
`"ray-2"`  
`aspect_ratio`| Das Seitenverhältnis für das generierte Video (Standard: “16:9”).| COMBO| Ja| `"16:9"`  
`"9:16"`  
`"1:1"`  
`"4:3"`  
`"3:4"`  
`"21:9"`  
`"9:21"`  
`resolution`| Die Ausgabeauflösung für das Video (Standard: “540p”). Dieser Parameter wird ignoriert, wenn das Modell `ray-1-6` verwendet wird.| COMBO| Ja| `"540p"`  
`"720p"`  
`"1080p"`  
`duration`| Die Dauer des generierten Videos. Dieser Parameter wird ignoriert, wenn das Modell `ray-1-6` verwendet wird.| COMBO| Ja| `"5s"`  
`"9s"`  
`loop`| Ob das Video in einer Schleife wiedergegeben werden soll (Standard: False).| BOOLEAN| Ja| -  
`seed`| Seed, der bestimmt, ob der Node erneut ausgeführt werden soll; die tatsächlichen Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 0).| INT| Ja| 0 bis 18446744073709551615  
`luma_concepts`| Optionale Camera Concepts, um die Kamerabewegung über den Luma Concepts-Node festzulegen.| CUSTOM| Nein| -  
  
**Hinweis:** Bei Verwendung des Modells `ray-1-6` werden die Parameter `duration` und `resolution` automatisch ignoriert und haben keinen Einfluss auf die Generierung.

## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`output`| Die generierte Videodatei.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `86ebb2d035d35f142709546566d1041b66765ae3e0c2751e71c05df138a5ecf2`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LumaVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LumaVideoNode)

[Luma Ray 3.2 Video neu einrahmen](https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoReframeNode)[MiniMax H3 Context IR (Prompt-Verbesserer)](https://docs.comfy.org/de/built-in-nodes/MinimaxHailuo03ContextIRNode)
