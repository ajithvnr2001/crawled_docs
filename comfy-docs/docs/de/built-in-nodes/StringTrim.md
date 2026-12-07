---
url: https://docs.comfy.org/de/built-in-nodes/StringTrim/
title: Text bereinigen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:15.750273+00:00
---

# Text bereinigen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/StringTrim/

Text

# Text bereinigen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node StringTrim entfernt Leerzeichen (wie Leerzeichen, Tabulatoren und Zeilenumbrüche) am Anfang, am Ende oder auf beiden Seiten einer Textzeichenfolge.

Seite kopierenSeite kopieren

Der Node StringTrim entfernt Leerzeichen (wie Leerzeichen, Tabulatoren und Zeilenumbrüche) am Anfang, am Ende oder auf beiden Seiten einer Textzeichenfolge. Sie können wählen, ob Sie vom linken Rand, rechten Rand oder beiden Seiten der Zeichenfolge trimmen möchten. Dies ist nützlich, um Texteingaben durch Entfernen unerwünschter Leerzeichen zu bereinigen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`string`| Die zu verarbeitende Textzeichenfolge. Unterstützt mehrzeilige Eingabe.| STRING| Ja| -  
`mode`| Gibt an, welche Seite(n) der Zeichenfolge getrimmt werden soll(en). „Both“ entfernt Leerzeichen an beiden Enden, „Left“ nur am Anfang, „Right“ nur am Ende.| COMBO| Ja| ”Both"  
"Left"  
"Right”  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`output`| Die getrimmte Textzeichenfolge, bei der Leerzeichen gemäß dem ausgewählten Modus entfernt wurden.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StringTrim/de.md)

* * *

**Source fingerprint (SHA-256):** `b7d0694b752f3017a5f8ee9a6ca1d88260f761576b5960f2cb210e34efb09d18`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/StringTrim.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/StringTrim)

[Teilzeichenfolge](https://docs.comfy.org/de/built-in-nodes/StringSubstring)[Leerzeichen entfernen (VERALTET)](https://docs.comfy.org/de/built-in-nodes/StripWhitespace)
