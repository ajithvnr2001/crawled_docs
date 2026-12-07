---
url: https://docs.comfy.org/de/built-in-nodes/ComfyNotNode/
title: Nicht - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:08.639459+00:00
---

# Nicht - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ComfyNotNode/

Logic

# Nicht - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Not-Node führt eine logische NOT-Operation für jeden Eingabewert aus.

Seite kopierenSeite kopieren

Der Not-Node führt eine logische NOT-Operation für jeden Eingabewert aus. Er gibt True zurück, wenn der Eingabewert als falsy gilt (z. B. 0, ein leerer String, None oder False), und gibt False zurück, wenn der Eingabewert truthy ist; dabei folgt er Pythons Standardregeln für Wahrheitswerte.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Wert`| Der umzukehrende Eingabewert. Jeder Datentyp wird akzeptiert und anhand der Python-Regeln für Wahrheitswerte ausgewertet.| ANY| Ja| Beliebiger Wert  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`output`| Die logische Umkehrung des Eingabewerts. Gibt True zurück, wenn die Eingabe falsy ist, und False, wenn die Eingabe truthy ist.| BOOLEAN  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyNotNode/de.md)

* * *

**Source fingerprint (SHA-256):** `24bbe667a0800b187d991b24894794e2ce710256200a2667ff391c1e644963a5`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ComfyNotNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ComfyNotNode)

[Und](https://docs.comfy.org/de/built-in-nodes/ComfyAndNode)[Oder](https://docs.comfy.org/de/built-in-nodes/ComfyOrNode)
