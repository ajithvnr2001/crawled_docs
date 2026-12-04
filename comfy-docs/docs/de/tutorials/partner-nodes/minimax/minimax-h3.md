---
url: https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3/
title: MiniMax H3 API-Videogenerierung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.319950+00:00
---

# MiniMax H3 API-Videogenerierung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3/

## Auf dieser Seite

Nach oben

  * Was MiniMax H3 besonders gut kann
  * Beispielausgaben
  * MiniMax H3 API-Workflows
    * MiniMax H3 Max
    * MiniMax H3 Text zu Video
    * Tipps zum Prompting
    * Leitfaden zum Schreiben von Prompts
    * MiniMax H3 Max: Text zu Video
    * MiniMax H3 Max Turbo: Text zu Video
    * MiniMax H3 Erstes/letztes Frame zu Video
    * Tipps zum Prompting
    * Leitfaden zum Schreiben von Prompts
    * MiniMax H3 Max: Bild zu Video
    * MiniMax H3 Max Turbo: Bild zu Video
    * MiniMax H3 Referenz zu Video
    * Tipps zum Prompting
    * Leitfaden zum Schreiben von Prompts
    * MiniMax H3 Max: Erstes und letztes Frame zu Video
    * MiniMax H3 Max: Referenz zu Video



MiniMax

# MiniMax H3 API-Videogenerierung in ComfyUI

Seite kopierenSeite kopieren

Nutzen Sie die MiniMax H3 API-Nodes in ComfyUI für Text zu Video, erstes/letztes Bild und Referenz zu Video in der Cloud mit nativem Stereo-Audio.

Seite kopierenSeite kopieren

[MiniMax H3](https://www.minimax.io/blog/minimax-h3) ist MiniMax’ Allzweck-Modell für omni-modale Generierung und in ComfyUI über die MiniMax H3 API-Nodes verfügbar. Die API-Workflows führen die Generierung auf MiniMax’ Servern aus, daher sind weder Modell-Downloads noch eine lokale GPU erforderlich, und jede Sekunde generierten Videos wird Ihrem Comfy API-Konto in Rechnung gestellt. MiniMax H3 generiert Video mit **nativem Stereo-Audio** : Stimme, Soundeffekte und Musik werden in einem einzigen Forward Pass gemeinsam modelliert, statt im Nachhinein übereinandergelegt zu werden. Die Ausgabe erreicht bis zu 2K Auflösung bei 5-15 Sekunden pro Clip. **MiniMax H3 Max** ist eine Variante von MiniMax H3, die von fal für die Hochgeschwindigkeitsgenerierung nachtrainiert und in ComfyUI 0.34.2 zu denselben API-Nodes hinzugefügt wurde. Es generiert schneller als in Echtzeit, akzeptiert einen Prompt von bis zu 50.000 Zeichen und bietet die Auflösungen 480P und 768P mit einem optionalen zweistufigen Graph, der aus Nodes besteht, die ComfyUI bereits unterstützt: Prompt-Verbesserung über den Node MiniMax H3 Context IR, danach erneute Generierung in 2K mit dem Node MiniMax H3 Regenerate to 2K. **MiniMax H3 Max Turbo** ist eine schnellere und günstigere H3 Max-Option, die in ComfyUI 0.34.4 zu den Nodes Text to Video und First-Last-Frame hinzugefügt wurde. Sie rendert mit 480P oder 768P und verzichtet am Node First-Last-Frame auf die Steuerung des Seitenverhältnisses; dort folgt das Ausgabeverhältnis den Eingabe-Frames.

Diese API-Workflows laufen über Ihr Comfy-Konto auf MiniMax’ Servern. Um H3 für kommerzielle Arbeit lokal auf Ihrer eigenen Hardware auszuführen, benötigen Sie eine [kommerzielle MiniMax-Lizenz](https://comfy.org/minimax/license), die Sie über Comfy erhalten, den einzigen offiziellen Reseller.

## Was MiniMax H3 besonders gut kann

  * **Natives Stereo-Audio** : Stimme, Soundeffekte und Musik werden zusammen mit dem Video in einem einzigen Forward Pass modelliert, statt anschließend darübergelegt zu werden
  * **Hohe Auflösung** : Bis zu 2K Auflösung bei 5-15 Sekunden pro Clip
  * **Text zu Video** : Erzeugt Videos inklusive Audio aus Text-Prompts
  * **First-Last-Frame-Video** : Erzeugt die Bewegung zwischen einem ersten Frame und einem optionalen Bild als letztem Frame
  * **Referenzbasierte Generierung** : Erzeugt Videos auf Basis von bis zu 9 Referenzbildern, 3 Referenzvideos und 3 Referenzaudioclips
  * **MiniMax H3 Max** : Eine schnellere Variante mit 480P/768P-Ausgabe, langen Prompts und einer optionalen 2K-Upscale-Stufe. Der Reference-Node akzeptiert bei H3 Max bis zu 12 Referenzdateien
  * **MiniMax H3 Max Turbo** : Die schnellste H3 Max-Option für die Nodes Text to Video und First-Last-Frame, zu etwa der Hälfte des Max-Preises pro Sekunde



## Beispielausgaben

Text-zu-Video-Generierung aus einem einzelnen Prompt, mit nativem Stereo-Audio: Generierung aus erstem und letztem Frame, wobei das Modell die Bewegung zwischen zwei Frames erzeugt:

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

## MiniMax H3 API-Workflows

Die Vorlagenbibliothek enthält drei API-Beispiel-Workflows für das H3-Basismodell, vier für H3 Max und zwei für H3 Max Turbo:

  * **Text zu Video** : Videos aus Text-Prompts generieren
  * **First-Last-Frame zu Video** : Ein Video zwischen einem ersten und letzten Frame-Bild generieren
  * **Referenz zu Video** : Videos generieren, die auf Referenzbilder, -videos und -audio konditioniert sind
  * **H3 Max T2V / I2V / FLF2V / R2V** : Dieselben Modi über das schnellere MiniMax H3 Max Modell, mit optionaler Prompt-Verbesserung und 2K-Upscaling-Stufen, die in jeden Workflow integriert sind
  * **H3 Max Turbo T2V / I2V** : Text zu Video und First/Last-Frame-Video über das schnellste MiniMax H3 Max Turbo Modell, mit denselben optionalen Prompt-Verbesserungs- und 2K-Upscaling-Stufen



### MiniMax H3 Max

Die vier `api_minimax_h3_max_*` Vorlagen laufen auf dem MiniMax H3 Max Modell über dieselben API-Nodes: Die Nodes für Text zu Video und First-Last-Frame erhielten in ComfyUI 0.34.2 eine H3 Max Option, der Node für Referenz zu Video in 0.34.3. Aktualisieren Sie ComfyUI auf mindestens 0.34.3, um alle davon auszuführen. H3 Max generiert schneller als in Echtzeit und wird zu niedrigeren Sätzen als das Basismodell abgerechnet: 15.09 Credits/Sek. bei 480P und 24.14 Credits/Sek. bei 768P (siehe die [Minimax-Preistabelle](https://docs.comfy.org/de/tutorials/partner-nodes/pricing)). Jede Max-Vorlage fügt zwei optionale Stufen hinter einem Switch-Node hinzu, beide standardmäßig deaktiviert:

  1. **Prompt Enhance** : Schreibt den Prompt mit dem MiniMax H3 Context IR Node vor der Generierung um. Aktivieren Sie den booleschen Wert `Prompt Enhance`, um dies zu aktivieren
  2. **Upscale to 2K** : Führt den MiniMax H3 Regenerate to 2K Node auf dem Video des ersten Durchlaufs aus. Aktivieren Sie den booleschen Wert `Upscale to 2K`, um dies zu aktivieren

Beachten Sie Folgendes beim Verdrahten einer Max-Vorlage:

  * **Bei 768P generieren, wenn Sie Upscaling planen** : Der Node „Regenerate to 2K“ akzeptiert nur 768P-Quellvideo
  * **Dauern über Nodes hinweg abstimmen** : Generierung und Prompt-Verbesserung müssen dieselbe Dauer verwenden, sonst geraten die Stufen asynchron. Der Node „Regenerate to 2K“ hat keine Dauer-Eingabe; er rendert das übermittelte 768P-Video mit seiner ursprünglichen Dauer erneut
  * **Zusätzliche Eingänge duplizieren** : Die drei Nodes teilen zusätzlichen Kontext nicht automatisch. Wenn Sie ein Referenzvideo, Audio oder ein weiteres Bild hinzufügen, verbinden Sie dieselben Leitungen sowohl mit dem Context IR als auch mit dem Node „Regenerate“

Um die Besetzung in einem fertigen Clip auszutauschen, ihn neu zu rahmen, zu verlängern oder eine neue Einstellung einzufügen, verwenden Sie die H3 Max Editing-Nodes: siehe [MiniMax H3 Max Editing](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing).

### MiniMax H3 Text zu Video

Generieren Sie Videos aus Text-Prompts über die MiniMax H3 API, mit nativem Stereo-Audio.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „MiniMax H3: Text to Video“

#### Tipps zum Prompting

  1. **Prompt** : Beschreiben Sie die gesamte Szene und das zugehörige Audio (Dialoge, SFX, Musik) in einem Block
  2. **Dauer** : Die Dauer-Eingabe unterstützt 5 bis 15 Sekunden; der Workflow enthält eine schnelle 5-Sekunden-Vorschau
  3. **Auflösung und Seitenverhältnis** : Die API rendert in 2K; wählen Sie eine Voreinstellung für das Seitenverhältnis wie `16:9`, `9:16` oder `1:1`
  4. **Wasserzeichen** : Das AIGC-Wasserzeichen ist standardmäßig deaktiviert; aktivieren Sie es bei Bedarf in den erweiterten Einstellungen des Nodes



#### Leitfaden zum Schreiben von Prompts

MiniMax veröffentlicht einen offiziellen [Leitfaden zum Schreiben von Video-Prompts](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) für die Basis-Generierungsmodi: T2VA, I2VA, FL2VA und L2VA. Der Leitfaden erklärt, wie Sie einen Prompt in zeitlich getaktete Shots mit Kamerabewegung und Audio (Dialoge, SFX, Musik) strukturieren, und enthält Beispiele für jeden Modus.

#### MiniMax H3 Max: Text zu Video

Generieren Sie Videos aus Text-Prompts mit dem schnelleren Modell H3 Max. Die Vorlage rendert standardmäßig in 768P, mit optionaler Prompt-Verbesserung und 2K-Upscaling-Stufen. ![Vorschau des MiniMax H3 Max Text zu Video Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_max_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „MiniMax H3 Max: Text to Video“

#### MiniMax H3 Max Turbo: Text zu Video

Generieren Sie Videos aus Text-Prompts mit dem schnellsten Modell H3 Max Turbo. Die Vorlage rendert standardmäßig in 768P und 1:1, mit denselben optionalen Stufen für Prompt-Verbesserung und 2K-Upscaling wie die Max-Vorlagen. Erfordert ComfyUI 0.34.4 oder später. ![Vorschau des MiniMax H3 Max Turbo Text zu Video Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_max_turbo_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „MiniMax H3 Turbo: Text to Video“

### MiniMax H3 Erstes/letztes Frame zu Video

Generieren Sie ein Video zwischen einem ersten Frame und einem optionalen letzten Frame über die MiniMax H3 API. Das Seitenverhältnis der Ausgabe folgt den Eingabebildern.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3: FLF2V“ suchen

## Erstes Frame: angel-warrior-demon-battle-start.png

Erstes Frame für den Workflow oder verwenden Sie Ihr eigenes Bild.

## Letztes Frame: angel-warrior-demon-battle-end.png

Letztes Frame für den Workflow oder verwenden Sie Ihr eigenes Bild.

#### Tipps zum Prompting

  1. **Frames** : Die Eingabe `first_frame` ist erforderlich, `last_frame` ist optional. Das Modell generiert die Bewegung zwischen ihnen
  2. **Seitenverhältnis** : Die Ausgabe folgt den Eingabebildern, behalten Sie daher für beide Frames dasselbe Seitenverhältnis bei
  3. **Bildbeschränkungen** : Breite und Höhe jedes Frames müssen zwischen 256 und 5760 Pixeln liegen, mit einem Seitenverhältnis zwischen 2:5 und 5:2
  4. **Prompt** : Beschreiben Sie den Übergang zwischen den Frames und das gewünschte Audio (Dialog, SFX, Musik)



#### Leitfaden zum Schreiben von Prompts

MiniMax veröffentlicht einen offiziellen [Leitfaden zum Schreiben von Video-Prompts](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) für die Basis-Generierungsmodi: T2VA, I2VA, FL2VA und L2VA. Der Leitfaden erklärt, wie Sie einen Prompt in zeitlich getaktete Shots mit Kamerabewegung und Audio (Dialog, SFX, Musik) strukturieren, und enthält Beispiele für jeden Modus.

#### MiniMax H3 Max: Bild zu Video

Animieren Sie ein Standbild auf dem schnelleren H3 Max-Modell. Die Vorlage führt ein erstes Frame in den First-Last-Frame-Node ein (das letzte Frame bleibt optional) und enthält optionale Stufen zur Prompt-Verbesserung und zum 2K-Upscaling. ![Vorschau des Workflows MiniMax H3 Max Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_max_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3 Max: Image to Video“ suchen

## Eingabebild: sneaker_black.png

Eingabebild für den Workflow oder verwenden Sie Ihr eigenes.

#### MiniMax H3 Max Turbo: Bild zu Video

Animieren Sie ein Standbild auf dem schnellsten H3 Max Turbo-Modell. Die Vorlage führt ein erstes Frame in den First-Last-Frame-Node ein und enthält optionale Stufen zur Prompt-Verbesserung und zum 2K-Upscaling. Erfordert ComfyUI 0.34.4 oder später. ![Vorschau des Workflows MiniMax H3 Max Turbo Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_max_turbo_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3 Max Turbo: Image to Video“ suchen

### MiniMax H3 Referenz zu Video

Generieren Sie über die MiniMax H3 API Videos, die auf Referenzbilder, -videos und -audio konditioniert sind. ![Vorschau des Workflows MiniMax H3 Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3: Reference to Video“ suchen

## Referenzbild: 9panel_storyboard_golden_hour_clay_court.png

Storyboard-Referenz für den Workflow, oder verwenden Sie Ihre eigenen Bilder.

#### Tipps zum Prompting

  1. **Referenz per Tag** : Verweisen Sie auf jede Eingabe über ihre Reihenfolge im Prompt, zum Beispiel `Image 1`, `Video 1` oder `Audio 1`
  2. **Grenzen** : Bis zu 9 Referenzbilder, 3 Referenzvideos und 3 Referenzaudioclips. Jeder Video- oder Audioclip muss 2-15 Sekunden lang sein; Referenzvideo und -audio sind jeweils auf insgesamt 15 Sekunden begrenzt
  3. **Audio braucht einen visuellen Anker** : Referenzaudio kann nicht ohne mindestens ein Referenzbild oder -video verwendet werden
  4. **Videoanforderungen** : Referenzvideos müssen 23.976-60 FPS haben
  5. **Prompt** : Weisen Sie jeder Referenz eine Aufgabe zu (Identität, Stil, Bewegung, Stimme) und beschreiben Sie die Zielaufnahme; explizite Zuweisungen funktionieren in der Regel deutlich besser



#### Leitfaden zum Schreiben von Prompts

MiniMax veröffentlicht einen offiziellen [Prompt-Leitfaden für den Vollreferenzmodus](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md) für referenzgesteuerte Generierung (R2V). Der Leitfaden behandelt die Struktur der Rewrite-Ausgabe, einschließlich Subjektdefinitionen, Referenzbezeichnungen und Retention-Analyse, sowie die Frage, wie Sie jeder Referenz eine Rolle in der Zielaufnahme zuweisen.

#### MiniMax H3 Max: Erstes und letztes Frame zu Video

Generieren Sie mit dem schnelleren H3 Max-Modell ein Video zwischen einem ersten und einem letzten Frame-Bild, mit optionaler Prompt-Anreicherung und 2K-Upscaling-Stufen. ![Vorschau des Workflows MiniMax H3 Max Erstes und letztes Frame zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_max_flf2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3 Max: FLF2V“ suchen

## Erstes Frame: dream_face_first.png

Erstes Frame für den Workflow, oder verwenden Sie Ihr eigenes Bild.

## Letztes Frame: dream_face_last.png

Letztes Frame für den Workflow, oder verwenden Sie Ihr eigenes Bild.

#### MiniMax H3 Max: Referenz zu Video

Generieren Sie mit dem schnelleren H3 Max-Modell Videos, die auf Referenzmedien konditioniert sind. Der Node Reference akzeptiert bei H3 Max insgesamt bis zu 12 Referenzdateien, mit einer Option `reference_detail`, die Referenzbildauflösung gegen Kosten tauscht. ![Vorschau des Workflows MiniMax H3 Max Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_max_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3 Max: Reference to Video“ suchen

## Referenzbild: burdened_warrior_in_dreamscape.png

Referenzbild für den Workflow, oder verwenden Sie Ihre eigenen Bilder.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/minimax/minimax-h3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/minimax/minimax-h3)

[MiniMax S2V-01](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-s2v-01)[Minimax H3 Max Editing](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing)
