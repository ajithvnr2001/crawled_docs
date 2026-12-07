---
url: https://docs.comfy.org/de/built-in-nodes/KSamplerSelect/
title: KSamplerSelect - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:32.438676+00:00
---

# KSamplerSelect - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/KSamplerSelect/

Samplers

# KSamplerSelect - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der KSamplerSelect-Node dient dazu, einen bestimmten Sampler anhand des angegebenen Sampler-Namens auszuwählen.

Seite kopierenSeite kopieren

Der KSamplerSelect-Node dient dazu, einen bestimmten Sampler anhand des angegebenen Sampler-Namens auszuwählen. Er abstrahiert die Komplexität der Sampler-Auswahl und ermöglicht es Benutzern, für ihre Aufgaben einfach zwischen verschiedenen Sampling-Strategien zu wechseln.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sampler_name`| Gibt den Namen des auszuwählenden Samplers an. Dieser Parameter bestimmt, welche Sampling-Strategie verwendet wird, und beeinflusst das allgemeine Sampling-Verhalten sowie die Ergebnisse.| COMBO[STRING]  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sampler`| Gibt das ausgewählte Sampler-Objekt zurück, das für Sampling-Aufgaben verwendet werden kann.| `SAMPLER`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KSamplerSelect/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/KSamplerSelect.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/KSamplerSelect)

[RandomNoise](https://docs.comfy.org/de/built-in-nodes/RandomNoise)[Sampler AR Video](https://docs.comfy.org/de/built-in-nodes/SamplerARVideo)
