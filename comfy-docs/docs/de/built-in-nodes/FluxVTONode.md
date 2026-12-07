---
url: https://docs.comfy.org/de/built-in-nodes/FluxVTONode/
title: Flux Virtuelle Anprobe - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:20.239067+00:00
---

# Flux Virtuelle Anprobe - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/FluxVTONode/

BFL

# Flux Virtuelle Anprobe - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node führt eine virtuelle Anprobe durch, indem er eine Person mit einem bereitgestellten Bekleidungsbild ankleidet.

Seite kopierenSeite kopieren

Dieser Node führt eine virtuelle Anprobe durch, indem er eine Person mit einem bereitgestellten Bekleidungsbild ankleidet. Er sendet die Personen- und Bekleidungsbilder an den BFL Flux VTO-Dienst, der ein realistisches Bild der Person erzeugt, die das Kleidungsstück trägt. Eine optionale Textanweisung kann beschreiben, wie das Kleidungsstück sitzen oder aussehen soll.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Person`| Bild der Person, die angekleidet werden soll.| IMAGE| Ja| -  
`Kleidungsstück`| Bild des anzuwendenden Kleidungsstücks.| IMAGE| Ja| -  
`Prompt`| Optionale Styling-Anweisung in natürlicher Sprache (z. B. wie das Kleidungsstück sitzen soll). Standardwert ist eine leere Zeichenkette.| STRING| Nein| -  
`Seed`| Der Zufallswert, der für die Erzeugung des Rauschens verwendet wird. Standard: 0.| INT| Nein| 0 bis 18446744073709551615  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das resultierende Bild, das die Person mit dem bereitgestellten Kleidungsstück zeigt.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxVTONode/de.md)

* * *

**Source fingerprint (SHA-256):** `5e0777dedcbd6275e31a16f6f5d78f4166147266c0c88531c5843a027702e594`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/FluxVTONode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/FluxVTONode)

[Flux 1.1 [pro] Ultra Image](https://docs.comfy.org/de/built-in-nodes/FluxProUltraImageNode)[Bria Objekt hinzufügen](https://docs.comfy.org/de/built-in-nodes/BriaAddObject)
