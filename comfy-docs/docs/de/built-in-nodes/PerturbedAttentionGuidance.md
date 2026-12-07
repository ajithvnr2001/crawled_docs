---
url: https://docs.comfy.org/de/built-in-nodes/PerturbedAttentionGuidance/
title: PerturbedAttentionGuidance - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:56.742526+00:00
---

# PerturbedAttentionGuidance - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PerturbedAttentionGuidance/

Unet

# PerturbedAttentionGuidance - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node PerturbedAttentionGuidance wendet Perturbed Attention Guidance auf ein Diffusionsmodell an, um die Generierungsqualität zu verbessern.

Seite kopierenSeite kopieren

Der Node PerturbedAttentionGuidance wendet Perturbed Attention Guidance auf ein Diffusionsmodell an, um die Generierungsqualität zu verbessern. Während des Samplings führt er eine zusätzliche Vorhersage durch, bei der die Self-Attention des Middle Blocks durch eine vereinfachte Version ersetzt wird, die die Value-Projektionen direkt weiterleitet; anschließend wird die skalierte Differenz zwischen der normalen bedingten Vorhersage und dieser perturbierten Vorhersage zum entrauschten Ergebnis addiert. Wenn `scale` auf 0 gesetzt wird, ist der Effekt vollständig deaktiviert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das Diffusionsmodell, auf das Perturbed Attention Guidance angewendet werden soll| MODEL| Ja| -  
`Skalierung`| Die Stärke des Perturbed Attention Guidance-Effekts (Standard: 3.0). Bei Einstellung auf 0 hat der Node keine Wirkung und gibt das ursprüngliche entrauschte Ergebnis unverändert zurück.| FLOAT| Ja| 0.0 - 100.0 (Schritt: 0.01)  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell, bei dem der Perturbed Attention Guidance-Patch an seinen Sampling-Prozess angehängt ist| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PerturbedAttentionGuidance/de.md)

* * *

**Source fingerprint (SHA-256):** `1cf824486ae695a9e563c70a4798aaf4c9c067ae3b53172c9767e3c5093d0096`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PerturbedAttentionGuidance.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PerturbedAttentionGuidance)

[PatchModelAddDownscale (Kohya Deep Shrink)](https://docs.comfy.org/de/built-in-nodes/PatchModelAddDownscale)[TSR – Zeitliche Score-Neuskalierung](https://docs.comfy.org/de/built-in-nodes/TemporalScoreRescaling)
