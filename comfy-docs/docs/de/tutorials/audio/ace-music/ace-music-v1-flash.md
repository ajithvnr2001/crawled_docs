---
url: https://docs.comfy.org/de/tutorials/audio/ace-music/ace-music-v1-flash/
title: ACE Music V1 Flash in ComfyUI: Text zu Musik - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:53.817458+00:00
---

# ACE Music V1 Flash in ComfyUI: Text zu Musik - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/audio/ace-music/ace-music-v1-flash/

## Auf dieser Seite

Nach oben

  * ACE Music V1 Flash Workflow
  * Modelle herunterladen
  * Verwandte Ressourcen



ACE Music

# ACE Music V1 Flash in ComfyUI: Text zu Musik

Seite kopierenSeite kopieren

Erzeugen Sie mit ACE Music V1 Flash komplette Songs bis zu 10 Minuten in ComfyUI, aus Beschreibung und optionalem Songtext, in 48 kHz Stereo und 30 Sprachen.

Seite kopierenSeite kopieren

ACE Music V1 Flash ist ACEs Musikmodell mit offenen Gewichten für lokale Inferenz. Es basiert auf Qwen3.5 2B und wurde zu einem geloopten Transformer umgebaut, der einen ganzen Song schneller streamt, als er abgespielt wird. Sie geben eine Beschreibung der Musik und optional einen Songtext an, und es schreibt zuerst die Partitur und dann das Audio. Ein Durchlauf erzeugt bis zu 10 Minuten 48-kHz-Stereo-Audio, gesungen in 30 Sprachen. Lassen Sie den Songtext leer, erhalten Sie einen rein instrumentalen Track.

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

Das Modell steht unter der [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE). Kommerzielle Nutzung ist erlaubt. Übersteigt der Jahresumsatz 500.000 USD, müssen Sie den Lizenzgeber innerhalb von 30 Tagen schriftlich informieren. Bestehende Nutzung darf ab dieser Mitteilung 90 Tage weiterlaufen; danach ist eine separate schriftliche Lizenz nötig. Als Musikgenerierungsdienst für andere ist unabhängig vom Umsatz eine separate Lizenz erforderlich.

## ACE Music V1 Flash Workflow

Die Vorlage heißt **ACE Music V1 Flash: Text to Music**. Sie schreibt eine Partitur und einen Plan, generiert die Audio-Codes aus Ihrer Caption und Ihren Lyrics und sampelt anschließend die Wellenform. ![ACE Music V1 Flash Workflow für Text zu Musik](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash-1.webp)

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „ACE Music V1 Flash“

Füllen Sie vier Eingänge aus:

  * **Caption** : beschreiben Sie den Klang, nicht die Wörter. Nennen Sie die Sprache, wenn die Lyrics nicht auf Englisch sind
  * **Lyrics** : verwenden Sie die Tags `[Verse]` und `[Chorus]` jeweils in einer eigenen Zeile. Ein leeres Feld bedeutet instrumental
  * **Maximum duration** : eine Obergrenze in Sekunden, bis zu 600. Die tatsächliche Länge kommt am Ausgang `seconds` des Nodes Generate Music zurück und speist das leere Latent
  * **Seed** : legt die Melodie und den Plan fest. Der KSampler hat einen eigenen Seed für die Wellenform

Caption und Lyrics sind zusammen auf 4096 Zeichen begrenzt. Der Node **ACE Music Flash Generate ABC** schreibt die Partitur und einen YAML-Plan (bpm, key, metre, language) und übergibt beides an **ACE Music Flash Generate Music**. Um ohne Partitur zu laufen, trennen Sie die Verbindungen `abc` und `plan` zu Generate Music und setzen dessen `plan_mode` auf `generate`; dann entscheidet `generate missing ABC`, ob er eine eigene Partitur schreibt (`true`) oder ohne läuft (`false`, am schnellsten). Lassen Sie `plan_mode` auf `use supplied plan`, solange die Plan-Verbindung besteht. Umgehen Sie den ABC-Node nicht mit `Ctrl+B`: Beim Umgehen wird sein Caption-Eingang auf beide Textausgänge weitergeleitet, sodass Generate Music das Caption nicht als Plan lesen kann und fehlschlägt. Dieser Graph unterstützt weder Referenz-Audio noch Voice Clone, Gesang im Timbre eines Referenztracks, Section Repaint, Prefix Retake, Streaming, Stems oder Transkription.

## Modelle herunterladen

## Checkpoint (INT8)

ace_music_v1_flash_int8_convrot.safetensors (6.92 GB) → ComfyUI/models/checkpoints/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ace_music_v1_flash_int8_convrot.safetensors
    

Der für ComfyUI vorbereitete Checkpoint wurde in [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) neu gepackt. Die ursprünglichen Gewichte befinden sich in [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash).

## Verwandte Ressourcen

  * [Projektseite](https://acemusic.ai/acemusic-v1-flash/)
  * [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/audio/ace-music/ace-music-v1-flash.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/audio/ace-music/ace-music-v1-flash)

[Stable Audio 3](https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-3)[ACE-Step 1.0](https://docs.comfy.org/de/tutorials/audio/ace-step/ace-step-v1)
