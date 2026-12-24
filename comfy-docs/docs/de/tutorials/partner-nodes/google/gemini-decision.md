---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-decision/
title: Gemini Decision: Gate, Score, Classify und Pick in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.234798+00:00
---

# Gemini Decision: Gate, Score, Classify und Pick in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-decision/

## Auf dieser Seite

Nach oben

  * Was Gemini Decision gut kann
  * Gemini Decision Workflow
    * Die vier Fälle
    * Was die Nodes zurückgeben
    * Einstellungen, die die Antwort verändern
  * Verwandte Seiten



Google

# Gemini Decision: Gate, Score, Classify und Pick in ComfyUI

Seite kopierenSeite kopieren

Mit Gemini Decision Nodes in ComfyUI stellen Sie Ja/Nein-Fragen, bewerten zwei Kandidaten, klassifizieren eigene Optionen oder wählen das beste Bild im Batch.

Seite kopierenSeite kopieren

**Gemini Decision** ist eine Gruppe aus vier Partner-Nodes von Google Gemini, die eine Frage zu Text, Bildern, Audio oder Video beantworten und die Antwort als Wert zurückgeben, anhand dessen Ihr Workflow verzweigen kann. Ein Modell wird auf vier Arten bereitgestellt: als Ja/Nein-Gate, als Bewertung von 1 bis 10, als Auswahl aus einer Liste, die Sie selbst schreiben, und als Auswahl aus einem Batch von Bildern. Die Nodes rechnen pro Eingabe-Token über Comfy Credits ab. Die Tarife finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

## Was Gemini Decision gut kann

  * **Ein Modell, vier Frageformen** : ein Ja/Nein-Urteil mit der dahinterstehenden Wahrscheinlichkeit, eine Bewertung von 1 bis 10, eine Auswahl aus Ihrer eigenen Liste oder eine Auswahl aus einem Batch von Bildern
  * **Ein günstiges Gate vor einem teuren Schritt** : Stellen Sie die Frage vor die Generierung oder das Upscaling und leiten Sie die abgelehnte Verzweigung weg, sodass sie nie ausgeführt wird
  * **Best of two** : Bewerten Sie zwei Kandidaten anhand derselben Frage und lassen Sie eine mathematische Regel und einen Switch den besseren behalten
  * **Ihre eigene Taxonomie** : `options` nimmt eine Liste auf, die Sie selbst schreiben, von Kamerawinkel über Produktkategorie bis hin zu Moderationslabel
  * **Multimodaler Kontext** : Die Frage kann bis zu 16 Bilder, einen Audioclip und einen Videoclip sowie Text betrachten
  * **Zwei Modelle** : `gemini-decision-2` und `gemini-decision-1` sind beide im Dropdown `model` aufgeführt



Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

## Gemini Decision Workflow

Die Vorlage verdrahtet alle vier Fälle in einem Graphen. Kopieren Sie den Fall, den Sie benötigen, ändern Sie die Frage und führen Sie ihn aus. ![Gemini Decision Vorlage mit vier Entscheidungsfällen, die in einem Workflow angeordnet sind](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_decision-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Gemini Decision 2“ suchen

**Eingabematerialien**

## cyclist_in_rain_night_street.png

Demo-Bild für das Ja/Nein-Gate

## ramen_bowl_top_view.png

Demo-Bild für die Score- und Pick-Fälle

## girl_red_umbrella_station.png

Demo-Bild für die Score-, Choice- und Pick-Fälle

Wenn Sie die Vorlage über die Template Library öffnen, werden die Bilder für Sie geladen. Wenn Sie das heruntergeladene JSON importieren, laden Sie die oben genannten Dateien herunter und wählen Sie sie in den passenden `Load Image` Nodes aus.

### Die vier Fälle

Fall| Was er macht  
---|---  
**Ein Bild, ein Urteil**|  Eine Ja/Nein-Frage und die Wahrscheinlichkeit dahinter. `result` wird wahr, sobald `probability` den `threshold` überschreitet. Nützlich als Gate für die Veröffentlichung: Motiv blickt in die Kamera, sauberer Hintergrund, Prüfung auf Wasserzeichen oder Logo  
**Zwei Kandidaten, ein Gewinner**|  Jedes Bild erhält eine eigene Bewertung von 1 bis 10 für dieselbe Frage, eine Rechenregel vergleicht die beiden Zahlen, und ein `If/Else Switch` (Wenn/Sonst-Schalter) reicht den Gewinner an die nachfolgenden Nodes weiter. Beide Aufrufe werden abgerechnet  
**In eigene Optionen klassifizieren**| `options` erwartet eine Option pro Zeile, 2 bis 255 Zeilen mit bis zu 128 Zeichen. Fügen Sie eine Auffangoption wie `other` hinzu, damit eine Eingabe, die zu nichts passt, trotzdem irgendwo landet  
**Den Gewinner aus einem Batch auswählen**|  Der Node Pick Image sieht den gesamten Batch, und `index` benennt den Gewinner ab 0. Verbinden Sie ihn mit `Get Image from Batch` und `length` 1, um ein Bild zu behalten. Fügen Sie den Prompt in `text` ein, um das passende Bild auszuwählen, oder lassen Sie `text` leer, um nach dem besten Bild zu fragen  
  
### Was die Nodes zurückgeben

Node| Ausgänge  
---|---  
`Google Gemini Decision (Yes/No)`| `result` (BOOLEAN), `answer` (“yes” oder “no”), `probability` (0 bis 1)  
`Google Gemini Decision (Score)`| `result` (BOOLEAN), `score` (1 bis 10). `result` ist wahr, wenn der Score `threshold` erreicht  
`Google Gemini Decision (Choice)`| `choice` (STRING), `option_index` (INT, ab 0), `confidence` (0 bis 1)  
`Google Gemini Decision (Pick Image)`| `index` (INT, ab 0), `confidence` (0 bis 1)  
  
### Einstellungen, die die Antwort verändern

Einstellung| Was sie bewirkt  
---|---  
`model`| `gemini-decision-2` oder `gemini-decision-1`. Eindeutige Ja-Antworten erreichen auf decision-2 etwa 0,97 bis 0,99 und auf decision-1 etwa 0,85 bis 0,92  
`question`| Bis zu 5.000 Zeichen. Formulieren Sie die Frage so, dass „Ja“ der Fall ist, auf den Sie reagieren. Bei mehreren Eingaben benennen Sie diese als `image_1`, `image_2`, `audio_1` oder `video_1`  
`threshold`| Bei Yes/No: 0,01 bis 0,99, standardmäßig 0,5. Bei Score: 1 bis 10, standardmäßig 6. Erhöhen Sie ihn, wenn ein falsch-positives Ergebnis teuer ist  
`options`| Nur bei Choice, eine Option pro Zeile  
`text`| Optionaler Text, auf den sich die Frage bezieht, etwa ein Prompt oder eine LLM-Antwort, bis zu 20.000 Zeichen  
`images`, `audio`, `video`| Optionaler Kontext für die Frage: bis zu 16 Bilder, ein Audioclip, ein Videoclip  
  
## Verwandte Seiten

  * [Google Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini): der Chat-Node für dieselbe Modellfamilie
  * [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing): Preise pro Token für die Decision-Nodes



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini-decision.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini-decision)

[Claude](https://docs.comfy.org/de/tutorials/partner-nodes/anthropic/claude)[Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini)
