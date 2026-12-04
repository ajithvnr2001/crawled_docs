---
url: https://docs.comfy.org/de/tutorials/audio/minimax/minimax-music-3/
title: MiniMax Music 3 in ComfyUI: KI-Musikgenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.920928+00:00
---

# MiniMax Music 3 in ComfyUI: KI-Musikgenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/audio/minimax/minimax-music-3/

## Auf dieser Seite

Nach oben

  * Hauptmerkmale
  * Erste Schritte
  * MiniMax Music 3: Text-zu-Musik-Workflow
    * Modelldownload
    * Tipps für Prompts
    * Leitfaden für Prompts
  * Ausgabe



MiniMax Music 3

# MiniMax Music 3 in ComfyUI: KI-Musikgenerierung

Seite kopierenSeite kopieren

Erstellen Sie in ComfyUI mit dem Open-Weights-Modell MiniMax Music 3 komplette Songs bis 5 Minuten aus strukturierter Beschreibung und getaggten Songtexten.

Seite kopierenSeite kopieren

![MiniMax Music 3](https://raw.githubusercontent.com/MiniMax-AI/MiniMax-Music3/main/figures/Music3.png) [MiniMax Music 3](https://github.com/MiniMax-AI/MiniMax-Music3) ist MiniMaxs Musikgenerierungsmodell zum Erzeugen vollständiger Songs mit bis zu **fünf Minuten** Länge. Konditioniert auf Songtexte und eine detaillierte Musikbeschreibung erzeugt es strukturell kohärente Songs mit ausdrucksstarkem Gesang, sich entwickelnden Arrangements und stabiler Audioqualität bei langer Laufzeit. Generierte Beispiele finden Sie auf der [offiziellen Demo-Seite](https://minimax-ai.github.io/music3-demo/). MiniMax Music 3 verwendet eine hierarchische autoregressive Architektur mit einem globalen 8B-LLM für die musikalische Struktur über lange Strecken, einem lokalen 0.6B-LLM für akustische Details auf Frame-Ebene und einem kontinuierlichen Hidden-State-Synthesesystem auf Basis von Flow Matching und einem Flow-VAE. Die Ausgabe erfolgt als 32 kHz, 16-Bit-Stereo-Audio. Die Modellgewichte sind unter der [MiniMax-Music3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-Music3/blob/main/LICENSE) verfügbar. ComfyUI unterstützt MiniMax Music 3 nativ mit einem offiziellen Beispiel-Workflow: **MiniMax Music 3 Text to Music**.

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

Die [Community License](https://huggingface.co/MiniMaxAI/MiniMax-Music3/blob/main/LICENSE) erlaubt die kommerzielle Nutzung für Unternehmen mit einem Jahresumsatz unter 20 Millionen USD. Oberhalb dieser Schwelle erfordert die kommerzielle Nutzung eine [kommerzielle Lizenz von MiniMax](https://comfy.org/minimax/license), die über Comfy erhältlich ist, den einzigen offiziellen Wiederverkäufer.

## Hauptmerkmale

  * **Komplette Songs** : Generieren Sie vollständige Tracks mit bis zu 5 Minuten Länge inklusive Intro, Strophe, Pre-Chorus, Refrain, Bridge, Instrumentalteil und Outro
  * **Steuerung über zwei Eingaben** : Eine strukturierte **Caption** definiert Musikstil, Stimmung, Gesang und Arrangement, während **Lyrics** mit Abschnitts-Tags (`[Intro]`, `[Verse]`, `[Chorus]`, `[Bridge]`, `[Instrumental]`, `[Outro]`) die Songstruktur steuern
  * **Kohärenz über lange Sequenzen** : Behält musikalische Themen, Rhythmus, Stimmidentität und den Verlauf des Arrangements über lange Sequenzen hinweg bei
  * **Ausdrucksstarker Gesang** : Natürliche Gesangssynthese mit Kontrolle über Melodie, Aussprache und mehrschichtige Harmonien
  * **Offene Gewichte** : Lokal in ComfyUI ausführen mit voller Kontrolle über jeden Parameter



## Erste Schritte

MiniMax Music 3 wird in ComfyUI mit offenen Gewichten unterstützt. So legen Sie los:

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Navigieren Sie zu **Template Library** > **Audio** und wählen Sie den Workflow **MiniMax Music 3**.
  3. Folgen Sie dem Pop-up, um die Modelle herunterzuladen und den Workflow auszuführen.

Die für ComfyUI vorbereiteten Modelldateien (neu verpacktes Diffusionsmodell, Text-Encoder und VAE) werden auf Hugging Face im Repository [Comfy-Org/MiniMax-Music-3](https://huggingface.co/Comfy-Org/MiniMax-Music-3) gehostet. Die ursprünglichen Modellgewichte sind im Repository [MiniMaxAI/MiniMax-Music3](https://huggingface.co/MiniMaxAI/MiniMax-Music3) verfügbar.

## MiniMax Music 3: Text-zu-Musik-Workflow

Erzeugen Sie aus einer strukturierten Musik-Caption und einem Liedtext einen kompletten Song. ![MiniMax Music 3 Text to Music Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/audio_minimax_music_3.png)

## Run on Comfy Cloud

In Comfy Cloud öffnen

## Download Workflow

JSON herunterladen oder in der Template Library nach “MiniMax Music 3” suchen

Der Workflow nimmt zwei Texteingaben entgegen und erzeugt daraus einen fertigen Song. Der Text-Encoder erzeugt aus Caption und Liedtext die akustische Konditionierungssequenz, das Diffusionsmodell synthetisiert das Audio-Latent, und das Audio-VAE dekodiert es zu einer 32-kHz-Stereospur, die als MP3 gespeichert wird. **Workflow-Steuerung** :

  * **Caption** : Die Musikbeschreibung. Schreiben Sie sie in drei Abschnitten: **Global Metadata** (Genre, BPM, Tonart, Tonleiter, emotionale Entwicklung, Hörsituation, Produktionsprofil), **Vocal Details** (Geschlecht der Stimme, Timbre, Gesangsstil, Harmonien, Gesangseffekte) und **Arrangement** (Haupt- und Nebeninstrumente, Groove, Bass, Percussion, Texturen, räumliche Effekte). Je konkreter die Beschreibung, desto näher liegt das Ergebnis am Ziel
  * **Lyrics** : Der zu singende Text mit Abschnitts-Tags wie `[Intro]`, `[Verse]`, `[Chorus]`, `[Bridge]`, `[Instrumental]` und `[Outro]`. Die Tags sind die strukturellen Anweisungen, der Liedtext vermittelt die Stimmung
  * **max_duration** : Ziellänge des Songs in Sekunden (die Vorlage nutzt standardmäßig 60 Sekunden, das Modell unterstützt bis etwa 300 Sekunden / 5 Minuten). Längere Songs brauchen mehr Zeit und VRAM
  * **seed** : Zufallswert für die Generierung. Fest gehalten reproduziert er denselben Song, geändert liefert er eine andere Version
  * **tiled_decode** : Dekodiert das Audio-VAE in überlappenden Kacheln, um den VRAM-Verbrauch zu senken. Hilfreich für lange Songs auf GPUs mit wenig VRAM. Etwas langsamer und mit geringem Risiko für Nahtstellen an den Kachelgrenzen. Auf GPUs mit viel VRAM für beste Qualität abschalten



### Modelldownload

## Diffusion Model (FP16)

minimax_music3_dit_fp16.safetensors → ComfyUI/models/diffusion_models/

## Diffusion Model (INT8)

minimax_music3_dit_int8_convrot.safetensors → ComfyUI/models/diffusion_models/ (für wenig VRAM)

## Text Encoder (INT8)

minimax_music3_text_encoder_pruned_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## VAE

minimax_music3_dav.safetensors → ComfyUI/models/vae/

Legen Sie die Dateien in den folgenden Ordnern ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── minimax_music3_dit_fp16.safetensors
    │   │   └── minimax_music3_dit_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── minimax_music3_text_encoder_pruned_int8_convrot.safetensors
    │   └── 📂 vae/
    │       └── minimax_music3_dav.safetensors
    

### Tipps für Prompts

  1. **Caption in drei Abschnitte gliedern** : Global Metadata, Vocal Details und Arrangement. Das Modell folgt nicht nur einem globalen Stil, sondern der musikalischen Entwicklung des Songs über die Zeit
  2. **Abschnitts-Tags im Liedtext verwenden** : `[Intro]`, `[Verse]`, `[Pre-Chorus]`, `[Chorus]`, `[Post-Chorus]`, `[Bridge]`, `[Instrumental]`, `[Solo]` und `[Outro]` geben dem Modell eine explizite strukturelle Steuerung
  3. **Nur die Tags als strukturelle Anweisung nutzen** : Die Tags werden ausgeführt, der Liedtext selbst vermittelt Stimmung, nicht Struktur
  4. **Dauer und Ressourcen austarieren** : Längere Songs brauchen mehr Zeit und VRAM. Nutzen Sie für lange Songs auf GPUs mit wenig VRAM das INT8-Diffusionsmodell und die gekachelte Dekodierung



#### Leitfaden für Prompts

Die [offizielle Demo-Seite](https://minimax-ai.github.io/music3-demo/) zeigt 26 Beispieltracks aus 11 Genres (Pop, Rock, R&B, Hip-Hop, Dance Pop, Country, Soul, Funk, Blues, Bossa Nova und Urban), jeweils mit vollständiger strukturierter Caption im Format Global Metadata / Vocal Details / Arrangement. Nutzen Sie sie als Vorlage für eigene Captions. MiniMax veröffentlicht außerdem einen offiziellen [Skill zum Umschreiben von Musik-Captions](https://github.com/MiniMax-AI/MiniMax-Music3), der eine kurze Musikbeschreibung und optional getaggte Lyrics in eine ausführliche strukturierte Caption für Music 3.0 umwandelt. Der Skill baut ein stimmiges, abschnittsweise gegliedertes Arrangement mit globalen Metadaten, Gesangsdetails und Arrangement-Beschreibungen auf, behält explizite musikalische Vorgaben bei und lässt den Liedtext im Lyrics-Eingabefeld. Installation:
    
    
    npx skills add MiniMax-AI/MiniMax-Music3 --skill music-caption-rewriter
    

## Ausgabe

Das generierte Lied wird in `ComfyUI/output/audio/audio_minimax_music3.mp3` gespeichert (oder unter dem Dateinamen, der im Node SaveAudioAdvanced festgelegt ist).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/audio/minimax/minimax-music-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/audio/minimax/minimax-music-3)

[YuE2](https://docs.comfy.org/de/tutorials/audio/yue2/yue2)[Stable Audio 1.0](https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-1)
