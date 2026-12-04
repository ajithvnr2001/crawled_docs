---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-audio-1-5/
title: ByteDance Seed Audio 1.5 in ComfyUI: Sprache, Dubbing und Stems - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.167981+00:00
---

# ByteDance Seed Audio 1.5 in ComfyUI: Sprache, Dubbing und Stems - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-audio-1-5/

## Auf dieser Seite

Nach oben

  * Prompt-Format
  * Text to Audio
  * Text + Audio zu Audio
  * Video-Dubbing
  * Video-Übersetzung
  * Stem-Trennung
  * Wissenswertes



ByteDance

# ByteDance Seed Audio 1.5 in ComfyUI: Sprache, Dubbing und Stems

Seite kopierenSeite kopieren

Szenen mit Sprache, Musik und Effekten erzeugen, Stimmen klonen, Videos dubben oder übersetzen und einen Mix in Stems trennen mit Seed Audio 1.5.

Seite kopierenSeite kopieren

Seed Audio 1.5 verwandelt eine geschriebene Szene in fertiges Audio: Sprache, Atmosphäre, Effekte und Musik in einem Durchgang. Dasselbe Modell klont außerdem Stimmen, ersetzt oder übersetzt den Dialog in einem Video und zerlegt einen Mix in Gesang, Effekte und Musik. Ein Lauf dauert bis zu 360 Sekunden, Prompts umfassen bis zu 10.000 Zeichen, und die Sprachausgabe deckt 33 Sprachen ab.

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

## Prompt-Format

Jede Zeile, die gesprochen werden soll, gehört in doppelte Anführungszeichen. Text außerhalb der Anführungszeichen ist Regieanweisung, kein gesprochener Text. Benennen Sie Stimme und Vortragsweise außerhalb der Anführungszeichen und beschreiben Sie das Klangbett anhand dessen, was hörbar ist, zum Beispiel `[Music: sparse upright piano, low dynamic, fades at the end]`.

## Text to Audio

Beschreiben Sie die Szene, und der Node gibt die Mischung am Audio-Ausgang sowie eine SRT-Datei unter `subtitles` zurück. Die Vorlage verwendet eine Preset-Stimme; wechseln Sie `reference_mode` auf `voice clips`, um bis zu sechs Clips zu klonen, oder auf `character image`, damit ein Porträt die Stimme auswählt. ![Seed Audio 1.5: Vorschau des Text-to-Audio-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_t2a-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seed Audio 1.5: Text to Audio“ suchen

## Text + Audio zu Audio

Klonen Sie Stimmen aus kurzen Clips und spielen Sie damit eine neue Szene ein. Binden Sie jede Stimme einmalig über einen Socket (`@Audio1 says`, `@Audio2 replies`). Dabei werden die ersten 30 Sekunden jedes Clips verwendet, bis zu sechs Clips. ![Seed Audio 1.5: Text + Audio zu Audio, Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_ta2a-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seed Audio 1.5: Text + Audio to Audio“ suchen

**Eingabematerialien**

## seed_audio_1_5_voice_ref_woman.mp3

In die Stimmen-Eingabe `@Audio1` laden

## seed_audio_1_5_voice_ref_man.mp3

In die Stimmen-Eingabe `@Audio2` laden

## Video-Dubbing

Ersetzen Sie die Sprache in einem Clip, während Atmosphäre, Effekte und Musik erhalten bleiben. Clips sind 4 Sekunden bis 6 Minuten lang; alles über 1920x1080 wird herunterskaliert. Der Mund wird nicht neu animiert, es handelt sich also um einen Austausch der Tonspur, nicht um Lip-Sync. `pitch_rate` verschiebt die fertige Stimme in Halbtönen. ![Vorschau des Workflows Seed Audio 1.5: Video-Dubbing](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_dubbing-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seed Audio 1.5: Video Dubbing“ suchen

**Eingangsmaterial**

## seed_audio_1_5_dubbing_input.mp4

In den Node `LoadVideo` laden. Ein 5-sekündiger Talking-Head-Clip

## Video-Übersetzung

Übersetzen Sie die Sprache in einem Clip in eine andere Sprache und lassen Sie sie in der Stimme des Sprechers neu einsprechen, während Musik, Effekte und Timing unangetastet bleiben. `target_language` wählt eine von 30 Sprachen. Mit `translation` auf `auto` wird für Sie übersetzt, `glossary` legt Namen fest, und `custom subtitles` übernimmt Ihre eigene SRT-Datei. Der Mund folgt weiterhin der Ausgangssprache, fügen Sie also einen Lip-Sync-Node hinzu, wenn das Gesicht dazu passen muss. ![Vorschau des Workflows Seed Audio 1.5: Video-Übersetzung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_translation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seed Audio 1.5: Video Translation“ suchen

**Eingangsmaterial**

## seed_audio_1_5_dubbing_input.mp4

In den Node `LoadVideo` laden. Fünf Sekunden englische Sprache über einer Musikuntermalung

## Stem-Trennung

Teilen Sie einen fertigen Mix in `vocals`, `effects` und `music` auf, jeweils an einem eigenen Ausgang. Ein Stem, der im Mix nicht enthalten ist, wird leer zurückgegeben. Das Audio eines Videos hier einzuspeisen ist der übliche Weg, um sauberen Dialog zurückzugewinnen. ![Vorschau des Workflows Seed Audio 1.5: Stem-Trennung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_stem_separation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seed Audio 1.5: Stem Separation“ suchen

**Eingabematerial**

## seed_audio_1_5_stem_input.mp3

In den Node `LoadAudio` laden. Eine 15-sekündige Cafészene

## Wissenswertes

  * **Seed** : steuert, ob der Node erneut ausgeführt wird. Die Ergebnisse sind nicht deterministisch, daher erzeugt derselbe Seed nicht dasselbe Audio.
  * **Subtitles** : Die Nodes für Text zu Audio und Dubbing geben ein SRT in `subtitles` zurück, das die Vorlagen neben dem Audio speichern.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seed-audio-1-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seed-audio-1-5)

[Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1 0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-audio-1-0)
