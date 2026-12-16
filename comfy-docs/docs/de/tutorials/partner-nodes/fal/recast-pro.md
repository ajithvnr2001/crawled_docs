---
url: https://docs.comfy.org/de/tutorials/partner-nodes/fal/recast-pro/
title: Recast Pro in ComfyUI: Personen in einem Video durch Fotos ersetzen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:31.891550+00:00
---

# Recast Pro in ComfyUI: Personen in einem Video durch Fotos ersetzen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/fal/recast-pro/

## Auf dieser Seite

Nach oben

  * Recast Pro: Charakter ersetzen
  * Wissenswertes
  * Node-Steuerung
  * Loslegen



fal

# Recast Pro in ComfyUI: Personen in einem Video durch Fotos ersetzen

Seite kopierenSeite kopieren

Ersetzen Sie ein bis zwei Personen oder Tiere in einem 5- bis 45-Sekunden-Clip mit Recast Pro in ComfyUI durch Figuren aus Fotos, inklusive Bewegung und Audio.

Seite kopierenSeite kopieren

**Recast Pro** ersetzt eine oder zwei Personen oder Tiere in einem Video durch die aus Ihren Fotos. Der Clip behält seine Bewegung, Kamera, Schnitte und sein Original-Audio. Es ist ein Cloud-API-Node: Er benötigt ein Comfy-Konto mit Credits und lädt keine Modelldateien lokal herunter.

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

## Recast Pro: Charakter ersetzen

Laden Sie einen Clip und ein oder mehrere Fotos, beschreiben Sie den Austausch, und der Node erzeugt ein neues Video mit dem Originalton.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Recast Pro: Character Replacement“ suchen

**Eingabedateien**

## singer_on_stage.mp4

In den Node `LoadVideo` laden. 5 bis 45 Sekunden, mindestens 256 x 256

## singer_recast_reference.png

In den Node `LoadImage` laden. `@Image1` im Prompt

## Wissenswertes

  * **Benennen Sie die Fotos im Prompt** : Verweisen Sie auf jedes Foto in der Reihenfolge der Verbindungen als `@Image1`, `@Image2` usw. Benennen Sie jedes verbundene Foto oder keines; wenn Sie nur einige benennen, wird ein Fehler ausgelöst.
  * **Ein oder zwei Motive** : Der Node ersetzt pro Durchlauf höchstens zwei Personen oder Tiere. Ohne Prompt muss jedes Foto dieselbe Person oder dasselbe Tier zeigen, und das erste Foto ersetzt das Hauptmotiv.
  * **Outfits** : Ist `keep_original_outfit` auf on, bleibt die Garderobe der Quelle erhalten. Ist die Option auf off, kann die neue Person die Kleidung der Quelle dennoch behalten, es sei denn, der Prompt verlangt die Outfits der Fotos, zum Beispiel `including outfits from @Image1`.
  * **Grenzen** : Das Video läuft 5 bis 45 Sekunden bei 256 x 256 oder größer. Referenzfotos benötigen mindestens 256 x 256 und ein Seitenverhältnis von 0,4 bis 2,5. Der Prompt akzeptiert bis zu 20.000 Zeichen.



## Node-Steuerung

Steuerung| Werte| Wirkung  
---|---|---  
`video`| clip| Quellmaterial, 5 bis 45 Sekunden, mindestens 256 x 256  
`reference_images`| 1 bis 10 Fotos| Die neue Person oder das neue Tier, oder die beiden neuen  
`prompt`| Text, optional| Wer zu wem wird. Benennen Sie Fotos als `@Image1` bis `@Image10`  
`keep_original_outfit`| an oder aus, Standard aus| An behält die Garderobe der ersetzten Personen  
`resolution`| `480p`, `720p`, `1080p`| Ausgabauflösung, standardmäßig `720p`. An den Quellclip anpassen  
`seed`| Ganzzahl| Nur Steuerung beim erneuten Ausführen. Ergebnisse bleiben nicht deterministisch  
  
## Loslegen

  1. Aktualisieren Sie ComfyUI auf einen Nightly-Build nach 0.49.1: Der Node Recast Pro ist in 0.49.1 und in früheren Builds nicht enthalten. Stellen Sie auf Desktop den Update-Kanal auf **Latest on GitHub** ein.
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `Recast Pro`.
  3. Laden Sie einen Clip und Ihre Fotos, schreiben Sie den Swap in den Prompt, wählen Sie eine `resolution` aus und klicken Sie dann auf **Queue**.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/fal/recast-pro.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/fal/recast-pro)

[Creatify](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video)[Gemini Omni Flash 1.2](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2)
