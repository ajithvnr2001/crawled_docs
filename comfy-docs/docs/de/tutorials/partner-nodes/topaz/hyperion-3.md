---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/hyperion-3/
title: Topaz Hyperion 3: Videokonvertierung von SDR zu HDR und von 8 Bit zu 10 Bit - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:44.480628+00:00
---

# Topaz Hyperion 3: Videokonvertierung von SDR zu HDR und von 8 Bit zu 10 Bit - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/hyperion-3/

## Auf dieser Seite

Nach oben

  * Was Topaz Hyperion 3 gut kann
  * Topaz Hyperion 3
    * Hyperion 3 HDR: SDR zu HDR
    * Hyperion 3 Bit-Depth: 8-Bit zu 10-Bit SDR
    * Steuerungen
    * Schritte zur Ausführung
  * Loslegen



Topaz

# Topaz Hyperion 3: Videokonvertierung von SDR zu HDR und von 8 Bit zu 10 Bit

Seite kopierenSeite kopieren

Mit Topaz Hyperion 3 in ComfyUI konvertieren Sie SDR-Video in 10-Bit-HDR oder 8-Bit-SDR in 10-Bit-SDR, bei gleicher Quellauflösung und Bildrate.

Seite kopierenSeite kopieren

Topaz Hyperion 3 ist ein Videokonvertierungsmodell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es ändert die Farbe und die Bittiefe eines Clips, ohne dessen Auflösung oder Bildrate zu verändern. Ein Modus wandelt SDR-Material in 10-Bit-HDR um, der andere hebt 8-Bit-SDR auf 10-Bit-SDR an. Beide Modi werden über den Node **Topaz Hyperion Video HDR & Bit Depth** ausgeführt.

## Was Topaz Hyperion 3 gut kann

  * **HDR aus SDR** : Wandelt SDR-Video mit PQ und BT.2020-Primärfarben in 10-Bit-HDR um
  * **10 Bit ohne HDR** : Hebt 8-Bit-Video auf 10 Bit an und belässt es als SDR, bereit für das Color Grading
  * **Banding bereinigen** : Die Banding-Reduktion glättet Himmel und Verläufe, die sichtbare Abstufungen zeigen
  * **Getrennte Artefakt-Regler** : Rausch- und Kompressionsreduktion haben jeweils einen eigenen Regler
  * **Gleiche Größe, gleiche Geschwindigkeit** : Die Ausgabe behält Auflösung und Bildrate der Quelle bei
  * **Lange Clips** : Nimmt bis zu 9000 Eingabe-Frames an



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

## Topaz Hyperion 3

Beide Vorlagen verwenden denselben Node und unterscheiden sich nur beim Wert von `model`. Wählen Sie den Modus daher im Dropdown-Menü aus. `Hyperion 3 HDR` hat keine zusätzlichen Einstellungen; `Hyperion 3 Bit-Depth` fügt drei Schieberegler hinzu.

### Hyperion 3 HDR: SDR zu HDR

Konvertieren Sie einen SDR-Clip in 10-Bit-HDR bei seiner ursprünglichen Auflösung und Bildrate.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „SDR → HDR: Topaz Hyperion 3“ suchen

Setzen Sie `model` auf `Hyperion 3 HDR` und senden Sie einen SDR-Clip. Ein Video, das bereits HDR ist, wird abgelehnt, mit dem Hinweis, stattdessen den Bit-Depth-Modus zu verwenden. Prüfen Sie die gespeicherte Datei auf einem HDR-Display, da ein Standarddisplay sie flach darstellt.

### Hyperion 3 Bit-Depth: 8-Bit zu 10-Bit SDR

Heben Sie einen 8-Bit-SDR-Clip auf 10-Bit-SDR an und glätten Sie die Bänder, die in Verläufen sichtbar werden.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „8-bit → 10-bit SDR: Topaz Hyperion 3“ suchen

Die Ausgabe bleibt SDR, sodass sie überall abgespielt werden kann, wo auch die Quelle abgespielt wurde. Verwenden Sie einen 10-Bit-Player, um zu beurteilen, ob die Verläufe glatt ausgegeben wurden. Die Banding-Entfernung ist der Schieberegler, den Sie zuerst verstellen sollten; die Rausch- und Kompressionsentfernung beseitigt separate Artefakte in einer körnigen oder stark komprimierten Quelle.

### Steuerungen

Steuerung| Was sie bewirkt  
---|---  
`model`| `Hyperion 3 HDR` für SDR zu HDR, `Hyperion 3 Bit-Depth` für 8-Bit zu 10-Bit SDR  
`banding_removal`| Bit-Depth-Modus. 0 bis 1, Standard 0,5. Glättet Abstufungen in Himmelsbereichen und Verläufen  
`noise_removal`| Bit-Depth-Modus. 0 bis 1, Standard 0. Stärke der Rauschunterdrückung  
`compression_removal`| Bit-Depth-Modus. 0 bis 1, Standard 0,5. Reduziert Blockartefakte aus einer komprimierten Quelle  
  
Auflösung und Bildrate werden von der Eingabe übernommen, daher wird hier nichts hochskaliert. `Hyperion 3 HDR` benötigt mindestens 10 Frames, und beide Modi akzeptieren bis zu 9.000 Eingabeframes. Die gespeicherte Datei ist eine MP4-Datei, die als H265 Main10 codiert ist, wobei die Audiospur übernommen wird.

### Schritte zur Ausführung

  1. **Video laden** : Laden Sie Ihren Clip in **LoadVideo** hoch, oder wählen Sie ihn aus
  2. **Modus auswählen** : Setzen Sie `model` im Node **Topaz Hyperion Video HDR & Bit Depth** auf `Hyperion 3 HDR` oder `Hyperion 3 Bit-Depth`
  3. **Artefakte optimieren** (Bit-Depth-Modus): Passen Sie `banding_removal`, `noise_removal` und `compression_removal` an
  4. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter`, um auszuführen



## Loslegen

  1. ComfyUI auf 0.50.0 oder neuer aktualisieren
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `SDR → HDR: Topaz Hyperion 3` oder `8-bit → 10-bit SDR: Topaz Hyperion 3`



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/hyperion-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/hyperion-3)

[Topaz Labs](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/overview)[Starlight Fast 3](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)
