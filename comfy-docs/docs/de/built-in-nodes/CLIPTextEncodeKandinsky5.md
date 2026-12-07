---
url: https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeKandinsky5/
title: CLIP-Textkodierung (Kandinsky 5) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:05.840907+00:00
---

# CLIP-Textkodierung (Kandinsky 5) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeKandinsky5/

Kandinsky

# CLIP-Textkodierung (Kandinsky 5) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node CLIP Text Encode (Kandinsky 5) bereitet Text-Prompts für die Verwendung mit dem Kandinsky 5-Modell vor.

Seite kopierenSeite kopieren

Der Node CLIP Text Encode (Kandinsky 5) bereitet Text-Prompts für die Verwendung mit dem Kandinsky 5-Modell vor. Er nimmt zwei separate Texteingaben entgegen, tokenisiert sie mit einem bereitgestellten CLIP-Modell und kombiniert sie zu einer einzelnen Conditioning-Ausgabe, die den Bildgenerierungsprozess steuert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| Das CLIP-Modell, das zum Tokenisieren und Kodieren der Text-Prompts verwendet wird.| CLIP| Ja|   
`clip_l`| Der primäre Text-Prompt. Diese Eingabe unterstützt mehrzeiligen Text und dynamische Prompts.| STRING| Ja|   
`qwen25_7b`| Der sekundäre Text-Prompt. Diese Eingabe unterstützt mehrzeiligen Text und dynamische Prompts.| STRING| Ja|   
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die kombinierten Conditioning-Daten, die aus beiden Text-Prompts erzeugt werden und bereit sind, in ein Kandinsky 5-Modell für die Bildgenerierung eingespeist zu werden.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeKandinsky5/de.md)

* * *

**Source fingerprint (SHA-256):** `d988c47ab9a5f01549a3ae01b365d39e9fa2464bb69ea018ec20151939dcfc56`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CLIPTextEncodeKandinsky5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CLIPTextEncodeKandinsky5)

[TextEncodeJoyImageEdit](https://docs.comfy.org/de/built-in-nodes/TextEncodeJoyImageEdit)[Kandinsky5ImageToVideo](https://docs.comfy.org/de/built-in-nodes/Kandinsky5ImageToVideo)
