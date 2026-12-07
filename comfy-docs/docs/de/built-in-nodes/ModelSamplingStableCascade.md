---
url: https://docs.comfy.org/de/built-in-nodes/ModelSamplingStableCascade/
title: ModelSamplingStableCascade - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:53.834863+00:00
---

# ModelSamplingStableCascade - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ModelSamplingStableCascade/

Stable Cascade

# ModelSamplingStableCascade - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ModelSamplingStableCascade wendet Stable-Cascade-Sampling-Einstellungen auf ein Modell an

Seite kopierenSeite kopieren

Der Node ModelSamplingStableCascade wendet Stable-Cascade-Sampling-Einstellungen auf ein Modell an, indem er einen Shift-Wert auf die Sampling-Parameter anwendet. Er gibt eine gepatchte Kopie des Eingabemodells mit der benutzerdefinierten Stable-Cascade-Sampling-Konfiguration zurück, wobei das ursprüngliche Modell unverändert bleibt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das Eingabemodell, auf das Stable-Cascade-Sampling angewendet werden soll| MODEL| Ja| -  
`shift`| Der Shift-Wert, der auf die Sampling-Parameter angewendet wird (Standard: 2.0)| FLOAT| Ja| 0.0 - 100.0 (Schritt 0.01)  
  
## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell mit angewendetem Stable-Cascade-Sampling| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingStableCascade/de.md)

* * *

**Source fingerprint (SHA-256):** `358681a7c698d4335cde60780d5a8b134b75df4ea40102bf51544c53bbb08c42`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ModelSamplingStableCascade.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ModelSamplingStableCascade)

[SenseNova-Sampling-Optionen](https://docs.comfy.org/de/built-in-nodes/SenseNovaSamplingOptions)[ModelSamplingSD3](https://docs.comfy.org/de/built-in-nodes/ModelSamplingSD3)
