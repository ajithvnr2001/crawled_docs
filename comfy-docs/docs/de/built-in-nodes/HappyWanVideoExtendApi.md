---
url: https://docs.comfy.org/de/built-in-nodes/HappyWanVideoExtendApi/
title: HappyWan-Video erweitern - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:51.259841+00:00
---

# HappyWan-Video erweitern - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/HappyWanVideoExtendApi/

Video

# HappyWan-Video erweitern - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node setzt ein Video mit dem HappyWan-Modell vorwärts oder rückwärts fort.

Seite kopierenSeite kopieren

Dieser Node setzt ein Video mit dem HappyWan-Modell vorwärts oder rückwärts fort. Verbinden Sie den Clip und beschreiben Sie, was als Nächstes passiert oder was davor passiert ist; der Node gibt nur den neu generierten Teil zurück. Fügen Sie das Original und den neuen Teil mit dem Node „Concatenate Video“ zusammen, um einen längeren Clip zu erhalten.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Die zu verwendende HappyWan-Modellvariante. `happywan-prime` ist die Variante mit höherer Wiedergabetreue und kostet mehr.| DYNAMIC_COMBO| Ja| `"happywan"`  
`"happywan-prime"`  
  
### happywan und happywan-prime Eingaben

Beide Modellvarianten bieten denselben Parametersatz.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Das zu verlängernde Video. Schreiben Sie den Prompt als Fortsetzung dieses Clips.| VIDEO| Ja| 2 bis 45 Sekunden, 24 bis 60 fps, 240 bis 4096 px pro Seite, höchstens 8:1, max. 100 MB nach H.264-MP4-Kodierung  
`prompt`| Beschreibt, was nach dem Video passiert. Um rückwärts zu verlängern, beschreiben Sie, was davor passiert, zum Beispiel „Vor diesem Clip, …“. Kann leer bleiben.| STRING| Ja| Bis zu 25000 Zeichen  
`resolution`| Ausgabeauflösung. (Standard: `"720P"`)| COMBO| Ja| `"480P"`  
`"720P"`  
`"1080P"`  
`duration`| Dauer des neuen Teils in Sekunden. Mit `"auto"` wählt das Modell die Länge, bis zu 45 Sekunden. (Standard: `"5"`)| COMBO| Ja| `"auto"`  
`"2"` bis `"45"` (ganzzahlige Sekunden)  
`audio`| Ob das Ausgabevideo eine Audiospur enthält. (Standard: true)| BOOLEAN| Ja| true  
false  
`seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. (Standard: 42)| INT| Ja| 0 bis 2147483647  
`watermark`| Ob dem Ergebnis ein KI-generiertes Wasserzeichen hinzugefügt werden soll. Erweiterte Option. (Standard: false)| BOOLEAN| Ja| true  
false  
  
**Einschränkungen:**

  * Das Eingabevideo muss 2 bis 45 Sekunden lang sein, 24 bis 60 fps, 240 bis 4096 Pixel auf jeder Seite und höchstens 8:1 in beide Richtungen. Der Node kodiert es vor dem Hochladen in H.264 MP4 neu, und diese kodierte Kopie muss unter 100 MB bleiben, sodass eine Quelldatei unter 100 MB dennoch abgelehnt werden kann.
  * Die Ausgabe enthält nur den neuen Teil; das Quellvideo ist nicht enthalten. Verwenden Sie Concatenate Video, um die beiden zusammenzufügen.
  * Die Ausgabe behält das Seitenverhältnis des Eingabevideos bei, und ihre Dauer entspricht der von Ihnen ausgewählten `duration`.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Die neu generierte Fortsetzung. Enthält nicht das Eingabevideo.| VIDEO  
`last_frame`| Das letzte Einzelbild der Fortsetzung, verwendbar als erstes Einzelbild einer folgenden Aufnahme.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HappyWanVideoExtendApi/de.md)

* * *

**Source fingerprint (SHA-256):** `6e5708278abcb05759019201abc7a8118f88d883ba263701dd764db82a9216d8`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/HappyWanVideoExtendApi.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/HappyWanVideoExtendApi)

[HappyWan-Video bearbeiten](https://docs.comfy.org/de/built-in-nodes/HappyWanVideoEditApi)[Textpräfix hinzufügen (VERALTET)](https://docs.comfy.org/de/built-in-nodes/AddTextPrefix)
