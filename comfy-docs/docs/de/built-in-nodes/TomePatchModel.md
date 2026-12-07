---
url: https://docs.comfy.org/de/built-in-nodes/TomePatchModel/
title: TomePatchModel - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:18.810965+00:00
---

# TomePatchModel - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TomePatchModel/

Unet

# TomePatchModel - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

TomePatchModel wendet Token-Merging (ToMe) auf ein Diffusionsmodell an, um den Rechenaufwand während der Inferenz zu senken.

Seite kopierenSeite kopieren

TomePatchModel wendet Token-Merging (ToMe) auf ein Diffusionsmodell an, um den Rechenaufwand während der Inferenz zu senken. Dabei werden ähnliche Token im Aufmerksamkeitsmechanismus des Modells zusammengeführt, sodass das Modell weniger Token verarbeitet und die Ausgabequalität weitgehend erhalten bleibt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das Diffusionsmodell, auf das Token-Merging angewendet werden soll| MODEL| Ja| -  
`Verhältnis`| Der Anteil der Token, die zusammengeführt werden (Standard: 0.3). Höhere Werte führen dazu, dass mehr Token zusammengeführt werden, was zu einer stärkeren Beschleunigung, aber möglicherweise zu einer geringeren Qualität führen kann.| FLOAT| Ja| 0.0 - 1.0  
  
Hinweis: Wenn die Anzahl der Token in einem Aufmerksamkeitsblock klein genug ist, dass kein Downsampling erforderlich ist, werden die Merging-Funktionen durch No-Ops ersetzt, und das Modell wird für diesen Block unverändert ausgeführt.

## Ausgaben

Name der Ausgabe| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell mit angewendetem Token-Merging| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TomePatchModel/de.md)

* * *

**Source fingerprint (SHA-256):** `1202c0df17f357440cd156fa0920f70c18a318e32c41dc04cecff11613f0072f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TomePatchModel.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TomePatchModel)

[TSR – Zeitliche Score-Neuskalierung](https://docs.comfy.org/de/built-in-nodes/TemporalScoreRescaling)[Wan-Kontextfenster](https://docs.comfy.org/de/built-in-nodes/WanContextWindowsManual)
