---
url: https://docs.comfy.org/de/built-in-nodes/APG/
title: Adaptive projizierte F\u00fchrung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:36:57.861462+00:00
---

# Adaptive projizierte Führung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/APG/

Custom

# Adaptive projizierte Führung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der APG-Node (Adaptive Projected Guidance) modifiziert den Sampling-Prozess, indem er anpasst, wie Guidance während der Diffusion angewendet wird.

Seite kopierenSeite kopieren

Der APG-Node (Adaptive Projected Guidance) modifiziert den Sampling-Prozess, indem er anpasst, wie Guidance während der Diffusion angewendet wird. Er trennt den Guidance-Vektor in parallele und orthogonale Komponenten relativ zur bedingten Ausgabe, was eine kontrolliertere Bilderzeugung ermöglicht. Der Node stellt Parameter bereit, um die Guidance zu skalieren, ihre Magnitude zu normalisieren und Momentum für sanftere Übergänge zwischen Diffusionsschritten anzuwenden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das Diffusionsmodell, auf das adaptive projizierte Guidance angewendet werden soll| MODEL| Ja| -  
`eta`| Steuert die Skalierung des parallelen Guidance-Vektors. Standard-CFG-Verhalten bei Einstellung 1 (Standard: 1.0).| FLOAT| Nein| -10.0 bis 10.0  
`norm_threshold`| Normalisiert den Guidance-Vektor auf diesen Wert, Normalisierung bei Einstellung 0 deaktiviert (Standard: 5.0).| FLOAT| Nein| 0.0 bis 50.0  
`momentum`| Steuert einen laufenden Mittelwert der Guidance während der Diffusion, bei Einstellung 0 deaktiviert (Standard: 0.0).| FLOAT| Nein| -5.0 bis 1.0  
  
Hinweis: Wenn der Rauschpegel (`sigma`) während des Samplings ansteigt, wird der laufende Mittelwert des Momentums auf null zurückgesetzt. Wenn das Modell nur eine einzelne Konditionierungsausgabe bereitstellt (keine separate unbedingte Konditionierung), wird die Guidance-Anpassung übersprungen und die Konditionierung bleibt unverändert.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`model`| Gibt das modifizierte Modell zurück, auf dessen Sampling-Prozess adaptive projizierte Guidance angewendet wurde| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/APG/de.md)

* * *

**Source fingerprint (SHA-256):** `df0c76aee28479d49c4e471e54d1d32082adc6921a6a50b506675144a79e018a`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/APG.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/APG)

[MiniMax H3 Kontextfenster](https://docs.comfy.org/de/built-in-nodes/MiniMaxH3ContextWindows)[SamplerCustom](https://docs.comfy.org/de/built-in-nodes/SamplerCustom)
