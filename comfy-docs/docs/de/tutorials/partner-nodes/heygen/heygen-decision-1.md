---
url: https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-decision-1/
title: HeyGen Decision 1 in ComfyUI: Ja/Nein-Gate und Scoring - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.611455+00:00
---

# HeyGen Decision 1 in ComfyUI: Ja/Nein-Gate und Scoring - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-decision-1/

## Auf dieser Seite

Nach oben

  * Wofür HeyGen Decision 1 geeignet ist
  * HeyGen Decision 1 Workflow
    * Die beiden Fälle
    * Was die Nodes zurückgeben
    * Einstellungen, die die Antwort verändern
  * Verwandte Seiten



HeyGen

# HeyGen Decision 1 in ComfyUI: Ja/Nein-Gate und Scoring

Seite kopierenSeite kopieren

Stellen Sie HeyGen Decision 1 eine Ja/Nein- oder Bewertungsfrage zu Text, Bildern, Audio oder Video und leiten Sie den ComfyUI-Workflow anhand der Antwort.

Seite kopierenSeite kopieren

**HeyGen Decision 1** ist ein Partnermodell, dem Sie eine Frage stellen und das Ihnen im Gegenzug eine Antwort liefert, auf die ein Workflow verzweigen kann. Es liest Text, Bilder, Audio oder Video und beantwortet eine Ja/Nein-Frage mit einer Wahrscheinlichkeit, einem Wert von 1 bis 10 oder einer Auswahl aus einer Liste von Optionen. In ComfyUI ist dasselbe Modell in drei Nodes verfügbar: **HeyGen Decision (Yes/No)** , **HeyGen Decision (Score)** und **HeyGen Decision (Choice)**. Die Vorlage verwendet die ersten beiden, um Bilder zu filtern und zu bewerten. Die Nodes rechnen pro Eingabe-Token über Comfy Credits ab. Die Tarife finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

## Wofür HeyGen Decision 1 geeignet ist

  * **Eine günstige Prüfung vor einem teuren Schritt** : Zuerst nachfragen und die abgelehnte Verzweigung nie ausführen
  * **Das Beste aus zwei** : Beide Kandidaten anhand derselben Frage bewerten und durch eine mathematische Regel den besseren behalten
  * **Vier Eingabetypen** : Text, bis zu 4 Bilder, ein Audioclip von bis zu 30 Minuten oder ein Video von bis zu 60 Sekunden
  * **Ein Schwellenwert, den Sie festlegen** : Stellen Sie ein, wie streng das Ja-Urteil ist, ohne die Frage zu ändern
  * **Zwei Modelle** : `heygen-decision-1` und `heygen-decision-1-turbo` verwenden dieselben Eingänge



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

## HeyGen Decision 1 Workflow

Die Vorlage führt zwei Fälle in einem Node Graph aus. Kopieren Sie den Fall, den Sie benötigen, ändern Sie die Frage und führen Sie ihn aus. ![HeyGen Decision Vorlage mit einem Ja/Nein-Gate und einem bewerteten Vergleich in einem Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_heygen_decision_1-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HeyGen Decision 1“ suchen

**Eingabedateien**

## cartoon_kid_inventor.png

Demo-Bild für das Ja/Nein-Gate und die erste Bewertung

## tiefling_sorcerer.png

Demo-Bild für die zweite Bewertung

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden die Bilder für Sie geladen. Wenn Sie das heruntergeladene JSON importieren, laden Sie die oben genannten Dateien herunter und wählen sie in den passenden `Load Image`-Nodes aus.

### Die beiden Fälle

  * **Ein Bild, ein Urteil** : eine Ja/Nein-Frage und die Wahrscheinlichkeit dahinter. `result` wird wahr, sobald `probability` den Wert `threshold` überschreitet. Formulieren Sie die Frage so, dass „Ja“ der Fall ist, auf den Sie reagieren
  * **Zwei Bilder, bewertet und verglichen** : Jedes Bild erhält eine eigene Bewertung von 1 bis 10 gegen dieselbe Frage, eine Rechenregel vergleicht die beiden Zahlen, und ein `If/Else Switch` gibt den Gewinner an die nachfolgenden Nodes weiter. Beide Aufrufe werden berechnet



### Was die Nodes zurückgeben

Node| Ausgänge  
---|---  
`HeyGen Decision (Yes/No)`| `result` (BOOLEAN), `answer` (“yes” oder “no”), `probability` (0 bis 1)  
`HeyGen Decision (Score)`| `result` (BOOLEAN), `score` (1 bis 10). `result` ist wahr, wenn die Bewertung `threshold` erreicht  
`HeyGen Decision (Choice)`| `choice` (STRING), `option_index` (INT, ab 0), `confidence` (0 bis 1)  
  
### Einstellungen, die die Antwort verändern

Einstellung| Was sie bewirkt  
---|---  
`model`| `heygen-decision-1` oder `heygen-decision-1-turbo`  
`question`| Bis zu 5.000 Zeichen. Bei mehreren Eingaben benennen Sie sie als `image_1`, `image_2`, `audio_1` oder `video_1`  
`threshold`| Bei Yes/No: 0,01 bis 0,99, standardmäßig 0,5. Bei Score: 1 bis 10, standardmäßig 6  
`options`| Nur bei Choice, eine Option pro Zeile, 2 bis 255 Optionen mit bis zu 128 Zeichen  
`text`| Optionaler Text, um den es in der Frage geht, bis zu 20.000 Zeichen  
  
## Verwandte Seiten

  * [HeyGen Voice 1.0](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-voice-1) und [HeyGen Avatar 6](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-avatar-6): die weiteren HeyGen-Partnermodelle
  * [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing): Preise pro Token für die Decision-Nodes



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/heygen/heygen-decision-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/heygen/heygen-decision-1)

[Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini)[TypeSafe Jev](https://docs.comfy.org/de/tutorials/partner-nodes/typesafe/typesafe-jev)
