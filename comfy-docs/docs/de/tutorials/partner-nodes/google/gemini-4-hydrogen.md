---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-4-hydrogen/
title: Gemini 4 Hydrogen: Image zu Prompt in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:40:32.110994+00:00
---

# Gemini 4 Hydrogen: Image zu Prompt in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-4-hydrogen/

## Auf dieser Seite

Nach oben

  * Was Gemini 4 Hydrogen besonders gut kann
  * Gemini 4 Hydrogen: Bild zu Prompt
  * Node-Einstellungen, die die Ausgabe ändern
  * Gemini 4 Modellfamilie
  * Hinweise



LLM

# Gemini 4 Hydrogen: Image zu Prompt in ComfyUI

Seite kopierenSeite kopieren

Mit Gemini 4 Hydrogen in ComfyUI ein Referenzbild auslesen und daraus Prompts, detaillierte Bildbeschreibungen oder strukturierte Bildanalysen erstellen.

Seite kopierenSeite kopieren

Gemini 4 Hydrogen ist eines der Gemini 4 Textmodelle, die im Partner-Node `Google Gemini` verfügbar sind. Sie hängen ein Referenzbild und eine Textanweisung an, und das Modell schreibt den Text, den Sie angefordert haben: einen kreativ ausgerichteten Prompt, eine detaillierte Bildbeschreibung oder eine strukturierte Aufschlüsselung des Bildinhalts. Die Ausgabe ist reiner Text, sodass das Ergebnis einen weiteren Node im selben Workflow speisen kann, statt in einem Chat-Fenster zu enden.

## Was Gemini 4 Hydrogen besonders gut kann

  * **Prompts durch Reverse Engineering ableiten** : Wandeln Sie ein Bild in einen wiederverwendbaren positiven Prompt um, der Motiv, Komposition, Kamera, Beleuchtung, Farbpalette, Textur und Stil abdeckt
  * **Detaillierte Bildbeschreibungen** : Schreiben Sie lange beschreibende Texte für ein Standbild, mit ausreichender analytischer Tiefe, damit die Beschreibung über mehrere Absätze hinweg kohärent bleibt
  * **Strukturierte visuelle Analyse** : Fordern Sie eine Element-für-Element-Aufschlüsselung eines Layouts, Diagramms oder einer Szene an, statt eines einzelnen Absatzes
  * **Multimodaler Kontext** : Neben dem Bild akzeptiert der Node einen Audioclip, einen Videoclip und Dateien über `Gemini Input Files`, insgesamt bis zu 16 Bilder
  * **Batch-Annotation** : Verarbeiten Sie einen Ordner mit Bildern mit einem `Save Text`-Node im Workflow, sodass jedes Ergebnis als Datei abgelegt wird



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

## Gemini 4 Hydrogen: Bild zu Prompt

Die offizielle Vorlage lädt ein Bild, sendet es zusammen mit einem Prompt an `Gemini 4 Hydrogen`, der einen standardmäßigen positiven Prompt für KI-Kunst anfordert, und zeigt die Antwort anschließend in `Preview Any` an und schreibt sie in eine Textdatei. ![Gemini 4 Hydrogen Workflow, der ein Bild liest und einen Prompt schreibt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_4_hydrogen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Google: Gemini 4 Hydrogen“ suchen

**Eingabematerialien**

## blue_poppies_field.png

Node `LoadImage` · `blue_poppies_field.png`

  1. Laden Sie Ihr Bild in den Node `LoadImage` und verbinden Sie es mit der Eingabe `images` des Nodes `Google Gemini`.
  2. Bearbeiten Sie den Text im Node `Text (User Prompt)`, wenn Sie eine andere Art von Antwort wünschen. Der Prompt der Vorlage fragt nach Motiv, Komposition, Kamera, Beleuchtung, Farbe, Textur und Stil, jedoch ausschließlich nach dem positiven Prompt.
  3. Führen Sie den Workflow aus. Die Antwort erscheint in `Preview Any`, und `Save Text` schreibt eine `.txt`-Datei unter `ComfyUI/output/Gemini/`, deren Name mit `Gemini4_Hydrogen` beginnt. In der Datei folgt auf `USER PROMPT:` Ihr Prompt und auf `OUTPUT:` die Antwort des Modells.



## Node-Einstellungen, die die Ausgabe ändern

Einstellung| Was sie bewirkt  
---|---  
`model`| Wählen Sie **Gemini 4 Hydrogen**. Dasselbe Dropdown enthält auch Gemini 4 Neon, Gemini 4 Argon, Gemini 4 Carbon, Gemini 3.8 Flash und ältere Gemini-Textmodelle  
`thinking_level`| Wie stark das Modell nachdenkt, bevor es antwortet. Hydrogen akzeptiert `LOW`, `MEDIUM`, `HIGH` und `XHIGH` und verwendet standardmäßig `HIGH`. Höhere Stufen verbrauchen mehr Thinking-Tokens und dauern länger  
`max_output_tokens`| Obergrenze für generierte Tokens, Thinking eingeschlossen. Der Standardwert ist 65536. Wenn Antworten bei einer hohen Thinking-Stufe leer zurückkommen oder abgeschnitten werden, erhöhen Sie den Wert  
`images`, `audio`, `video`| Optionaler multimodaler Kontext. Bis zu 16 Bilder, ein Audioclip und ein Videoclip pro Anfrage  
`video_processing`| `static` tastet Frames mit fester Rate ab; `agentic` lässt das Modell die Zeitachse durchlaufen und nur die Frames, das Audio oder das Transkript laden, die es benötigt, was bei langen Videos deutlich weniger Eingabe-Tokens verbraucht  
`system_prompt`| Dauerhafte Anweisungen für das Modell, nützlich, wenn Sie denselben Prompt für viele Bilder wiederverwenden  
`files`| Optionaler Dateikontext aus dem Node `Gemini Input Files`. Laden Sie die Dateien zuerst nach `ComfyUI/input/` hoch  
  
Hydrogen hat kein Widget für `temperature` oder `top_p`. Die Variation der Ausgabe ergibt sich aus dem Prompt, der Thinking-Stufe und dem Seed; eine deterministische Ausgabe ist nicht garantiert.

## Gemini 4 Modellfamilie

Der Node `Google Gemini` stellt vier Gemini 4 Textmodelle bereit. Sie nutzen denselben Satz an Eingaben und unterscheiden sich darin, wie intensiv sie denken und wie lang ihre Antwort höchstens sein kann:

Modell| Denkstufen| Standard| Max. Ausgabetokens  
---|---|---|---  
Gemini 4 Neon| `LOW`, `MEDIUM`, `HIGH`, `XHIGH`| `HIGH`| 65536  
Gemini 4 Hydrogen| `LOW`, `MEDIUM`, `HIGH`, `XHIGH`| `HIGH`| 65536  
Gemini 4 Argon| `LOW`, `MEDIUM`, `HIGH`| `MEDIUM`| 32768  
Gemini 4 Carbon| `LOW`, `MEDIUM`, `HIGH`| `MEDIUM`| 32768  
  
Bisher wird nur Hydrogen mit einer Vorlage ausgeliefert. Um Neon, Argon oder Carbon auszuprobieren, duplizieren Sie den Hydrogen-Workflow und wechseln Sie im Dropdown `model` das Modell; der Rest des Graphen bleibt unverändert.

## Hinweise

Die Vorlage Gemini 4 Hydrogen erfordert ComfyUI 0.46.0 oder höher. Frühere Builds listen die Gemini 4-Modelle nicht im Node `Google Gemini` auf.

  * Dieser Workflow läuft auf Ihrem Comfy-Konto und wird mit denselben Credits wie die anderen Partner-Nodes abgerechnet. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell, unter [Nebenläufigkeitslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits), wie viele Anfragen Sie gleichzeitig ausführen können.
  * Der ursprüngliche Gemini-Chat-Workflow, einschließlich des Beispiels `Batch Images`, bleibt auf der Seite [Google Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini).



Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini-4-hydrogen.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini-4-hydrogen)

[Gemini Helium](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-helium)[Gemma 4](https://docs.comfy.org/de/tutorials/llm/gemma4/gemma4)
