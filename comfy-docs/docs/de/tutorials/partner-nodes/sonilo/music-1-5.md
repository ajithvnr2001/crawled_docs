---
url: https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/music-1-5/
title: Sonilo Music 1.5 in ComfyUI: Vom Songtext zum Song - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.667689+00:00
---

# Sonilo Music 1.5 in ComfyUI: Vom Songtext zum Song - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/music-1-5/

## Auf dieser Seite

Nach oben

  * Loslegen
  * Sonilo: Music 1.5 (Songtext zu Song)



Sonilo

# Sonilo Music 1.5 in ComfyUI: Vom Songtext zum Song

Seite kopierenSeite kopieren

Erzeugen Sie mit dem Sonilo Music 1.5 Partner-Node in ComfyUI einen kompletten Song mit Gesang: Prompt-Format, Text-Tags und Dauer.

Seite kopierenSeite kopieren

Sonilo Music 1.5 verwandelt einen geschriebenen Prompt in einen fertigen Song mit gesungenem Gesang. Beschreiben Sie zuerst den Stil, fügen Sie einen `Lyrics:`-Block mit Ihrem eigenen Text hinzu, und der Node singt ihn. Ohne Lyrics-Block schreibt das Modell seinen eigenen Text. Für Sonilo-Video-Soundtracks und den älteren Text-to-Music-Node siehe [Sonilo: Video to Music and Text to Audio](https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/video-to-music).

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

1

ComfyUI aktualisieren

Aktualisieren Sie ComfyUI auf eine Version, die den Node `Sonilo Music 1.5` enthält.

2

Den Sonilo Music 1.5 Workflow finden

Öffnen Sie die **Workflow-Bibliothek** , durchsuchen Sie **Vorlagen** und suchen Sie nach “Sonilo Music 1.5”.

3

Richtung und Songtext schreiben

Füllen Sie den Prompt aus und klicken Sie dann auf die Schaltfläche **Run** oder verwenden Sie `Ctrl(Cmd) + Enter`.

## Sonilo: Music 1.5 (Songtext zu Song)

Generieren Sie einen Song aus einem Text-Prompt. Der Prompt legt die musikalische Richtung fest, und der Lyrics-Block legt den Text fest, der gesungen wird. ![Vorschau des Sonilo Music 1.5 Workflows für Songtext zu Song](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_sonilo_music1_5-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Sonilo Music 1.5: Lyrics to Song” suchen

**Prompt-Format** : Beschreiben Sie zuerst die musikalische Richtung, setzen Sie dann `Lyrics:` in eine eigene Zeile und schreiben Sie den Song darunter. Klammer-Tags wie `[Verse]`, `[Chorus]` und `[Bridge]` stehen in einer eigenen Zeile über jedem Abschnitt, und Sie wiederholen das Tag jedes Mal, wenn dieser Abschnitt erneut kommt.

  * **Länge** : `auto` passt den Song an den Songtext an. Wechseln Sie `duration` auf `custom`, um eine Länge zwischen 10 und 360 Sekunden festzulegen; eine benutzerdefinierte Länge schneidet nicht passende Songtexte ab und wiederholt kurze
  * **Prompt-Limit** : 2000 Zeichen für die Richtung und den Songtext zusammen
  * **Instrumental** : Ohne `Lyrics:`-Block geben Sie `instrumental`, `no vocals` oder `lyric-free` in der Richtung an, um eine Hintergrundmusik statt eines Songs zu erhalten
  * **Ausgabe** : Die Vorlage schreibt eine MP3 über Save Audio (Advanced)

**Beispiel-Prompt:**
    
    
    Warm indie folk at 104 BPM, fingerpicked guitar, brushed drums, upright bass,
    male vocal with light harmonies, written for a cooking video intro.
    
    Lyrics:
    [Verse]
    Flour on the wooden board
    Make a well right in the core
    
    [Chorus]
    Roll it out, roll it thin
    Let the kitchen groove begin
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/sonilo/music-1-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/sonilo/music-1-5)

[Video zu Musik](https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/video-to-music)[HeyGen Voice 1.0](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-voice-1)
