---
url: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-dubbing/
title: VEED Dubbing: Videosprache in ComfyUI \u00fcbersetzen und lippensynchronisieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.054243+00:00
---

# VEED Dubbing: Videosprache in ComfyUI übersetzen und lippensynchronisieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-dubbing/

## Auf dieser Seite

Nach oben

  * Verfügbarer Workflow
    * VEED-Synchronisation: Videoübersetzung
  * Node-Steuerung
  * Tipps
  * Loslegen



VEED

# VEED Dubbing: Videosprache in ComfyUI übersetzen und lippensynchronisieren

Seite kopierenSeite kopieren

Übersetzen Sie die Sprache eines Videos in ComfyUI mit VEED Dubbing: Stimmen werden geklont und Lippen an die Übersetzung angepasst.

Seite kopierenSeite kopieren

VEED Dubbing übersetzt die Sprache in einem Clip in eine andere Sprache. Die Stimme jeder sprechenden Person wird geklont und ihre Lippen werden an die Übersetzung angepasst, sodass das Ergebnis wie in der Zielsprache gesprochen wirkt und nicht wie untertitelt. In ComfyUI heißt der Node **VEED Dubbing** und bietet zwei Modellstufen. `standard` ist die günstigere Variante: Mono-Audio, 85 Zielsprachen, wobei Spanisch als lateinamerikanisches Spanisch und Portugiesisch als brasilianisches Portugiesisch ausgegeben wird. `pro` ergänzt regionale Akzente und Stereo-Audio und erreicht 101 Zielsprachen, einschließlich Varianten wie `English (UK)`, `Spanish (Mexico)` und `Chinese (Taiwan)`. Es ist ein Cloud-API-Node. Er benötigt ein Comfy-Konto mit Credits, lädt keine Modelldateien herunter und wird pro Sekunde der Ausgabe abgerechnet. Aktuelle Preise finden Sie unter [Partner-Node-Preise](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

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

## Verfügbarer Workflow

### VEED-Synchronisation: Videoübersetzung

Übersetzen Sie einen Clip, den Sie bereits haben. Die Darbietung, die Einstellung und das Timing bleiben wie aufgezeichnet; geändert wird nur die Sprache, in der die sprechende Person zu hören ist. ![Vorschau des VEED-Synchronisation-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_dubbing-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „VEED Dubbing: Video Translation“ suchen

**Eingabematerialien**

## api_veed_dubbing_input_video.mp4

In den `LoadVideo`-Node laden. Eine sprechende Person, die zur Kamera gewandt ist

Der Clip kann bis zu 599 Sekunden lang sein, und die Ausgabe ist so lang wie ihre Audiospur, bei 25 fps.

## Node-Steuerung

Steuerung| Werte| Wirkung  
---|---|---  
`model`| `standard`, `pro`| Die Stufe der Synchronisation. `standard` ist mono mit 85 Zielsprachen; `pro` ergänzt regionale Akzente und Stereo-Audio mit 101  
`video`| Clip| Das zu synchronisierende Material. Bis zu 599 Sekunden, mit sichtbarem Gesicht und Sprache in der Audiospur  
`target_language`| Sprachliste| Die Sprache, in die synchronisiert wird. Die Liste hängt von der Stufe ab, und `pro` enthält die Akzentvarianten  
`source_language`| `auto` oder eine Sprache| Die im Video gesprochene Sprache. `auto` ist der Standardwert  
`seed`| Ganzzahl| Wirkt nur bei „Erneut ausführen“. Die Ergebnisse bleiben nicht deterministisch  
  
## Tipps

  * **Senden Sie Filmmaterial mit einer sichtbaren sprechenden Person.** Die Synchronisation arbeitet mit dem, was sie sehen kann, daher ist eine einzelne Person, die zur Kamera blickt, der zuverlässige Fall. Hinterköpfe, Hände, Produktaufnahmen und Menschenmengen werden nicht synchronisiert.
  * **Prüfen Sie, ob das Audio tatsächlich Sprache enthält.** Erzählungen, Dialoge und Interviews funktionieren alle. Musik, Toneffekte und Stille geben dem Modell nichts zum Übersetzen.
  * **Geben Sie die Ausgangssprache an, wenn`auto` falsch hört.** `auto` bewältigt saubere Aufnahmen, aber ein kurzer Clip oder ein starker Akzent wird genauer synchronisiert, wenn Sie `source_language` selbst festlegen.
  * **Wählen Sie`pro`, wenn der Akzent wichtig ist.** Die Standard-Stufe liefert eine Variante pro Sprache, daher gibt es Anfragen für britisches Englisch oder mexikanisches Spanisch nur bei `pro`.
  * **Kürzen Sie zuerst auf die Längenbegrenzung.** Der Node akzeptiert bis zu 599 Sekunden Video, und die Ausgabe ist so lang wie die Audiospur. Schneiden Sie daher vor dem Lauf und nicht danach.



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Wechseln Sie zur Vorlagenbibliothek und suchen Sie nach `VEED Dubbing`.
  3. Laden Sie einen Talking-Head-Clip in den Node `LoadVideo`.
  4. Wählen Sie die Stufe in `model`, legen Sie `target_language` fest und führen Sie dann den Workflow aus.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/veed/veed-dubbing.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/veed/veed-dubbing)

[Fabric H3](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-h3)[Video-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video)
