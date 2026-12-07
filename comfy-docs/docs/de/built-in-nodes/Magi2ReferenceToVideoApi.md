---
url: https://docs.comfy.org/de/built-in-nodes/Magi2ReferenceToVideoApi/
title: MAGI-2 Referenz zu Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:45.752032+00:00
---

# MAGI-2 Referenz zu Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Magi2ReferenceToVideoApi/

Video

# MAGI-2 Referenz zu Video - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugt mit dem MAGI-2-Modell ein Video aus einem Text-Prompt und Referenzbildern, -videos oder -audio.

Seite kopierenSeite kopieren

Erzeugt mit dem MAGI-2-Modell ein Video aus einem Text-Prompt und Referenzbildern, -videos oder -audio. Referenzmedien halten Charaktere, Orte, Kamerabewegungen oder Stimmen konsistent und werden im Prompt als @Image1, @Video1 und @Audio1 referenziert. Der Node lädt die Referenzen hoch, sendet die Anfrage an die MAGI-API und gibt ein 1080p-Video mit 4 bis 30 Sekunden Länge und nativem Audio, wenn `generate_audio` aktiviert ist zurück. Mindestens ein Referenzeingang ist erforderlich.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Textbeschreibung des Videos. Verweisen Sie auf die verbundenen Referenzen als @Image1, @Video1 und @Audio1, nummeriert pro Typ in Eingabereihenfolge; jedes Bild eines Batches zählt. Muss mindestens ein Zeichen enthalten, das kein Leerraum ist. Standard: leer.| STRING| Ja| Mehrzeiliger Text, bis zu 15.000 Zeichen  
`Referenzbilder`| Erweiterbarer Slot: Verbinden Sie bis zu 10 Referenzbilder. Jeder Slot enthält ein Bild, und jedes Bild eines Batches zählt für das Limit.| IMAGE| Nein| 0 bis 10 Bilder  
`Referenzvideos`| Erweiterbarer Slot: Verbinden Sie bis zu 5 Referenzvideos. Clips, die länger als 30 Sekunden sind, werden auf ihre ersten 30 Sekunden gekürzt, und jeder Typ wird insgesamt auf 30 Sekunden gekürzt; jedes Video muss mindestens 2 Sekunden lang sein.| VIDEO| Nein| 0 bis 5 Videoclips  
`Referenzaudio`| Erweiterbarer Slot: Verbinden Sie bis zu 5 Referenz-Audioclips. Clips, die länger als 30 Sekunden sind, werden auf ihre ersten 30 Sekunden gekürzt, und jeder Typ wird insgesamt auf 30 Sekunden gekürzt; Audio, das kürzer als 2 Sekunden ist, wird mit Stille aufgefüllt.| AUDIO| Nein| 0 bis 5 Audioclips  
`Dauer`| Länge des Ausgabevideos in Sekunden. Standard: 5.| INT| Ja| 4 bis 30 Sekunden (Schritt 1)  
`Seitenverhältnis`| Seitenverhältnis des Ausgabevideos. Standard: 16:9.| COMBO| Ja| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9”  
`Auflösung`| Auflösung des Ausgabevideos.| COMBO| Ja| ”1080p”  
`Audio generieren`| Ob das Ausgabevideo eine native Audiospur enthält. Standard: true.| BOOLEAN| Ja| true  
false  
`Seed`| Seed für die Generierung. Durch Ändern des Seeds wird der Node erneut ausgeführt; die Ergebnisse von MAGI-2 variieren auch bei gleichem Seed. Standard: 42.| INT| Ja| 0 bis 4294967295  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Die generierte Videodatei. Enthält eine Audiospur, wenn `generate_audio` aktiviert ist.| VIDEO  
  
**Einschränkungen:**

  * Verbinden Sie mindestens eine Referenz-Bildeingabe, Referenz-Videoeingabe oder Referenz-Audioeingabe; der Node schlägt fehl, wenn alle drei Referenz-Slots leer sind.
  * Der Prompt ist erforderlich; ein leerer Prompt oder ein Prompt, der nur aus Leerraum besteht, wird abgelehnt.
  * Insgesamt höchstens 10 Referenzbilder, wobei jedes Bild jedes Batches gezählt wird.
  * Jedes Referenzvideo muss mindestens 2 Sekunden lang sein. Clips, die länger als 30 Sekunden sind, werden auf ihre ersten 30 Sekunden gekürzt, und die Gesamtdauer jedes Referenztyps ist auf 30 Sekunden begrenzt. Wenn Referenzen gekürzt werden, werden sie vom Anfang des Clips entnommen.
  * Referenzaudio, das kürzer als 2 Sekunden ist, wird mit Stille aufgefüllt. Referenzvideos, die größer als 200 MB sind, werden vor dem Hochladen auf ein Budget von 1920×1080 Pixeln (2.073.600 Pixel) unter Beibehaltung des Seitenverhältnisses herunterskaliert.



> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Magi2ReferenceToVideoApi/de.md)

* * *

**Source fingerprint (SHA-256):** `b9bb733691c459cca647b8ffdbe089481a2be5f4ff33610ad4327f61fea98d7f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Magi2ReferenceToVideoApi.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Magi2ReferenceToVideoApi)

[MAGI-2 Bild zu Video](https://docs.comfy.org/de/built-in-nodes/Magi2ImageToVideoApi)[VeedFabricH3Node](https://docs.comfy.org/de/built-in-nodes/VeedFabricH3Node)
