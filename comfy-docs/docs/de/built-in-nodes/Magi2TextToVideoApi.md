---
url: https://docs.comfy.org/de/built-in-nodes/Magi2TextToVideoApi/
title: MAGI-2 Text zu Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:45.505196+00:00
---

# MAGI-2 Text zu Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Magi2TextToVideoApi/

Video

# MAGI-2 Text zu Video - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Generiert ein Video aus einem Text-Prompt mit dem MAGI-2-Modell.

Seite kopierenSeite kopieren

Generiert ein Video aus einem Text-Prompt mit dem MAGI-2-Modell. Der Node sendet den Prompt und die ausgewählten Einstellungen an die MAGI-API und gibt ein 1080p-Video von 4 bis 30 Sekunden mit nativem Audio, wenn `generate_audio` aktiviert ist zurück. Das Ergebnis variiert zwischen den Ausführungen, selbst wenn der Seed unverändert bleibt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Textbeschreibung des zu generierenden Videos. Muss mindestens ein Zeichen enthalten, das kein Leerzeichen ist. Standard: leer.| STRING| Ja| Mehrzeiliger Text, bis zu 15.000 Zeichen  
`Dauer`| Länge des Ausgabevideos in Sekunden. Standard: 5.| INT| Ja| 4 bis 30 Sekunden (Schritt 1)  
`Seitenverhältnis`| Seitenverhältnis des Ausgabevideos. Standard: 16:9.| COMBO| Ja| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9”  
`Auflösung`| Auflösung des Ausgabevideos.| COMBO| Ja| ”1080p”  
`Audio generieren`| Gibt an, ob das Ausgabevideo eine native Audiospur enthält. Standard: true.| BOOLEAN| Ja| true  
false  
`Seed`| Für die Generierung verwendeter Seed. Eine Änderung des Seeds führt zur erneuten Ausführung des Nodes; die Ergebnisse von MAGI-2 variieren selbst bei gleichem Seed. Standard: 42.| INT| Ja| 0 bis 4294967295  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Die generierte Videodatei. Enthält eine Audiospur, wenn `generate_audio` aktiviert ist.| VIDEO  
  
**Einschränkungen:**

  * Der Prompt ist erforderlich; ein leerer Prompt oder ein Prompt, der nur aus Leerzeichen besteht, wird abgelehnt.
  * `Dauer` akzeptiert nur ganze Sekunden, von 4 bis 30.



> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Magi2TextToVideoApi/de.md)

* * *

**Source fingerprint (SHA-256):** `02ac46f508842236ee20904b31cd9fdf665fac9a14eb2bc0a7245170f5f71157`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Magi2TextToVideoApi.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Magi2TextToVideoApi)

[Pruna P-Video-2 Pro Referenz zu Video](https://docs.comfy.org/de/built-in-nodes/PrunaReferenceToVideoNode)[MAGI-2 Bild zu Video](https://docs.comfy.org/de/built-in-nodes/Magi2ImageToVideoApi)
