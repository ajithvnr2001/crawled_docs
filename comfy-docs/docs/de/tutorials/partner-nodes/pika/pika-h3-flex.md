---
url: https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-h3-flex/
title: Pika H3 Flex API in ComfyUI: Text, Bild und Referenzvideo - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:50.314265+00:00
---

# Pika H3 Flex API in ComfyUI: Text, Bild und Referenzvideo - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-h3-flex/

## Auf dieser Seite

Nach oben

  * Loslegen
  * Pika H3 Flex: Text zu Video (API)
  * Bild zu Video und First-Last-Frame
  * Referenz für Video
  * Pika-Audio-Nodes
  * Promptformat
  * Kosten



Pika

# Pika H3 Flex API in ComfyUI: Text, Bild und Referenzvideo

Seite kopierenSeite kopieren

Pika H3 Flex über die Partner-API in ComfyUI nutzen: Text, Bild, First-Last-Frame und Referenzvideo mit generiertem Audio von 480p bis 4K.

Seite kopierenSeite kopieren

Pika H3 Flex ist Pikas nachtrainierte Version von [MiniMax H3](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3), die über die Pika Partner-API bereitgestellt wird. Der Node **Pika H3 Flex Video** erzeugt einen Clip mit synchronisiertem Audio aus einem Prompt, einem ersten Frame oder einem letzten Frame, und der Node **Pika H3 Flex Reference to Video** ergänzt Referenzbilder, -videos und -audioclips. Keine der beiden Varianten lädt Gewichte herunter. Diese Seite behandelt die API-Version. Die Version mit offenen Gewichten, die zwei LoRA-Adapter lokal auf der H3-Basis ausführt, finden Sie unter [Pika H3 Flex](https://docs.comfy.org/de/tutorials/video/pika/pika-h3-flex).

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

## Loslegen

  1. ComfyUI auf 0.44.1 oder höher aktualisieren
  2. Zur Vorlagenbibliothek wechseln und nach `Pika H3 Flex` suchen
  3. Prompt schreiben und dann den Workflow ausführen



## Pika H3 Flex: Text zu Video (API)

Generieren Sie einen Clip mit generiertem Audio aus einem Text-Prompt, bis zu 15 Sekunden. ![Vorschau des Text-zu-Video-Workflows von Pika H3 Flex](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pika_h3_flex_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Pika H3 Flex: Text to Video (API)“ suchen

  * **Auflösung** : `480p`, `768p`, `1080p`, `2k` oder `4k`, Standard `768p`. `1080p` und höher werden mit 768p gerendert und einmalig einem Upscale unterzogen
  * **Dauer** : 5 bis 15 Sekunden. Die Ausgabe folgt einem Frame-Raster, wobei 5 Sekunden 124 Frames ergeben, also etwa 5.17 Sekunden
  * **Seitenverhältnis** : `auto` folgt dem ersten verbundenen Frame, andernfalls dem Prompt
  * **Prompt neu schreiben** : standardmäßig deaktiviert, wodurch der Prompt und der Seed reproduzierbar bleiben



## Bild zu Video und First-Last-Frame

Derselbe Node übernimmt beides. Verbinden Sie `first_frame` allein, um ein Startbild zu animieren, oder verbinden Sie `first_frame` und `last_frame` gemeinsam, um die Bewegung zwischen zwei festen Frames zu generieren.

## Referenz für Video

Der Node **Pika H3 Flex Reference to Video** generiert oder bearbeitet einen Clip anhand von Referenzmaterial: bis zu 9 Bilder, 3 Videos und 3 Audioclips, insgesamt 12 Referenzen. Videos und Audioclips müssen jeweils 2 bis 15 Sekunden lang sein, wobei für Videos und für Audio jeweils ein separates Limit von 15 Sekunden gilt. Verweisen Sie im Prompt in der Reihenfolge der Verbindungen mit `@Image1`, `@Video1` oder `@Audio1` auf die Referenzen. Schalten Sie `reference_video_audio` aus, wenn Sie eine neue Atmosphäre oder neue Musik anstelle des Tons aus den verbundenen Videos wünschen.

## Pika-Audio-Nodes

Drei Audio-Nodes laufen über dieselbe Pika-API und werden pro Sekunde generierten Audios abgerechnet:

  * **Pika Soundtrack** : ersetzt das Audio eines Videos von bis zu 10 Minuten durch eine synchronisierte Tonspur. Die Anweisung beschreibt die Soundeffekte, die Atmosphäre oder die Musik. Lassen Sie sie leer, damit das Audio aus dem Bild abgeleitet wird.
  * **Pika SFX** : generiert einen Soundeffekt aus einer Textbeschreibung, 1 bis 20 Sekunden lang.
  * **Pika Music** : generiert einen Song aus einem Text-Prompt und optionalen Songtexten, 10 bis 360 Sekunden, oder erstellt ein Cover eines Quell-Songs in dessen eigener Länge, begrenzt auf 5 bis 360 Sekunden.

Zu den Node-Steuerelementen, Prompt-Mustern und Limits der beiden textgesteuerten Audio-Nodes siehe [Pika Music und Pika SFX](https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-audio).

## Promptformat

Pika H3 Flex Prompts folgen der Struktur des Textmodus von MiniMax H3, bei der eine Beschreibung sowohl das Bild als auch den Ton enthält:
    
    
    integrated_multimodal_description: [Shot 1] Live-action, cinematic, ... The camera tracks low alongside the board ...
    
    overall_soundscape: Wind rushes past the microphone, the board slaps across shallow water ...
    
    non_diegetic_music: A bright electronic pulse at a fast tempo ...
    

Achten Sie darauf, dass jedes beschriebene Ereignis innerhalb der von Ihnen festgelegten Dauer bleibt. Die vollständige Promptstruktur, einschließlich Dialog-Tags und Shotlisten, finden Sie im [Leitfaden zum Schreiben von Prompts für MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md).

## Kosten

Video-Nodes werden pro Sekunde der Ausgabe abgerechnet, und der Tarif steigt mit der Auflösung. Die aktuellen Credits finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/pika/pika-h3-flex.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/pika/pika-h3-flex)

[Moonvalley Marey](https://docs.comfy.org/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)[Pika Music & SFX](https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-audio)
