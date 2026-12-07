---
url: https://docs.comfy.org/de/built-in-nodes/SaveLoRANode/
title: SaveLoRANode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:10.764181+00:00
---

# SaveLoRANode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SaveLoRANode/

Model Merging

# SaveLoRANode - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node SaveLoRA speichert LoRA-Modelle (Low-Rank Adaptation) in Ihrem Ausgabeverzeichnis.

Seite kopierenSeite kopieren

Der Node SaveLoRA speichert LoRA-Modelle (Low-Rank Adaptation) in Ihrem Ausgabeverzeichnis. Er nimmt ein LoRA-Modell als Eingabe entgegen und erstellt eine safetensors-Datei mit einem automatisch generierten Dateinamen. Sie können das Dateinamenpräfix anpassen und optional die Anzahl der Trainingsschritte im Dateinamen angeben, um eine bessere Organisation zu ermöglichen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`lora`| Das zu speichernde LoRA-Modell. Verwenden Sie nicht das Modell mit LoRA-Schichten.| LORA_MODEL| Ja| -  
`prefix`| Das Präfix, das für die gespeicherte LoRA-Datei verwendet werden soll (Standard: “loras/ComfyUI_trained_lora”).| STRING| Ja| -  
`steps`| Optional: Die Anzahl der Schritte, für die das LoRA-Modell trainiert wurde; wird zum Benennen der gespeicherten Datei verwendet.| INT| Nein| -  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
 _None_|  Dieser Node gibt keine Ausgaben zurück, sondern speichert das LoRA-Modell im Ausgabeverzeichnis.| -  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveLoRANode/de.md)

* * *

**Source fingerprint (SHA-256):** `06a1067433aa4b720b51050b09fbad4870caf12c5e92f788d44ea022a39efef4`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SaveLoRANode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SaveLoRANode)

[DeprecatedDiffusersLoader](https://docs.comfy.org/de/built-in-nodes/DeprecatedDiffusersLoader)[MultiGPU cfg-Aufteilung](https://docs.comfy.org/de/built-in-nodes/MultiGPU_WorkUnits)
