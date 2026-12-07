---
url: https://docs.comfy.org/de/built-in-nodes/Flux2Scheduler/
title: Flux2Scheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:18.222605+00:00
---

# Flux2Scheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Flux2Scheduler/

Schedulers

# Flux2Scheduler - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Flux2Scheduler erzeugt eine Folge von Rauschpegeln (Sigmas) für den Entrauschungsprozess, die speziell auf das Flux-Modell zugeschnitten ist.

Seite kopierenSeite kopieren

Flux2Scheduler erzeugt eine Folge von Rauschpegeln (Sigmas) für den Entrauschungsprozess, die speziell auf das Flux-Modell zugeschnitten ist. Er berechnet einen Zeitplan basierend auf der Anzahl der Entrauschungsschritte und den Abmessungen des Zielbilds, was den Fortschritt der Rauschentfernung während der Bilderzeugung beeinflusst.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Schritte`| Die Anzahl der durchzuführenden Entrauschungsschritte. Ein höherer Wert führt in der Regel zu detaillierteren Ergebnissen, benötigt jedoch mehr Verarbeitungszeit (Standard: 20).| INT| Ja| 1 bis 4096  
`Breite`| Die Breite des zu erzeugenden Bildes in Pixeln. Dieser Wert beeinflusst die Berechnung des Rausch-Zeitplans (Standard: 1024).| INT| Ja| 16 bis 16384  
`Höhe`| Die Höhe des zu erzeugenden Bildes in Pixeln. Dieser Wert beeinflusst die Berechnung des Rausch-Zeitplans (Standard: 1024).| INT| Ja| 16 bis 16384  
  
Hinweis: Der Zeitplan wird aus der Länge der Bildsequenz berechnet, die sich aus `width` und `height` als `(width * height) / 256` ergibt; dies spiegelt das 16-fache latente Downsampling des Modells wider. Größere Bilder erzeugen längere Sequenzen, wodurch sich der Rausch-Zeitplan entsprechend verschiebt.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Eine Folge von Rauschpegelwerten (`sigmas`), die den Entrauschungs-Zeitplan für den Sampler definieren.| SIGMAS  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Flux2Scheduler/de.md)

* * *

**Source fingerprint (SHA-256):** `9606177f37f7bc03aef524623f03b7f24bcdc3d9327dcdf74863fe2befeb2b65`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Flux2Scheduler.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Flux2Scheduler)

[ExponentialScheduler](https://docs.comfy.org/de/built-in-nodes/ExponentialScheduler)[GITSScheduler](https://docs.comfy.org/de/built-in-nodes/GITSScheduler)
