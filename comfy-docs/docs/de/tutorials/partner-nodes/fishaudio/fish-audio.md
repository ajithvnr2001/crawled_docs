---
url: https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/fish-audio/
title: Fish Audio: Text zu Sprache, Stimmklonung und Sprache zu Text in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:45.652450+00:00
---

# Fish Audio: Text zu Sprache, Stimmklonung und Sprache zu Text in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/fish-audio/

## Auf dieser Seite

Nach oben

  * Fish Audio in ComfyUI verwenden
    * Ein Modell wählen
    * Stimmen verbinden
    * Grenzen beim Klonen von Stimmen
    * Konto und Preise
  * Verfügbare Workflows
    * Fish Audio: Text zu Sprache
    * Fish Audio: Stimmklon zu Sprache
    * Fish Audio: Sprache zu Text
  * Loslegen



Fish Audio

# Fish Audio: Text zu Sprache, Stimmklonung und Sprache zu Text in ComfyUI

Seite kopierenSeite kopieren

Fish Audio TTS, Stimmklonung und Sprache-zu-Text in ComfyUI: Vorlagen, Node-Einrichtung und Cloud-Links

Seite kopierenSeite kopieren

Fish Audio ist ein Sprach-KI-Dienst für Text-to-Speech, Voice Cloning und Speech-to-Text. In ComfyUI steht er als vier Partner-Nodes zur Verfügung: Text to Speech, Speech to Text, Voice Selector und Instant Voice Clone. Diese Seite führt durch die fertigen Workflow-Vorlagen und zeigt, wie Sie die Nodes verbinden. Die vollständige Referenz zu den Inline-Tags (Emotionen, Tonfall, Pausen, Phoneme) finden Sie im [Fish Audio Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide). Das neueste Text-to-Speech-Modell, Drama 3, hat eine eigene Seite: [Fish Audio Drama 3](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/drama-3).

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

## Fish Audio in ComfyUI verwenden

Die Fish Audio Partner-Nodes sind im Node-Menü unter `partner/audio/Fish Audio` verfügbar. Vier Nodes decken den Workflow ab:

  * **Fish Audio Text zu Sprache** : wandelt Text in Sprache um, gibt `AUDIO` aus
  * **Fish Audio Sprache zu Text** : transkribiert Audio in Text, gibt `text`, `language_code` und `segments_json` aus
  * **Fish Audio Voice Selector** : wählt eine der voreingestellten Stimmen aus oder verbindet ein beliebiges fish.audio-Stimmenmodell über `custom` (die ID in `https://fish.audio/m/<id>/`), gibt `voice` aus
  * **Fish Audio Instant Voice Clone** : erstellt aus Aufzeichnungen eine private geklonte Stimme, gibt `voice` aus



### Ein Modell wählen

Der Parameter `model` des Nodes Text zu Sprache bietet zwei Optionen:

  * `s2.1-pro` (empfohlen): unterstützt mehrere Sprecher über eine automatisch wachsende Liste von 0 bis 5 Stimmen-Eingängen
  * `s1` (Legacy): akzeptiert einen einzelnen optionalen Stimmen-Eingang und verwendet die Klammer-Syntax für Emotion-Tags, die im Prompt-Leitfaden beschrieben ist



Fish Audio stellt `s1` am 31. Dezember 2026 ein. Ab diesem Datum werden `s1`-Anfragen von `s2.1-pro` zum gleichen Preis bedient, und die Klammer-Syntax für Emotionen wird als Text vorgelesen, statt interpretiert zu werden. Wechseln Sie gespeicherte Workflows bis dahin zu `s2.1-pro` und schreiben Sie die Emotionsangaben als `[tag]` neu.

Das neueste Modell, `drama-3`, ist auf einer eigenen Seite dokumentiert: [Fish Audio Drama 3](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/drama-3).

### Stimmen verbinden

Der Ausgang `voice` des Voice Selector oder des Instant Voice Clone wird mit dem Node Text zu Sprache verbunden. Der Name der Eingabe hängt vom Modell ab: `s2.1-pro` (empfohlen) stellt den erweiterbaren Eingang `voices` bereit (bis zu 5 Stimmenplätze), während `s1` einen einzelnen optionalen Eingang `voice` hat. Bei einer verbundenen Stimme übergibt der Node sie intern als `reference_id`. Bei zwei oder mehr Stimmen müssen im Text die Sprecher mit `@Voice1`, `@Voice2` und so weiter markiert werden, und jede verbundene Stimme muss mindestens einmal im Text vorkommen, sonst meldet der Node einen Fehler. Siehe [Multi-Speaker-Dialog](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide#dialog-mit-mehreren-sprechern) im Prompt-Leitfaden.

### Grenzen beim Klonen von Stimmen

Der Node Fish Audio Instant Voice Clone akzeptiert 1 bis 20 Aufzeichnungen, empfiehlt 10 bis 30 Sekunden pro Aufzeichnung und prüft, dass die Gesamtdauer unter 270 Sekunden bleibt. Die Option `enhance_audio_quality` ist standardmäßig aktiviert. Tipps zum Aufnehmen finden Sie unter [Qualität beim Voice-Cloning](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide#qualit%C3%A4t-des-voice-clonings) im Prompt-Leitfaden.

### Konto und Preise

Die Nodes erfordern die Anmeldung mit einem ComfyUI-Konto und werden pro Nutzung abgerechnet. Referenzpreise aus den Nodes: Text zu Sprache kostet etwa $21.45 pro 1M Bytes Text, Sprache zu Text $0.00858 pro Minute, und Voice-Cloning ist kostenlos.

## Verfügbare Workflows

Drei fertige Vorlagen decken die wichtigsten Fish Audio-Abläufe ab: Text zu Sprache, Stimmenklonen zu Sprache und Sprache zu Text. Öffnen Sie sie in der Vorlagenbibliothek in ComfyUI oder führen Sie sie direkt auf Comfy Cloud aus. Die Vorlagen für Stimmenklonen und Sprache zu Text erfordern ComfyUI 0.34.0 oder neuer. Drama 3 hat zwei eigene Vorlagen, die auf der [Drama 3-Seite](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/drama-3) beschrieben sind.

### Fish Audio: Text zu Sprache

Generieren Sie Sprache aus Ihrem Skript mit einer vordefinierten Stimme. Schreiben Sie Ihren Text mit den Inline-Tags aus dem [Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide) und wählen Sie anschließend eine andere Vorgabe im Voice Selector oder verbinden Sie eine geklonte Stimme. ![Vorschau des Workflows Fish Audio: Text to Speech](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_text_to_speech-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Fish Audio: Text to Speech“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadAudio`-Node hoch:

## fish_audio_example.mp3

`LoadAudio`-Node 11 · `fish_audio_example.mp3`

### Fish Audio: Stimmklon zu Sprache

Klonen Sie eine Stimme aus einer kurzen Aufzeichnung und lassen Sie damit ein beliebiges Skript sprechen. Nehmen Sie 2 bis 3 Clips von 15 bis 20 Sekunden auf, laden Sie sie über den `LoadAudio`-Node hoch (oder nehmen Sie direkt im `RecordAudio`-Node auf) und verbinden Sie die Ausgabe von Instant Voice Clone mit dem Text to Speech-Node. Tipps zur Aufnahme finden Sie unter [Qualität beim Stimmenklonen](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide#qualit%C3%A4t-des-voice-clonings) im Prompt-Leitfaden. ![Vorschau des Workflows Fish Audio: Voice Clone to Speech](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_voice_clone_tts-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Fish Audio: Voice Clone to Speech“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadAudio`-Node hoch:

## api_fishaudio_voice_clone_tts_fish_audio_example.mp3

`LoadAudio`-Node 11 · `api_fishaudio_voice_clone_tts_fish_audio_example.mp3`

### Fish Audio: Sprache zu Text

Transkribieren Sie einen Audioclip in Text. Die Sprache wird über mehr als 80 Sprachen hinweg automatisch erkannt, und wenn Sie `precise_timestamps` aktivieren, erhalten Sie Start- und Endzeiten pro Segment als JSON, was für Untertitel praktisch ist. ![Vorschau des Workflows Fish Audio: Speech to Text](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_speech_to_text-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Fish Audio: Speech to Text“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadAudio`-Node hoch:

## fish_audio_example.mp3

`LoadAudio`-Node 11 · `fish_audio_example.mp3`

## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Öffnen Sie eine der oben genannten Vorlagen, oder fügen Sie die Fish Audio Nodes über das Node-Menü unter `partner/audio/Fish Audio` hinzu
  3. Melden Sie sich bei Ihrem ComfyUI-Konto an, wenn Sie dazu aufgefordert werden
  4. Schreiben Sie Ihr Skript mit den Inline-Tags aus dem [Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide)
  5. Führen Sie den Workflow aus und zeigen Sie das Audio in der Vorschau an oder speichern Sie es



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/fishaudio/fish-audio.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/fishaudio/fish-audio)

[Voice Isolation](https://docs.comfy.org/de/tutorials/partner-nodes/elevenlabs/voice-isolation)[Drama 3](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/drama-3)
