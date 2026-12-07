---
url: https://docs.comfy.org/de/built-in-nodes/RegexMatch/
title: Text abgleichen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:03.373094+00:00
---

# Text abgleichen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RegexMatch/

Text

# Text abgleichen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der RegexMatch-Node prüft, ob eine Textzeichenfolge eine Übereinstimmung für ein gegebenes Muster eines regulären Ausdrucks enthält.

Seite kopierenSeite kopieren

Der RegexMatch-Node prüft, ob eine Textzeichenfolge eine Übereinstimmung für ein gegebenes Muster eines regulären Ausdrucks enthält. Er durchsucht die Eingabezeichenfolge und gibt ein einfaches Ja/Nein-Ergebnis zurück, das angibt, ob das Muster irgendwo im Text gefunden wurde. Sie können die Funktionsweise der Suche anpassen, indem Sie Optionen wie die Suche ohne Berücksichtigung der Groß-/Kleinschreibung oder den Multiline-Modus aktivieren.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`string`| Die Textzeichenfolge, in der nach Übereinstimmungen gesucht wird| STRING| Ja| -  
`regex_pattern`| Das Muster des regulären Ausdrucks, das mit der Zeichenfolge abgeglichen werden soll| STRING| Ja| -  
`case_insensitive`| Ob die Groß-/Kleinschreibung bei der Übereinstimmung ignoriert werden soll (Standard: True)| BOOLEAN| Nein| -  
`multiline`| Ob der Multiline-Modus für den Regex-Abgleich aktiviert werden soll (Standard: False)| BOOLEAN| Nein| -  
`dotall`| Ob der Dotall-Modus für den Regex-Abgleich aktiviert werden soll (Standard: False)| BOOLEAN| Nein| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`matches`| Gibt True zurück, wenn das Regex-Muster auf einen beliebigen Teil der Eingabezeichenfolge passt, andernfalls False| BOOLEAN  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RegexMatch/de.md)

* * *

**Source fingerprint (SHA-256):** `4f0fa717bde7406e42d9a99599eab546690140166d2bb01bb4fde3c5d60e0397`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RegexMatch.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RegexMatch)

[Text extrahieren](https://docs.comfy.org/de/built-in-nodes/RegexExtract)[Text ersetzen (Regex)](https://docs.comfy.org/de/built-in-nodes/RegexReplace)
