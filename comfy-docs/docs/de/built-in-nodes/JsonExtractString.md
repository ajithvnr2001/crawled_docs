---
url: https://docs.comfy.org/de/built-in-nodes/JsonExtractString/
title: Text aus JSON extrahieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:32.871532+00:00
---

# Text aus JSON extrahieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/JsonExtractString/

Text

# Text aus JSON extrahieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node JsonExtractString durchsucht eine Textzeichenkette nach dem ersten gültigen JSON-Objekt und extrahiert den Wert

Seite kopierenSeite kopieren

Der Node JsonExtractString durchsucht eine Textzeichenkette nach dem ersten gültigen JSON-Objekt und extrahiert den Wert, der einem bestimmten Schlüssel zugeordnet ist, als Zeichenkette. Beliebiger Text vor oder nach dem JSON-Objekt wird ignoriert, sodass der Node auch mit Markdown-Codeblöcken und Modellantworten funktioniert, die das JSON in zusätzlichen Fließtext einbetten. Wenn kein gültiges JSON-Objekt gefunden wird, der Schlüssel nicht gefunden wird oder der Wert null ist, gibt der Node eine leere Zeichenkette zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`JSON-String`| Der Text, in dem nach einem JSON-Objekt gesucht wird. Dieses Feld unterstützt mehrzeilige Eingaben und kann umgebenden Fließtext oder Markdown-Codezäune enthalten.| STRING| Ja| N/A  
`Schlüssel`| Der bestimmte Schlüssel, dessen Wert aus dem JSON-Objekt extrahiert werden soll. Dieses Feld unterstützt nur einzeilige Eingaben.| STRING| Ja| N/A  
  
**Hinweis:** Der Node extrahiert Werte nur aus JSON-Objekten (Dictionaries). Er probiert jedes `{` in der Eingabe der Reihe nach aus und dekodiert ab der ersten Position, die ein gültiges JSON-Objekt ergibt, sodass vorangestellter oder nachfolgender Text übersprungen wird. Wenn kein JSON-Objekt dekodiert werden kann oder der angegebene Schlüssel darin nicht existiert, ist die Ausgabe eine leere Zeichenkette. Wenn der dem Schlüssel zugeordnete Wert `null` ist, gibt der Node ebenfalls eine leere Zeichenkette zurück. Werte, die keine Zeichenketten sind, werden als ihre Zeichenkettendarstellung zurückgegeben.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Der aus dem JSON für den angegebenen Schlüssel extrahierte Zeichenkettenwert oder eine leere Zeichenkette, wenn die Extraktion fehlschlägt.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/JsonExtractString/de.md)

* * *

**Source fingerprint (SHA-256):** `ca697fd3bd2d4de764372470ad1102b345d9d60f6df1c151fa0573e85fab2382`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/JsonExtractString.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/JsonExtractString)

[Wörterbuch in Zeichenfolge konvertieren](https://docs.comfy.org/de/built-in-nodes/ConvertDictionaryToString)[Textlisten zusammenführen (VERALTET)](https://docs.comfy.org/de/built-in-nodes/MergeTextLists)
