---
url: https://docs.comfy.org/de/built-in-nodes/RebatchLatents/
title: Latents neu b\u00fcndeln - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:01.347058+00:00
---

# Latents neu bündeln - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RebatchLatents/

Batch

# Latents neu bündeln - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node RebatchLatents ist darauf ausgelegt

Seite kopierenSeite kopieren

Der Node RebatchLatents ist darauf ausgelegt, einen Batch latenter Repräsentationen auf Grundlage einer angegebenen Batch-Größe in eine neue Batch-Konfiguration umzuorganisieren. Er stellt sicher, dass die latenten Samples entsprechend gruppiert werden, wobei Variationen in Dimensionen und Größen berücksichtigt werden, um die weitere Verarbeitung oder Modellinferenz zu erleichtern.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Latents`| Der Parameter `latents` stellt die latenten Eingaberepräsentationen dar, die neu gebatcht werden sollen. Er ist entscheidend für die Bestimmung der Struktur und des Inhalts des Ausgabe-Batches.| `LATENT`  
`batch_size`| Der Parameter `batch_size` gibt die gewünschte Anzahl von Samples pro Batch in der Ausgabe an. Er beeinflusst direkt die Gruppierung und Aufteilung der Eingabe-Latents in neue Batches.| `INT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Die Ausgabe ist ein neu organisierter Batch latenter Repräsentationen, der entsprechend der angegebenen Batch-Größe angepasst wurde. Sie erleichtert die weitere Verarbeitung oder Analyse.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RebatchLatents/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RebatchLatents.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RebatchLatents)

[latent aus Batch abrufen](https://docs.comfy.org/de/built-in-nodes/LatentFromBatch)[Latent-Batch wiederholen](https://docs.comfy.org/de/built-in-nodes/RepeatLatentBatch)
