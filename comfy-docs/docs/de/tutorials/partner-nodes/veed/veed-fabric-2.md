---
url: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-2/
title: VEED Fabric 2.0 in ComfyUI: Sprechendes Foto mit langen Takes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:32.212901+00:00
---

# VEED Fabric 2.0 in ComfyUI: Sprechendes Foto mit langen Takes - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-2/

## Auf dieser Seite

Nach oben

  * Fabric 2.0: Talking Photo
  * Was Sie wissen sollten
  * Node-Steuerung
  * Loslegen



VEED

# VEED Fabric 2.0 in ComfyUI: Sprechendes Foto mit langen Takes

Seite kopierenSeite kopieren

Ein Porträt mit VEED Fabric 2.0 in ComfyUI animieren: bis zu 5 Minuten lippensynchroner Sprache aus einem Foto und einer Audiospur, in 720p, 1080p oder 2k.

Seite kopierenSeite kopieren

VEED Fabric 2.0 verwandelt ein einzelnes Standbild und eine Audiospur in ein sprechendes Video mit Lippensynchronisation. Es ist für lange Aufnahmen ausgelegt: Der Clip ist so lang wie das Audio, bis zu 5 Minuten. Es handelt sich um einen Cloud-API-Node: Er erfordert ein Comfy-Konto mit Credits und lädt keine Modelldateien lokal herunter. Informationen zu Fabric 1.0, Lip-Sync und Hintergrundentfernung finden Sie unter [VEED Video Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video).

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

## Fabric 2.0: Talking Photo

Die Vorlage kombiniert ein frontales Porträt mit einer Erzählspur und schreibt den fertigen Clip in eine Videodatei.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “VEED Fabric 2.0: Talking Photo” suchen

**Eingabematerialien**

## sea_captain_portrait.png

In den Node `LoadImage` laden. Ein deutlich sichtbares, frontal ausgerichtetes Gesicht

## sea_captain_narration.flac

In den Node `LoadAudio` laden. Die Sprache bestimmt die Lippenbewegung und die Länge des Clips

## Was Sie wissen sollten

  * **Länge folgt dem Audio** : die Sprachaufnahme dauert 1 bis 300 Sekunden und das Video ist genau so lang. Teilen Sie längere Sprachaufnahmen in Clips auf.
  * **Ein Gesicht pro Durchlauf** : Verwenden Sie ein frontales Porträt mit unbedecktem Mund. Der Clip wird im Format 16:9, 9:16, 1:1 oder nahe 3:2 bzw. 2:3 ausgegeben; jede andere Form wird auf das nächstliegende dieser Formate zugeschnitten.
  * **Kein Prompt** : Das Foto und das Audio bestimmen die Performance. Für die Gestensteuerung verwenden Sie [Fabric H3](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-h3) mit einem Take unter 14 Sekunden.
  * **Auflösung** : `720p`, `1080p` (Standard) oder `2k`. Die Vorlage startet mit `720p`; wechseln Sie im Node zu `1080p` oder `2k`, wenn Sie diese Auflösung möchten. Der Node rechnet pro Sekunde ab, daher steigt der Preis mit der Auflösung.
  * **Seed** : ändern Sie den Wert, um den Node erneut auszuführen. Bei unveränderten Eingängen kann derselbe Seed das zwischengespeicherte Video wiederverwenden; wenn der Node ausgeführt wird, ist das Ergebnis unabhängig vom Seed nicht deterministisch.



## Node-Steuerung

Steuerung| Werte| Wirkung  
---|---|---  
`image`| Bild| Das sprechende Gesicht, auf die nächstgelegene Ausgabeform zugeschnitten  
`audio`| Tonspur| Die Sprache, mit der synchronisiert wird, 1 bis 300 Sekunden. Legt die Clip-Länge fest  
`resolution`| `720p`, `1080p`, `2k`| Ausgabeauflösung. Der Node verwendet standardmäßig `1080p`; die Vorlage beginnt bei `720p`  
`seed`| Ganzzahl| Nur Steuerung für „Erneut ausführen“  
  
## Loslegen

  1. Aktualisieren Sie ComfyUI auf einen Nightly-Build nach 0.49.1: Der Node VEED Fabric 2.0 ist in 0.49.1 oder früheren Builds nicht enthalten. Stellen Sie in der Desktop-App den Update-Kanal auf **Latest on GitHub**
  2. Wechseln Sie zur Template Library und suchen Sie nach `VEED Fabric 2.0`
  3. Laden Sie ein Porträt und eine Sprachspur in die Nodes `LoadImage` und `LoadAudio`, wählen Sie eine `resolution` und klicken Sie dann auf **Queue**



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/veed/veed-fabric-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/veed/veed-fabric-2)

[Astra 2](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/astra-2)[Fabric H3](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-h3)
