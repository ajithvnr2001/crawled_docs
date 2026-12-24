---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-helium/
title: Gemini Helium in ComfyUI: Video- und Audioanalyse - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.481081+00:00
---

# Gemini Helium in ComfyUI: Video- und Audioanalyse - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-helium/

## Auf dieser Seite

Nach oben

  * Wofür Gemini Helium geeignet ist
  * Gemini Helium: Video- und Audioanalyse
  * Node-Einstellungen, die die Ausgabe verändern
  * Hinweise



LLM

# Gemini Helium in ComfyUI: Video- und Audioanalyse

Seite kopierenSeite kopieren

Analysieren Sie Video und Audio mit Gemini Helium im Google Gemini Partner-Node: zeitcodierte Shot-Protokolle, Thinking-Level und Modi für lange Videos.

Seite kopierenSeite kopieren

Gemini Helium ist das neueste Textmodell im Partner-Node `Google Gemini`. Es akzeptiert Text, Bilder, einen Audio-Clip, einen Video-Clip und Dateien und gibt Text zurück. Die offizielle Vorlage nutzt es, um ein Shot-Log aus einem Video und dem extrahierten Audio zu erstellen, wobei sichtbare Handlungen und Geräusche auf einer Zeitleiste zusammengeführt werden.

## Wofür Gemini Helium geeignet ist

  * **Video- und Audioanalyse** : Der Prompt der Vorlage erstellt ein zeitcodiertes Shot-Protokoll, das Bildaufbau und sichtbare Handlung abdeckt und vermerkt, wann unterschiedliche Geräusche auftreten
  * **Lange Aufnahmen** : `video_processing` fügt `auto` hinzu, das kurze Clips als gesampelte Frames liest und bei langen Videos auf den agentischen Pfad umschaltet
  * **Thinking-Steuerung** : Fünf `thinking_level`-Werte von `MINIMAL` bis `XHIGH`; höhere Stufen verbrauchen mehr Thinking-Tokens und dauern länger
  * **Multimodaler Kontext** : Bis zu 16 Bilder, ein Audioclip, ein Videoclip und Dateien aus `Gemini Input Files`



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

## Gemini Helium: Video- und Audioanalyse

Laden Sie ein Video, trennen Sie Bild und Ton und senden Sie beides an den `Google Gemini`-Node, wobei Gemini Helium ausgewählt ist. Der Standard-Prompt fordert ein knappes Shot-Log mit Timecodes an. ![Gemini Helium Workflow, der ein Video liest und ein Shot-Log schreibt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Helium: Video and Audio Analysis“ suchen

**Eingangsmaterial**

## llm_pottery.mp4

In den `LoadVideo`-Node laden

  1. Laden Sie einen Clip in `LoadVideo`. `GetVideoComponents` trennt das Audio ab, und die Vorlage verbindet das Video mit `video_1` und das Audio mit `audio_1`.
  2. Behalten oder bearbeiten Sie den Prompt in `Google Gemini`, wählen Sie `thinking_level` und `video_processing` aus und führen Sie dann den Workflow aus.
  3. `Save Text` schreibt eine Textdatei namens `Gemini_shot_log.txt` unter `ComfyUI/output/Text/` mit der Antwort des Modells.
  4. Für reines Audio trennen Sie beide Eingänge und verbinden Sie einen `Load Audio`-Node mit dem ersten Audio-Anschluss.



## Node-Einstellungen, die die Ausgabe verändern

Einstellung| Wirkung  
---|---  
`model`| Wählen Sie **Gemini Helium** aus. Dasselbe Dropdown enthält auch Gemini 4 Neon, Hydrogen, Argon und Carbon, Gemini 3.8 Flash sowie ältere Gemini-Textmodelle  
`thinking_level`| `MINIMAL`, `LOW`, `MEDIUM`, `HIGH` oder `XHIGH`. Der Node verwendet standardmäßig `HIGH`; die Vorlage setzt `MEDIUM`  
`video_processing`| `auto` verwendet bis etwa 5 Minuten `static` und für längere Videos `agentic`. `static` tastet Frames in einem festen Takt ab; `agentic` lässt das Modell selbst durch die Zeitachse navigieren  
`max_output_tokens`| Obergrenze für generierte Token, einschließlich Thinking. Gemini Helium akzeptiert bis zu 65536; die Vorlage setzt 4096  
`images`, `audio`, `video`| Optionaler multimodaler Kontext. Bis zu 16 Bilder, ein Audioclip und ein Videoclip pro Anfrage  
`system_prompt`| Dauerhafte Anweisungen für das Modell, nützlich, wenn Sie einen Prompt für mehrere Clips wiederverwenden  
`files`| Optionaler Dateikontext aus dem Node `Gemini Input Files`. Laden Sie die Dateien zuerst in `ComfyUI/input/` hoch  
  
Gemini Helium verfügt über kein `temperature`\- oder `top_p`-Widget. Die Variation der Ausgabe ergibt sich aus dem Prompt, dem Thinking-Level und dem Seed; eine deterministische Ausgabe ist nicht garantiert.

## Hinweise

Die Vorlage Gemini Helium erfordert ComfyUI 0.50.0 oder höher.

  * Dieser Workflow läuft über Ihr Comfy-Konto und wird mit denselben Credits wie die anderen Partner-Nodes abgerechnet. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell, und unter [Grenzen für gleichzeitige Anfragen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig aktiv haben können.
  * [Gemini Helium per Code aufrufen](https://docs.comfy.org/de/development/comfy-router/models/google/gemini-helium/code) über Comfy Router mit Python-, TypeScript-, Swift- und cURL-Snippets.



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini-helium.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini-helium)

[Hunyuan3D-2](https://docs.comfy.org/de/tutorials/3d/hunyuan3D-2)[Gemini 4 Hydrogen](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-4-hydrogen)
