---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/
title: Topaz Starlight Precise 2.5 - KI-Video-Upscaling - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:03.373688+00:00
---

# Topaz Starlight Precise 2.5 - KI-Video-Upscaling - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Starlight Precise 2.5 geeignet ist
  * Beispielausgaben
  * Starlight Precise 2.5 ausführen
    * Schritte zur Ausführung
  * Loslegen



Topaz

# Topaz Starlight Precise 2.5 - KI-Video-Upscaling

Seite kopierenSeite kopieren

Videos mit Topaz Starlight Precise 2.5 auf dem Legacy-Node Topaz Video Enhance in ComfyUI hochskalieren: schärferes 4K, weniger Artefakte für Realfilm

Seite kopierenSeite kopieren

Topaz Starlight Precise 2.5 ist ein Video-Upscaling-Modell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es skaliert Videos bis zu einer Auflösung von 4K hoch und liefert dabei eine schärfere Ausgabe mit weniger Artefakten.

Starlight Precise 2.5 läuft jetzt nur noch auf dem Legacy-Node **Topaz Video Enhance (Legacy)**. Die Vorlage, die dieses Modell früher enthielt, `api_topaz_starlight_precise25`, wurde umgelenkt und führt jetzt Starlight 2.7 in ihrem Aktions-Preset aus. Die aktuellen Workflows finden Sie unter [Topaz Starlight 2.7](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7) und [Topaz Starlight Fast 3](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3).

## Wofür Topaz Starlight Precise 2.5 geeignet ist

  * **4K-Upscaling** : Skaliert Videos bis zu einer Auflösung von 4K hoch
  * **Schärfere Ergebnisse** : Schärfere Ausgabe mit weniger Artefakten
  * **Realfilmmaterial** : Wegen der reduzierten Artefakte gut für Realfilm-Videos geeignet
  * **Auflösungsoptionen** : Ausgabe in FullHD (1080p) oder 4K (2160p)



## Beispielausgaben

Video-Upscaling mit dem Modell Starlight Precise 2.5, das das schärfere, verbesserte Ergebnis zeigt:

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

## Starlight Precise 2.5 ausführen

Fügen Sie den Node **Topaz Video Enhance (Legacy)** aus der Node-Bibliothek hinzu, laden Sie einen Clip davor und wählen Sie `Starlight Precise 2.5` im Dropdown `upscaler_model`. Dasselbe Dropdown listet außerdem `Astra 2`, `Starlight (Astra) Fast`, `Starlight (Astra) Creative` und `Disabled`. Die neueren Modelle Starlight 2.7 und Starlight Fast 3 gehören zum aktuellen Node **Topaz Video Enhance**.

### Schritte zur Ausführung

  1. **Video laden** : Laden Sie Ihren Clip in **LoadVideo** hoch oder wählen Sie ihn dort aus
  2. **Upscaler auswählen** : Stellen Sie `upscaler_model` am Node **Topaz Video Enhance (Legacy)** (`TopazVideoEnhanceV2`) auf `Starlight Precise 2.5` ein
  3. **Auflösung festlegen** : `FullHD (1080p)` oder `4K (2160p)`
  4. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter` zum Ausführen



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. **Topaz Video Enhance (Legacy)** aus der Node-Bibliothek hinzufügen und `upscaler_model` auf `Starlight Precise 2.5` stellen



Zuletzt geändert am 29. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)

[Starlight 2.7](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)[Video Enhance Astra](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-astra)
