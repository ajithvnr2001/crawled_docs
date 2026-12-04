---
url: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-clean-audio/
title: VEED Clean Audio: Sprachbereinigung f\u00fcr Audio und Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.652844+00:00
---

# VEED Clean Audio: Sprachbereinigung für Audio und Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-clean-audio/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Audio bereinigen
    * Audio bereinigen (in Video)
  * Node-Steuerung
  * Tipps
  * Loslegen



VEED

# VEED Clean Audio: Sprachbereinigung für Audio und Video

Seite kopierenSeite kopieren

Entfernen Sie Hintergrundgeräusche aus Sprache mit VEED Clean Audio in ComfyUI, in Aufzeichnungen oder Videos, optional mit Loudness-Normalisierung.

Seite kopierenSeite kopieren

**VEED Clean Audio** isoliert die Stimme in einer Aufzeichnung. Es entfernt Hintergrundrauschen, und da es für Sprache ausgelegt ist, verschwinden Musik und Soundeffekte zusammen mit dem Rauschen: Zurück kommt allein der Dialog, bereinigt und einsatzbereit. In ComfyUI läuft das Modell über zwei Partner-Nodes. **VEED Clean Audio** nimmt eine eigenständige Aufzeichnung und gibt bereinigtes Audio zurück. **VEED Clean Audio (in Video)** nimmt einen Clip, bereinigt nur dessen Tonspur und gibt das Video mit unverändertem Bild zurück. Beide sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden keine Modelldateien lokal herunter. Die beiden Nodes geben unterschiedliche Dinge zurück. **Clean Audio** liefert 48 kHz Mono-Audio. **Clean Audio (in Video)** liefert das Video selbst, mit unverändertem Bild und einer Tonspur, die durch diese bereinigte 48-kHz-Mono-Sprache ersetzt wurde. Beide akzeptieren Durchläufe bis zu 1799 Sekunden, also knapp 30 Minuten. Für Lip-Sync, sprechende Porträts und Hintergrundentfernung siehe [VEED Video Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video).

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

## Verfügbare Workflows

### Audio bereinigen

Bereinigen Sie eine Sprachaufzeichnung, bevor sie irgendwo anders hin weitergegeben wird. Der Node ist der erste Schritt einer Sprach-Pipeline: Senden Sie die bereinigte Sprache an einen Lip-Sync-Node, einen Transkriptionsschritt oder einen Mix, und der Grundrauschpegel des Originals erreicht diese nie. ![VEED Audio bereinigen: Vorschau des Workflows zur Sprachbereinigung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_clean_audio-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „VEED Clean Audio: Speech Cleanup“ suchen

**Eingabematerial**

## veed_clean_audio_noisy_input.wav

In den Node `LoadAudio` laden

### Audio bereinigen (in Video)

Bereinigen Sie die Sprache in einem Clip, ohne das Bild zu verändern. Nur die Tonspur wird ersetzt, und zwar durch die bereinigte 48-kHz-Mono-Sprache, sodass das Ergebnis derselbe Schnitt mit einer brauchbaren Sprachspur ist. ![VEED Audio bereinigen: Vorschau des Workflows zur Sprachbereinigung in Videos](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_clean_audio_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „VEED Clean Audio: Video Speech Cleanup“ suchen

**Eingabematerial**

## veed_clean_audio_input_h3_omniref_person_dialogue_plus_noise.mp4

In den Node `LoadVideo` laden. Der Clip benötigt eine Audiospur

Ein Clip ohne Audiospur bricht mit einem Fehler ab, statt ein stummes Video zurückzugeben. Nur die erste Audiospur bleibt erhalten: zusätzliche Audiospuren und eingebettete Untertitel werden verworfen. Exportieren Sie diese daher zuerst, wenn der Clip mehr als eine Spur enthält.

## Node-Steuerung

Steuerung| Werte| Gilt für| Wirkung  
---|---|---|---  
`audio`| Aufzeichnung, bis zu 1799 Sekunden| Clean Audio| Die zu bereinigende Sprache  
`video`| Clip mit Audio, bis zu 1799 Sekunden| Clean Audio (in Video)| Der Clip, dessen Tonspur bereinigt wird. Das Bild wird durch den Bereinigungsschritt nicht neu codiert  
`strength`| 0.0 bis 1.0, Standard 0.874| beide Nodes| Wie viel Rauschen unter der Sprache entfernt wird. Bei niedrigeren Werten bleibt mehr Raumton hinter der Stimme erhalten  
`loudness`| `normalize`, `keep input level`| beide Nodes| Ob die Ausgabe auf eine Ziel-Lautheit normalisiert wird  
`target_lufs`| -40 bis -8, Standard -19| beide Nodes, nur bei `normalize`| Integrierte Lautheit der Ausgabe  
  
Pausen zwischen Wörtern werden immer vollständig bereinigt, unabhängig davon, wie `strength` eingestellt ist, und Werte über dem Standard ändern nur wenig. Peaks werden bei -1.1 dBTP begrenzt, daher stoppt ein lautes Ziel früh: typische Sprache pendelt sich bei etwa -15 LUFS ein.

## Tipps

  * **Belassen Sie`strength` zunächst beim Standardwert.** Er ist auf Sprache abgestimmt. Verringern Sie ihn nur, wenn der Raumklang hinter der Stimme Teil des Tons ist, den Sie behalten möchten.
  * **Normalisieren Sie, wenn das bereinigte Audio zu anderen Clips passen muss.** Ein gemeinsames `target_lufs` sorgt dafür, dass eine Reihe von Aufzeichnungen auf demselben Pegel liegt.
  * **Erwarten Sie keine Musik zurück.** Musik und Effekte werden zusammen mit dem Rauschen entfernt, dieser Node bereinigt also Dialoge und keinen vollständigen Mix. Lassen Sie ihn auf dem Voice-Stem laufen, wenn eine Tonspur erhalten bleiben soll.
  * **Schneiden Sie lange Aufzeichnungen vor dem Lauf.** Die Obergrenze liegt bei 1799 Sekunden, und eine kürzere Datei ist zum Minutenpreis günstiger.
  * **Verketten Sie ihn mit den Talking-Nodes.** Bereinigte Sprache ist eine bessere Eingabe für Lip-Sync und Talking Portraits als die Rohaufzeichnung.



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Die Vorlagenbibliothek öffnen und nach `VEED` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/veed/veed-clean-audio.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/veed/veed-clean-audio)

[SFX 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/mirelo/mirelo-sfx)[Übersicht](https://docs.comfy.org/de/tutorials/partner-nodes/language/overview)
