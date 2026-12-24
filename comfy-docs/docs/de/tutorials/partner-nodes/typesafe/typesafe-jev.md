---
url: https://docs.comfy.org/de/tutorials/partner-nodes/typesafe/typesafe-jev/
title: TypeSafe Jev: Gate, Score, Classify und Pick in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.952869+00:00
---

# TypeSafe Jev: Gate, Score, Classify und Pick in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/typesafe/typesafe-jev/

## Auf dieser Seite

Nach oben

  * Wofür TypeSafe Jev gut ist
  * TypeSafe Jev Workflow
    * Die vier Fälle
    * Was die Nodes zurückgeben
    * Einstellungen, die die Antwort ändern
  * Verwandte Seiten



TypeSafe

# TypeSafe Jev: Gate, Score, Classify und Pick in ComfyUI

Seite kopierenSeite kopieren

Eine Ja/Nein-Frage stellen, Kandidaten bewerten, in eigene Optionen klassifizieren oder das beste Batch-Bild wählen mit vier TypeSafe Jev Nodes in ComfyUI.

Seite kopierenSeite kopieren

**TypeSafe Jev** beantwortet eine Frage zu Text, Bildern oder beidem und gibt einen Wert zurück, auf dessen Grundlage der Graph verzweigen kann. Das Modell wird in ComfyUI auf vier Arten bereitgestellt: als Ja/Nein-Gatter, als Punktzahl von 1 bis 10, als Auswahl aus einer Liste, die Sie schreiben, und als Auswahl aus einem Batch von Bildern. Die Nodes rechnen pro Eingabe-Token über Comfy Credits ab. Die Tarife entnehmen Sie der Seite [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

## Wofür TypeSafe Jev gut ist

  * **Ein Modell, vier Frageformen** : ein Ja/Nein-Urteil mit seiner Wahrscheinlichkeit, eine Bewertung von 1 bis 10, eine Auswahl aus Ihrer eigenen Liste oder eine Auswahl aus einem Batch
  * **Eine kostengünstige Prüfung vor einem teuren Schritt** : Stellen Sie die Frage vor der Generierung und leiten Sie die abgelehnte Verzweigung um, sodass sie nie ausgeführt wird
  * **Größere Batches** : bis zu 32 Bilder in einer Frage. Mehr als 4 werden in kleinerer Größe gesendet
  * **Ihre eigene Taxonomie** : `options` akzeptiert eine Liste, die Sie selbst schreiben, von der Aufnahmegröße über die Produktkategorie bis zum Moderationslabel
  * **Text, Bilder oder beides** : Verbinden Sie einen Prompt oder eine LLM-Antwort als Text, einen Batch von Bildern oder beides



## Aus Code aufrufen

Rufen Sie es über HTTP durch Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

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

## TypeSafe Jev Workflow

Die Vorlage verbindet alle vier Fälle in einem Graphen. Kopieren Sie den Fall, den Sie brauchen, ändern Sie die Frage und führen Sie ihn aus. ![TypeSafe Jev Vorlage mit vier Entscheidungsfällen in einem Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_typesafe_jev_decision-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „TypeSafe Jev“ suchen

**Eingabematerialien**

## cyclist_in_rain_night_street.png

Beispielbild für die Score- und Pick-Fälle

## ramen_bowl_top_view.png

Beispielbild für die Choice- und Pick-Fälle

## girl_red_umbrella_station.png

Beispielbild für die Ja/Nein-Prüfung und die Score-Fälle

Wenn Sie die Vorlage aus der Template Library öffnen, werden die Bilder für Sie geladen. Wenn Sie das heruntergeladene JSON importieren, laden Sie die oben genannten Dateien herunter und wählen Sie sie in den passenden `Load Image`-Nodes aus.

### Die vier Fälle

Fall| Funktion  
---|---  
**Ein Bild, ein Urteil**|  Eine Ja/Nein-Frage und die Wahrscheinlichkeit dahinter. `result` wird wahr, sobald `probability` `threshold` überschreitet. Nützlich als Prüfung vor der Veröffentlichung: Motiv schaut zur Kamera, sauberer Hintergrund, Prüfung auf Wasserzeichen oder Logo  
**Zwei Kandidaten, ein Gewinner**|  Jedes Bild erhält einen eigenen Score von 1 bis 10 zu derselben Frage, eine mathematische Regel vergleicht die beiden Zahlen, und ein `If/Else Switch` (Wenn/Sonst-Schalter) leitet den Gewinner weiter. Beide Aufrufe werden abgerechnet  
**In eigene Optionen klassifizieren**| `options` erwartet eine Option pro Zeile, 2 bis 50 Zeilen mit bis zu 40 Zeichen. Fügen Sie einen Auffangwert wie `other` hinzu, damit eine Eingabe, die zu nichts passt, trotzdem irgendwo landet  
**Den Gewinner aus einem Batch wählen**|  Der Node Pick Image sieht den Batch und `index` benennt den Gewinner ab 0. Verbinden Sie ihn mit `Get Image from Batch` und `length` 1, um nur ein Bild zu behalten. Fügen Sie den Prompt zu `text` hinzu, um das dazu passende Bild auszuwählen, oder lassen Sie `text` leer, um nach dem besten Bild zu fragen. 2 bis 32 Bilder  
  
### Was die Nodes zurückgeben

Node| Ausgänge  
---|---  
`TypeSafe Jev (Yes/No)`| `result` (BOOLEAN), `answer` (“yes” oder “no”), `probability` (0 bis 1)  
`TypeSafe Jev (Score)`| `result` (BOOLEAN), `score` (1 bis 10). `result` ist wahr, wenn der Score `threshold` erreicht  
`TypeSafe Jev (Choice)`| `choice` (STRING), `option_index` (INT, ab 0), `confidence` (0 bis 1)  
`TypeSafe Jev (Pick Image)`| `index` (INT, ab 0), `confidence` (0 bis 1)  
  
### Einstellungen, die die Antwort ändern

Einstellung| Funktion  
---|---  
`model`| `jev-1.14.0`  
`question`| Bis zu 1.000 Zeichen. Formulieren Sie die Frage so, dass „yes“ der Fall ist, auf den Sie reagieren. Bei mehreren Eingaben benennen Sie diese als `image_1`, `image_2` und so weiter  
`threshold`| Bei Yes/No: 0,01 bis 0,99, standardmäßig 0,5. Bei Score: 1 bis 10, standardmäßig 5. Erhöhen Sie den Wert, wenn ein falsch-positives Ergebnis teuer ist  
`options`| Nur Choice, eine Option pro Zeile  
`text`| Optionaler Text, um den es in der Frage geht, etwa ein Prompt oder eine LLM-Antwort, bis zu 3.000 Zeichen  
`images`| Optionale Bilder, um die es in der Frage geht, bis zu 32  
  
## Verwandte Seiten

  * [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing): Preise pro Token für Jev
  * [Jev 1.14.0 auf Comfy Router](https://docs.comfy.org/de/development/comfy-router/models/typesafe/jev-1-14-0/code): dasselbe Modell über HTTP



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/typesafe/typesafe-jev.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/typesafe/typesafe-jev)

[HeyGen Decision 1](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-decision-1)[Chat](https://docs.comfy.org/de/tutorials/partner-nodes/openai/chat)
