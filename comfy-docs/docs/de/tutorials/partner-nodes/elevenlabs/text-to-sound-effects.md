---
url: https://docs.comfy.org/de/tutorials/partner-nodes/elevenlabs/text-to-sound-effects/
title: ElevenLabs Text zu Soundeffekten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:45.354695+00:00
---

# ElevenLabs Text zu Soundeffekten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/elevenlabs/text-to-sound-effects/

## Auf dieser Seite

Nach oben

  * Zentrale Funktionen
  * Node-Einstellungen
  * Verfügbare Workflows



ElevenLabs

# ElevenLabs Text zu Soundeffekten

Seite kopierenSeite kopieren

Generieren Sie Soundeffekte, Umgebungsaudio und Foley aus Textbeschreibungen mit ElevenLabs in ComfyUI.

Seite kopierenSeite kopieren

Generieren Sie Soundeffekte, Umgebungsaudio und Foley aus Textbeschreibungen. Beschreiben Sie das gewünschte Audio, von Schritten bis zu Gewittern, und ElevenLabs erzeugt den passenden Soundeffekt.

## Zentrale Funktionen

  * **Soundgenerierung per Text-Prompt** : Beschreiben Sie den Ton, erhalten Sie das Audio
  * **Ambient-Umgebungen** : Generieren Sie Hintergrundatmosphären und Raumklänge
  * **Foley-Effekte** : Erstellen Sie benutzerdefinierte Soundeffekte für Video- und Spieleproduktion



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

## Node-Einstellungen

  * **text** : Englische Beschreibung, bis zu 450 Zeichen. Prompts in anderen Sprachen werden oft vorgelesen, statt in einen Ton umgewandelt zu werden
  * **model** : `eleven_sfx_v3` oder `eleven_sfx_v2`. Die mitgelieferte Vorlage verwendet `eleven_sfx_v2`
  * **duration** : 0.5 bis 30 Sekunden, standardmäßig 5
  * **loop** : erzeugt einen sanft schleifenden Soundeffekt
  * **prompt_influence** : 0 bis 1, standardmäßig 0.3. Höhere Werte folgen dem Prompt genauer
  * **output_format** : `mp3_44100_192` oder `opus_48000_192`



## Verfügbare Workflows

## In der Cloud ausführen

Generieren Sie Soundeffekte aus Text.

## Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/elevenlabs/text-to-sound-effects.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/elevenlabs/text-to-sound-effects)

[Speech to Speech](https://docs.comfy.org/de/tutorials/partner-nodes/elevenlabs/speech-to-speech)[Text zu Dialog](https://docs.comfy.org/de/tutorials/partner-nodes/elevenlabs/text-to-dialogue)
