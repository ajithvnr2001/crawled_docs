---
url: https://docs.comfy.org/de/built-in-nodes/TruncateText/
title: Text k\u00fcrzen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:22.817472+00:00
---

# Text kürzen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TruncateText/

Text

# Text kürzen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node kürzt Text, indem er ihn bei einer angegebenen maximalen Länge abschneidet.

Seite kopierenSeite kopieren

Dieser Node kürzt Text, indem er ihn bei einer angegebenen maximalen Länge abschneidet. Er nimmt einen beliebigen Eingabetext entgegen und gibt nur den ersten Teil bis zur eingestellten Zeichenanzahl zurück. Dies ist eine einfache Möglichkeit, um sicherzustellen, dass Text eine bestimmte Größe nicht überschreitet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`text`| Der Textstring, der gekürzt werden soll.| STRING| Ja| N/A  
`max_length`| Maximale Textlänge. Der Text wird nach dieser Anzahl von Zeichen abgeschnitten (Standard: 77).| INT| Ja| 1 bis 10000  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`string`| Der gekürzte Text, der nur die ersten `max_length` Zeichen aus der Eingabe enthält.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TruncateText/de.md)

* * *

**Source fingerprint (SHA-256):** `b23c92af425be8f7b15d793bbe7f321cab6f7f3137a995bb9724948ae00145e4`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TruncateText.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TruncateText)

[Text in Großbuchstaben umwandeln (VERALTET)](https://docs.comfy.org/de/built-in-nodes/TextToUppercase)[Text generieren](https://docs.comfy.org/de/built-in-nodes/TextGenerateV2)
