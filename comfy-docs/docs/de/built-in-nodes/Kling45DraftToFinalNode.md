---
url: https://docs.comfy.org/de/built-in-nodes/Kling45DraftToFinalNode/
title: Kling 4.5 Entwurf zu Final - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:27.185232+00:00
---

# Kling 4.5 Entwurf zu Final - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Kling45DraftToFinalNode/

Video

# Kling 4.5 Entwurf zu Final - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Rendert einen Kling-4.5-480p-Entwurf als dasselbe Video in 1080p, mit denselben Aufnahmen, derselben Bewegung und demselben Audio.

Seite kopierenSeite kopieren

Rendert einen Kling-4.5-480p-Entwurf als dasselbe Video in 1080p, mit denselben Aufnahmen, derselben Bewegung und demselben Audio. Geben Sie die Ausgabe `draft_id` eines 480p-Kling-4.5-Text-zu-Video- oder Bild-zu-Video-Laufs an oder eine eingefügte Entwurfs-ID. Jeder Lauf wird erneut zum 1080p-Tarif für die Länge des Entwurfs abgerechnet.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Modellauswahl. `"kling-4.5-preview"` finalisiert Entwürfe mit 1080p. Die Auswahl eines Modells blendet die zugehörigen Eingaben unten ein.| DYNAMIC_COMBO| Ja| `"kling-4.5-preview"`  
  
### kling-4.5-preview Eingaben

Diese Eingaben erscheinen, wenn `model` auf `"kling-4.5-preview"` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`draft_id`| Die Ausgabe `draft_id` eines Kling-4.5-Text-zu-Video- oder Bild-zu-Video-Laufs mit 480p oder eine eingefügte Entwurfs-ID. Setzen Sie die Seed-Steuerung dieses Text-zu-Video- oder Bild-zu-Video-Nodes vor dem Generieren des Entwurfs auf fest; eine nachträgliche Änderung der Steuerung stellt den überprüften Seed nicht wieder her, sodass der nächste Lauf einen neuen Entwurf erzeugt, anstatt den von Ihnen überprüften erneut zu verwenden. Nur ein Entwurf, den dieses Konto in den letzten 14 Tagen generiert hat, kann finalisiert werden. Standard: leerer String.| STRING| Ja| -  
`resolution`| Auflösung des gerenderten finalen Videos. Kling 4.5 Draft to Final rendert ausschließlich 1080p.| COMBO| Ja| `"1080p"`  
  
**Einschränkungen und Verhalten:**

  * Die `draft_id` muss ein nicht leerer String sein.
  * Nur ein Entwurf, der vom aktuellen Konto in den letzten 14 Tagen generiert wurde, kann finalisiert werden.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Das generierte Video, das nach Abschluss der Aufgabe vom Anbieter heruntergeladen wird.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Kling45DraftToFinalNode/de.md)

* * *

**Source fingerprint (SHA-256):** `3b717e33919589b86b6da0ce1d31e932a4bca1b87c6b5c161ad786dcbac594e2`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Kling45DraftToFinalNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Kling45DraftToFinalNode)

[HappyWan-Video erweitern](https://docs.comfy.org/de/built-in-nodes/HappyWanVideoExtendApi)[Kling 4.5 Bild zu Video](https://docs.comfy.org/de/built-in-nodes/Kling45ImageToVideoNode)
