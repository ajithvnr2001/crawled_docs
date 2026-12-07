---
url: https://docs.comfy.org/de/built-in-nodes/QuiverTextToSVGNode/
title: Quiver Text zu SVG (Legacy) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:00.264677+00:00
---

# Quiver Text zu SVG (Legacy) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/QuiverTextToSVGNode/

Quiver

# Quiver Text zu SVG (Legacy) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Quiver Text to SVG erzeugt aus einer Textbeschreibung mithilfe der Modelle von Quiver AI eine Scalable Vector Graphic (SVG).

Seite kopierenSeite kopieren

Der Node Quiver Text to SVG erzeugt aus einer Textbeschreibung mithilfe der Modelle von Quiver AI eine Scalable Vector Graphic (SVG). Optional können Sie Referenzbilder und Stilanweisungen bereitstellen, um den Generierungsprozess zu steuern. **Hinweis:** Dieser Node ist im Quellcode als veraltet (deprecated) gekennzeichnet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Textbeschreibung der gewünschten SVG-Ausgabe. Dies ist die Hauptanweisung dafür, was generiert werden soll.| STRING| Ja| N/A  
`Anweisungen`| Zusätzliche Stil- oder Formatierungsvorgaben. Dies ist ein optionaler, erweiterter Parameter.| STRING| Nein| N/A  
`Referenzbilder`| Bis zu 4 Referenzbilder zur Steuerung der Generierung. Dies ist eine optionale Eingabe.| IMAGE| Nein| 0 bis 4 Bilder  
`Modell`| Modell, das für die SVG-Generierung verwendet werden soll. Die Auswahl eines Modells blendet zusätzliche, modellspezifische Parameter ein: `temperature`, `top_p` und `presence_penalty`.| DYNAMIC_COMBO| Ja| `"arrow-2"`  
`"arrow-2-telos"`  
`Seed`| Seed, der bestimmt, ob der Node erneut ausgeführt werden soll; die tatsächlichen Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 0.| INT| Ja| 0 bis 2147483647  
`reasoning_effort`| Gibt an, wie viel Reasoning das Modell vor dem Zeichnen aufwendet. Höhere Stufen verbessern die Detailtreue und verbrauchen mehr Tokens. Wird nur von den Arrow-2-Modellen verwendet (Standard: “high”).| COMBO| Nein| `"low"`  
`"medium"`  
`"high"`  
`"xhigh"`  
  
**Hinweis:** Die Eingabe `reference_images` akzeptiert maximal 4 Bilder.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`SVG`| Das erzeugte Scalable Vector Graphic (SVG)-Bild.| SVG  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QuiverTextToSVGNode/de.md)

* * *

**Source fingerprint (SHA-256):** `9c85e3be6047e8621f4682aee2be43eee7d6a93d2851ef99ce7adb5ead1fec5e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/QuiverTextToSVGNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/QuiverTextToSVGNode)

[Quiver Bild zu SVG](https://docs.comfy.org/de/built-in-nodes/QuiverImageToSVGNodeV2)[Quiver Text zu SVG](https://docs.comfy.org/de/built-in-nodes/QuiverTextToSVGNodeV2)
