---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/
title: Topaz Starlight Precise 2.5 - KI-Video-Upscaling - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.476810+00:00
---

# Topaz Starlight Precise 2.5 - KI-Video-Upscaling - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Starlight Precise 2.5 geeignet ist
  * Beispielergebnisse
  * Topaz Starlight Precise 2.5
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Loslegen



Topaz

# Topaz Starlight Precise 2.5 - KI-Video-Upscaling

Seite kopierenSeite kopieren

Videos mit Topaz Starlight Precise 2.5 in ComfyUI hochskalieren: schärfere 4K-Ergebnisse mit weniger Artefakten für Realfilmmaterial

Seite kopierenSeite kopieren

Topaz Starlight Precise 2.5 ist ein Video-Upscaling-Modell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es skaliert MP4-Videos bis zu 4K-Auflösung mit schärferer Ausgabe und weniger Artefakten hoch.

## Wofür Topaz Starlight Precise 2.5 geeignet ist

  * **4K-Upscaling** : Skaliert MP4-Videos bis zu 4K-Auflösung hoch
  * **Schärfere Ergebnisse** : Schärfere Ausgabe mit weniger Artefakten
  * **Realfilmmaterial** : Weniger Artefakte machen das Modell zur guten Wahl für Realfilmvideos
  * **Auflösungsoptionen** : Ausgabe in FullHD (1080p) oder 4K (2160p)



## Beispielergebnisse

Video-Upscaling mit dem Modell Starlight Precise 2.5, das das schärfere verbesserte Ergebnis zeigt:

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

## Topaz Starlight Precise 2.5

Skalieren Sie ein Video mit dem Modell Starlight Precise 2.5 zu einer schärferen Ausgabe mit höherer Auflösung hoch. Dieser Workflow skaliert MP4-Videos bis 4K mit schärferer Ausgabe und weniger Artefakten hoch.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Upscale: Topaz Starlight Precise 2.5“ suchen

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadVideo** : liefert das Quellvideo
  * **TopazVideoEnhanceV2** : der zentrale Node, konfiguriert mit dem Upscaler-Modell `Starlight Precise 2.5`
  * **SaveVideo** : speichert das verbesserte Video



### Schritte zum Ausführen

  1. **Video laden** : Verbinden Sie Ihr MP4-Video mit dem **LoadVideo** -Node
  2. **Upscaler auswählen** : Behalten Sie `Starlight Precise 2.5` im **TopazVideoEnhanceV2** -Node
  3. **Auflösung festlegen** : `FullHD (1080p)` oder `4K (2160p)`
  4. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Topaz Starlight Precise 2.5`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)

[Topaz Labs](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/overview)[Video Enhance Astra](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-astra)
