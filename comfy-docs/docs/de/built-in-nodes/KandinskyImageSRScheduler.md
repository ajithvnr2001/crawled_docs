---
url: https://docs.comfy.org/de/built-in-nodes/KandinskyImageSRScheduler/
title: Kandinsky ImageSR-Scheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.659827+00:00
---

# Kandinsky ImageSR-Scheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/KandinskyImageSRScheduler/

Schedulers

# Kandinsky ImageSR-Scheduler - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Knoten Kandinsky ImageSR Scheduler erstellt den Sigma-Zeitplan für Kandinsky ImageSR

Seite kopierenSeite kopieren

Der Knoten Kandinsky ImageSR Scheduler erstellt den Sigma-Zeitplan für Kandinsky ImageSR, das ein hochskaliertes Bild in einem einzelnen Euler-Schritt verfeinert. Skalieren Sie das Bild mit bikubischer Interpolation um `scale` hoch, teilen Sie es in Kacheln von 1024x1024 oder größer mit 25 % Überlappung auf, kodieren Sie diese mit dem FLUX.1 VAE, führen Sie den einzelnen Sampling-Schritt aus und führen Sie die dekodierten Kacheln mit derselben Überlappung zusammen. Größere Kacheln erzielen etwas bessere Werte und benötigen mehr VRAM.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Skalierung`| Der Faktor, um den das Bild hochskaliert wurde; 4 für größere Werte. Werte zwischen 1, 2 und 4 interpolieren zwischen den Referenzstufen (Standard: 2.0).| FLOAT| Ja| 1.0 bis 4.0 (Schritt 0.01)  
`Kreativität`| Höhere Werte erzeugen mehr neue Details. Bruchwerte interpolieren zwischen den Referenzstufen (Standard: 4.0).| FLOAT| Ja| 0.0 bis 8.0 (Schritt 0.1)  
  
**Hinweis:** `creativity` legt das Start-Sigma des einzelnen Schritts fest. Die Ausgabe ist ein Zeitplan mit zwei Werten, der bei null endet.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`SIGMAS`| Ein Sigma-Zeitplan mit zwei Werten für den einzelnen Euler-Schritt von Kandinsky ImageSR.| SIGMAS  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KandinskyImageSRScheduler/de.md)

* * *

**Source fingerprint (SHA-256):** `586cab5f56865ad4282f4f5aefc34e00318bfdd6f350889b4012172391c32ba9`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/KandinskyImageSRScheduler.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/KandinskyImageSRScheduler)

[Ideogram 4 Scheduler](https://docs.comfy.org/de/built-in-nodes/Ideogram4Scheduler)[KarrasScheduler](https://docs.comfy.org/de/built-in-nodes/KarrasScheduler)
