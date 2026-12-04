---
url: https://docs.comfy.org/de/interface/features/autogrow-inputs/
title: Dynamische Eing\u00e4nge - Autogrow f\u00fcr Node-Slots in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.119505+00:00
---

# Dynamische Eingänge - Autogrow für Node-Slots in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/interface/features/autogrow-inputs/

## Auf dieser Seite

Nach oben

  * So funktionieren Autogrow-Eingänge
  * Nodes mit Autogrow-Eingängen



Funktionskomponenten

# Dynamische Eingänge - Autogrow für Node-Slots in ComfyUI

Seite kopierenSeite kopieren

Autogrow-Eingänge fügen einen neuen Slot hinzu, sobald Sie den letzten füllen. So nimmt ein Node beliebig viele Bilder, Masken oder Latents auf.

Seite kopierenSeite kopieren

![Batch Images-Node mit einem verbundenen Bild und einem freien Eingang darunter](https://mintcdn.com/dripart/U2iZLdB9XBorZSfA/images/interface/features/autogrow/autogrow-1.png?fit=max&auto=format&n=U2iZLdB9XBorZSfA&q=85&s=b702db2e40661333c41b9783a2090f38) Einige Nodes in ComfyUI haben **Autogrow-Eingänge** , auch **dynamische Eingänge** genannt. Diese Nodes zeigen keine feste Liste von Slots. Sie fügen einen weiteren Eingang hinzu, sobald Sie den letzten freien verbunden haben. So kann ein einzelner Node zwei oder zwanzig Bilder bündeln, ohne zusätzliche Einrichtung.

## So funktionieren Autogrow-Eingänge

  1. **Verbinden Sie den letzten freien Eingang.** Im Beispiel auf dieser Seite ist eine Bildquelle mit `image0` am **Batch Images** -Node verbunden, während `image1` noch frei ist.
  2. **Beobachten Sie, wie der Node wächst.** Sobald Sie den letzten freien Eingang füllen, hängt der Node darunter einen neuen leeren Eingang an. Im folgenden Bild erscheint der neue Eingang `image2`, nachdem `image1` verbunden wurde.
  3. **Wiederholen Sie dies nach Bedarf.** Jedes Mal, wenn Sie den letzten Eingang füllen, wächst der Node erneut, bis er die maximale Anzahl an Eingängen erreicht, die dieser Node zulässt.

![Batch Images-Node mit zwei verbundenen Eingängen und einem neu hinzugefügten freien Eingang, der hervorgehoben ist](https://mintcdn.com/dripart/U2iZLdB9XBorZSfA/images/interface/features/autogrow/autogrow-2.png?fit=max&auto=format&n=U2iZLdB9XBorZSfA&q=85&s=cafe6c1aa5420a7c2445ff30fb499548) Zwei weitere Details, die Sie kennen sollten:

  * **Die Reihenfolge zählt.** Die Eingänge werden in der Reihenfolge an den Node übergeben, in der sie erscheinen. `image0` kommt also vor `image1` und so weiter. Denken Sie daran, wenn das Ergebnis von der Reihenfolge abhängt, zum Beispiel wenn Sie Bilder bündeln, die durch ein Video-Modell laufen.
  * **Der freie Eingang ist ein Platzhalter.** Er ist nur dann Teil der Daten des Nodes, wenn Sie etwas damit verbinden. Ein Node, der null Eingänge zulässt, läuft trotzdem, wenn alle Slots leer sind.



## Nodes mit Autogrow-Eingängen

Node| Wachsender Eingang| Maximale Eingänge  
---|---|---  
**Batch Images**| `image`| 50  
**Batch Masks**| `mask`| 50  
**Batch Latents**| `latent`| 50  
**And** / **Or**| `value`| 10  
**Nano Banana 2** und andere Partner-Nodes, die Referenzbilder aufnehmen| `image_1`, `image_2` und so weiter| bis zu 14 Bilder  
  
Jeder Node legt seine eigenen Grenzen fest. Bewegen Sie den Mauszeiger in ComfyUI über den Eingang, um den Tooltip zu lesen, wenn Sie nicht sicher sind, wie viele Werte er annimmt.

Autogrow ist Teil des ComfyUI-V3-Node-Schemas. Wenn Sie Custom Nodes schreiben, lesen Sie [Dynamische Eingänge](https://docs.comfy.org/de/custom-nodes/v3_migration#dynamic-inputs) für die `Autogrow`-Vorlagen-API.

## Batch Images-Node

Kombinieren Sie mehrere Bilder zu einem Batch, mit so vielen Eingängen wie Sie benötigen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/features/autogrow-inputs.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/features/autogrow-inputs)

[Node-Dokumentation](https://docs.comfy.org/de/interface/features/node-docs)[Maskeneditor](https://docs.comfy.org/de/interface/maskeditor)
