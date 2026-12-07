---
url: https://docs.comfy.org/de/built-in-nodes/ImageCompare/
title: Bilder vergleichen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:29.530712+00:00
---

# Bilder vergleichen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageCompare/

Bild

# Bilder vergleichen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Image Compare bietet eine visuelle Oberfläche, um zwei Bilder mithilfe eines ziehbaren Schiebereglers Seite an Seite zu vergleichen.

Seite kopierenSeite kopieren

## Überblick

Der Node Image Compare bietet eine visuelle Oberfläche, um zwei Bilder mithilfe eines ziehbaren Schiebereglers Seite an Seite zu vergleichen. Er ist als Ausgabe-Node konzipiert, das heißt, er gibt keine Daten an andere Nodes weiter, sondern zeigt die Bilder direkt in der Benutzeroberfläche zur Prüfung an.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image_a`| Das erste zu vergleichende Bild.| IMAGE| Nein| -  
`image_b`| Das zweite zu vergleichende Bild.| IMAGE| Nein| -  
`compare_view`| Das Steuerelement, das die Schieberegler-Vergleichsansicht in der Benutzeroberfläche aktiviert.| IMAGECOMPARE| Ja| -  
  
**Hinweis:** Dieser Node ist ein Ausgabe-Node. Obwohl `image_a` und `image_b` optional sind, muss mindestens ein Bild bereitgestellt werden, damit der Node eine sichtbare Wirkung hat. Der Node zeigt einen leeren Bereich für jede Bildeingabe an, die nicht verbunden ist. Jeder bereitgestellte Bild-Batch wird im temporären Speicher unter den Präfixen `comfy.compare.a` bzw. `comfy.compare.b` gespeichert und anschließend in der Schieberegleransicht angezeigt.

## Ausgaben

Dieser Node ist ein Ausgabe-Node und erzeugt keine Datenausgaben zur Verwendung in anderen Nodes. Seine Funktion besteht darin, die bereitgestellten Bilder in der ComfyUI-Oberfläche anzuzeigen.

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageCompare/de.md)

* * *

**Source fingerprint (SHA-256):** `bc065572c5631ed80c0590aabae775c51d0f607895a87cb2cca78037ab9a6638`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageCompare.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageCompare)

[Bilder stapeln (VERALTET)](https://docs.comfy.org/de/built-in-nodes/ImageBatch)[Bild mit Ebenen erstellen](https://docs.comfy.org/de/built-in-nodes/ImageCompositor)
