---
url: https://docs.comfy.org/de/built-in-nodes/LatentMultiply/
title: LatentMultiply - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:39.604019+00:00
---

# LatentMultiply - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LatentMultiply/

Advanced

# LatentMultiply - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node LatentMultiply dient dazu, die latente Repräsentation von Samples mit einem angegebenen Multiplikator zu skalieren.

Seite kopierenSeite kopieren

Der Node `LatentMultiply` dient dazu, die latente Repräsentation von Samples mit einem angegebenen Multiplikator zu skalieren. Dieser Vorgang ermöglicht die Anpassung der Intensität oder Ausprägung von Merkmalen im latenten Raum, wodurch generierte Inhalte fein abgestimmt oder Variationen innerhalb einer gegebenen latenten Richtung erkundet werden können.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`samples`| Der Parameter `samples` repräsentiert die latenten Repräsentationen, die skaliert werden sollen. Er ist entscheidend für die Definition der Eingabedaten, auf die die Multiplikationsoperation angewendet wird.| `LATENT`  
`multiplier`| Der Parameter `multiplier` gibt den Skalierungsfaktor an, der auf die latenten Samples angewendet werden soll. Er spielt eine Schlüsselrolle bei der Anpassung der Größe der latenten Merkmale und ermöglicht eine differenzierte Kontrolle über die generierte Ausgabe.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Die Ausgabe ist eine modifizierte Version der latenten Eingabe-Samples, skaliert mit dem angegebenen Multiplikator. Dadurch können Variationen innerhalb des latenten Raums durch Anpassung der Intensität seiner Merkmale erkundet werden.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentMultiply/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LatentMultiply.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LatentMultiply)

[LatentInterpolate](https://docs.comfy.org/de/built-in-nodes/LatentInterpolate)[LatentSubtract](https://docs.comfy.org/de/built-in-nodes/LatentSubtract)
