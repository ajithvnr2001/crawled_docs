---
url: https://docs.comfy.org/de/built-in-nodes/AudioMerge/
title: Audio zusammenf\u00fchren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:36:58.382167+00:00
---

# Audio zusammenführen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/AudioMerge/

Audio

# Audio zusammenführen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der AudioMerge-Node kombiniert zwei Audiospuren, indem er ihre Wellenformen überlagert.

Seite kopierenSeite kopieren

Der AudioMerge-Node kombiniert zwei Audiospuren, indem er ihre Wellenformen überlagert. Er gleicht automatisch die Abtastraten beider Audioeingaben an und passt ihre Längen an, sodass sie vor dem Zusammenführen gleich lang sind. Der Node bietet mehrere mathematische Methoden zum Kombinieren der Audiosignale und stellt sicher, dass die Ausgabe innerhalb akzeptabler Lautstärkepegel bleibt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`audio1`| Erste Audioeingabe zum Zusammenführen| AUDIO| Ja| -  
`audio2`| Zweite Audioeingabe zum Zusammenführen| AUDIO| Ja| -  
`merge_method`| Die Methode zum Kombinieren der Audiowellenformen.| COMBO| Ja| `"add"`  
`"mean"`  
`"subtract"`  
`"multiply"`  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`AUDIO`| Die zusammengeführte Audioausgabe, die die kombinierte Wellenform und die Abtastrate enthält| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AudioMerge/de.md)

* * *

**Source fingerprint (SHA-256):** `3bb8c223e9a5155b5e60f901e8653c6654336a10a56d25ba7a3c5e8f5382ad27`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/AudioMerge.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/AudioMerge)

[Audio-Equalizer (3-Band)](https://docs.comfy.org/de/built-in-nodes/AudioEqualizer3Band)[Leeres Audio](https://docs.comfy.org/de/built-in-nodes/EmptyAudio)
