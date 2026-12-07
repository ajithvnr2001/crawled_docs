---
url: https://docs.comfy.org/de/built-in-nodes/ModelAttentionBackend/
title: Modell-Attention-Backend - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:51.390393+00:00
---

# Modell-Attention-Backend - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ModelAttentionBackend/

Patch

# Modell-Attention-Backend - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node wählt die Dense-Attention-Implementierung für ein Modell aus, klont das Modell

Seite kopierenSeite kopieren

Dieser Node wählt die Dense-Attention-Implementierung für ein Modell aus, klont das Modell, wendet das ausgewählte Backend an und gibt den gepatchten Klon zurück. In Kombination mit Block Sparse Attention wird dieses Backend verwendet, wann immer Sparse Attention inaktiv oder nicht unterstützt ist. Wenn das ausgewählte Backend nicht verfügbar ist, fällt der Node automatisch auf PyTorch Attention zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das zu patchende Modell.| MODEL| Ja|   
`attention`| Das anzuwendende Dense-Attention-Backend. Comfy Kitchen Attention verwendet quantisierte INT8-Attention und ist nur auf Nvidia- und AMD-GPUs verfügbar. Standard: “pytorch attention”. Wenn das ausgewählte Backend nicht verfügbar ist, wird PyTorch Attention als Fallback verwendet.| COMBO| Ja| ”pytorch attention"  
"comfy kitchen attention”  
  
Hinweis: Die Option “comfy kitchen attention” wird nur aufgeführt, wenn das Comfy Kitchen INT8-Attention-Modul in der aktuellen Umgebung verfügbar ist.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model`| Ein Klon des Eingabemodells, auf den das ausgewählte Attention-Backend angewendet wurde.| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelAttentionBackend/de.md)

* * *

**Source fingerprint (SHA-256):** `4f6e4800c2a3bb09b47b7c8f0481e1b6de3070f57234e610df5d3ce60dfdb309`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ModelAttentionBackend.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ModelAttentionBackend)

[Kontextfenster (manuell)](https://docs.comfy.org/de/built-in-nodes/ContextWindowsManual)[ModelNoiseScale](https://docs.comfy.org/de/built-in-nodes/ModelNoiseScale)
