---
url: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-h3/
title: VEED Fabric H3 in ComfyUI: Sprechendes Foto aus einem Standbild - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.001293+00:00
---

# VEED Fabric H3 in ComfyUI: Sprechendes Foto aus einem Standbild - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-h3/

## Auf dieser Seite

Nach oben

  * Fabric H3: Talking Photo
  * Was Sie wissen sollten
  * Node-Steuerung
  * Tipps
  * Loslegen



VEED

# VEED Fabric H3 in ComfyUI: Sprechendes Foto aus einem Standbild

Seite kopierenSeite kopieren

Ein Porträt mit dem Partner-Node VEED Fabric H3 animieren: 1 bis 14 Sekunden lip-synchrones Video aus Foto und Sprachspur, 768p bis 2K.

Seite kopierenSeite kopieren

VEED Fabric H3 verwandelt ein Standbild und eine Sprachspur in ein sprechendes Video mit Lippensynchronisation. Es behält den Gesichtsausdruck und den Bildausschnitt des Fotos bei und folgt mit dem Mund dem Audio, sodass ein Porträt, das nie gefilmt wurde, einen Satz sprechen kann. Es ist ein Cloud-API-Node: Es benötigt ein Comfy-Konto mit Credits und lädt keine Modelldateien lokal herunter.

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

## Fabric H3: Talking Photo

Die Vorlage animiert ein frontales Porträt mit einer kurzen Erzählstimme und schreibt das Ergebnis direkt in eine Videodatei. ![Workflow-Vorschau von VEED Fabric H3: Talking Photo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_h3-1.webp)

## Download Workflow

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach “VEED Fabric H3: Talking Photo”

**Eingabematerialien**

## woman_with_hawk_portrait.png

In den Node `LoadImage` laden. Ein klar sichtbares Gesicht

## hawk_portrait_narration.mp3

In den Node `LoadAudio` laden. Bestimmt die Lippenbewegung und die Länge des Clips

## Was Sie wissen sollten

  * **Den Auftritt steuern, nicht die Worte** : Der optionale `prompt` steuert Gesten, den Umgang mit Objekten, Emotionen und eine Kamerabewegung, zum Beispiel `Lifts the mug, takes a sip, then keeps talking. Static camera.` Das Audio enthält den Dialog, schreiben Sie ihn daher nicht in den Prompt. Lassen Sie den Prompt leer, damit allein das Audio die Aufnahme bestimmt.
  * **Die Länge richtet sich nach dem Audio** : Die Sprachaufnahme dauert 1 bis 14 Sekunden, und das Video ist genau so lang. Teilen Sie längere Erzählpassagen in Clips auf oder verwenden Sie [Fabric 1.0](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video) für eine Aufnahme von bis zu 300 Sekunden.
  * **Auflösung** : `resolution` legt die kurze Seite der Ausgabe fest: `768p`, `1080p` oder `2k`. Das Modell rendert mit 768p, und die beiden höheren Optionen werden von dort hochskaliert. Der Node wird pro Sekunde abgerechnet, daher steigt der Preis mit der Auflösung.
  * **Ein Gesicht pro Ausführung** : Verwenden Sie ein Porträt in Frontalansicht mit unverdecktem Mund. Das Video behält das Seitenverhältnis des Bildes bei, mindestens 128 px auf der kürzeren Seite und nicht breiter als 4:1.
  * **Seed** : entscheidet nur darüber, ob der Node erneut ausgeführt wird. Die Ergebnisse bleiben nicht deterministisch, daher ergibt derselbe Seed eine neue Aufnahme, keine Kopie.



## Node-Steuerung

Steuerelement| Werte| Wirkung  
---|---|---  
`image`| image| Das Gesicht, das spricht. Mindestens 128 px an der kürzeren Seite, Seitenverhältnis innerhalb von 4:1  
`audio`| track| Die Sprache, zu der synchronisiert wird, 1 bis 14 Sekunden. Legt die Länge des Clips fest  
`prompt`| text, optional| Gesten, Objekte, Emotion und eine Kamerabewegung. Nicht die gesprochenen Worte  
`resolution`| `768p`, `1080p`, `2k`| Kurze Seite der Ausgabe. 1080p und 2k werden aus dem 768p-Rendering hochskaliert  
`seed`| integer| Nur zur Steuerung von „Erneut ausführen“  
  
## Tipps

  * **Senden Sie ein sauberes Porträt in Frontalansicht.** Ein freier Mund und gleichmäßiges Licht sind die Grundlage für einen stabilen Lip-Sync; Profile und überfüllte Bildausschnitte verlieren Details.
  * **Behalten Sie den Prompt bei ein bis zwei Aktionen.** Das Audio gibt das Timing vor, daher gerät eine lange Beschreibung der Bewegung mit der Sprache aus dem Takt.
  * **Schneiden Sie das Audio vor dem Lauf zu.** Der Clip ist genau so lang wie die Sprache, und innerhalb des Nodes gibt es danach keine Kürzungsmöglichkeit.
  * **Geben Sie generierte Sprache direkt ein.** Verbinden Sie einen Text-to-Speech-Node mit `audio`, und das Porträt folgt ihr ohne Exportieren.



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `VEED Fabric H3`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/veed/veed-fabric-h3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/veed/veed-fabric-h3)

[Astra 2](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/astra-2)[Synchronisation](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-dubbing)
