---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3/
title: Topaz Starlight Fast 3 in ComfyUI: Schnelles KI-Upscaling von Videos auf 4K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.000080+00:00
---

# Topaz Starlight Fast 3 in ComfyUI: Schnelles KI-Upscaling von Videos auf 4K - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Starlight Fast 3 geeignet ist
  * Topaz Starlight Fast 3
    * Steuerelemente
    * Workflow ausführen
  * Loslegen



Topaz

# Topaz Starlight Fast 3 in ComfyUI: Schnelles KI-Upscaling von Videos auf 4K

Seite kopierenSeite kopieren

SDR-Video mit Topaz Starlight Fast 3 in ComfyUI auf 1080p oder 4K hochskalieren: ein schneller Durchlauf ohne pro Clip nachzujustierende Detailregler.

Seite kopierenSeite kopieren

Topaz Starlight Fast 3 ist ein Video-Upscaling-Modell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es ist der schnelle Durchlauf der Starlight-Reihe: Wählen Sie eine Auflösung und starten Sie, ohne zwischen Clips Detailschieberegler anpassen zu müssen. Es läuft auf dem Node **Topaz Video Enhance** und verarbeitet SDR-Video.

## Wofür Topaz Starlight Fast 3 geeignet ist

  * **Schnelles Upscaling** : Erreicht Full HD (1080p) oder 4K (2160p) ohne Anpassung pro Clip
  * **Batch-Verarbeitung** : Dieselbe Einstellung funktioniert für einen ganzen Ordner mit SDR-Clips
  * **4K-Ausgabe** : Geht bis 2160p, dieselbe Obergrenze wie bei den langsameren Starlight-Modellen
  * **SDR-Material** : Für Video mit Standard-Dynamikumfang ausgelegt
  * **Optionale Frame-Interpolation** : Fügen Sie `apo-8` hinzu, um die Bildrate zu erhöhen und Bewegungen zu glätten
  * **Seitenverhältnis bleibt erhalten** : Die Ausgabe passt in den 1080p- oder 4K-Rahmen, statt gestreckt zu werden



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

## Topaz Starlight Fast 3

Führen Sie mit der Voreinstellung Starlight Fast 3 ein Upscale eines Clips durch. Der Workflow lädt ein Video, führt ein Upscale in der ausgewählten Auflösung durch und speichert das Ergebnis mit der Bildrate der Quelle.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Upscale: Topaz Starlight Fast 3“ suchen

### Steuerelemente

Steuerelement| Funktion  
---|---  
`upscaler_model`| Im Node **Topaz Video Enhance** auf `Starlight Fast 3` einstellen. Dasselbe Dropdown-Menü enthält `Starlight 2.7`, `Astra 2` und `Disabled`  
`upscaler_resolution`| `FullHD (1080p)` oder `4K (2160p)`  
`interpolation_model`| Standardmäßig `Disabled`, wodurch die Bildrate der Quelle beibehalten wird. `apo-8` aktiviert die Bildinterpolation mit `interpolation_frame_rate` von 15 bis 240, Standardwert 60  
  
Die Auflösung ist die einzige Einstellung, die dieses Modell ergänzt: Es gibt keinen Schärferegler. HDR-Eingaben werden hier abgelehnt. Senden Sie daher SDR-Clips an Starlight Fast 3 oder wechseln Sie für HDR-Quellen bei `upscaler_model` zu `Starlight 2.7`. Beim Upscale wird der Clip mit seinem eigenen Seitenverhältnis in den Zielrahmen eingepasst. Die gespeicherte Datei ist eine MP4-Datei im Format H265 Main10 mit übernommener Audiospur.

### Workflow ausführen

  1. **Video laden** : Laden Sie Ihren Clip in **LoadVideo** hoch oder wählen Sie ihn aus.
  2. **Upscaler auswählen** : Behalten Sie `Starlight Fast 3` im Node **Topaz Video Enhance** bei.
  3. **Auflösung festlegen** : `FullHD (1080p)` oder `4K (2160p)`
  4. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter`, um den Workflow auszuführen.



## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.50.0 oder neuer
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Video Upscale: Topaz Starlight Fast 3`



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)

[Hyperion 3](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/hyperion-3)[Starlight 2.7](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)
