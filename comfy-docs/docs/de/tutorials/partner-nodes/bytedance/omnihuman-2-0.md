---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/omnihuman-2-0/
title: ByteDance OmniHuman 2.0: Talking Avatar in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.093797+00:00
---

# ByteDance OmniHuman 2.0: Talking Avatar in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/omnihuman-2-0/

## Auf dieser Seite

Nach oben

  * OmniHuman 2.0: Talking Avatar
  * Wissenswertes



ByteDance

# ByteDance OmniHuman 2.0: Talking Avatar in ComfyUI

Seite kopierenSeite kopieren

Ein Porträt plus eine Audiospur werden mit dem ByteDance OmniHuman 2.0 Partner-Node in ComfyUI zum lippensynchronen sprechenden oder singenden Video.

Seite kopierenSeite kopieren

ByteDance OmniHuman 2.0 animiert ein Standporträt anhand einer Sprach- oder Gesangsaufnahme. Der Node liefert ein Video von der Länge des Audios, mit Lippensynchronität, Lidschlägen und Kopfbewegungen, die aus dem Bild generiert werden.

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

## OmniHuman 2.0: Talking Avatar

Ein Porträt plus eine Audiospur ergeben ein Video dieser Person, die spricht oder singt. Der Clip behält den Bildausschnitt des Porträts, und ein kurzer Prompt kann Gestik, Emotion und Kamera steuern. Befinden sich mehrere Personen im Bild, benennen Sie, wer spricht, zum Beispiel „Only the woman on the right is speaking.“ Eine Dialogspur mit zwei Stimmen wird automatisch auf zwei im Bild sichtbare Personen aufgeteilt. ![ByteDance OmniHuman 2.0: Talking Avatar, Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_omnihuman_2_0-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach “ByteDance OmniHuman 2.0: Talking Avatar”

Beispielausgabe aus der Vorlage: ein Porträt, das einen kurzen Textabschnitt vorträgt. **Eingabematerialien**

## curly_hair_portrait.png

In den Node `LoadImage` laden. Ein Porträt in Frontalansicht

## window_notes_narration.mp3

In den Node `LoadAudio` laden. Die Sprache oder der Gesang, die den Mund bewegen

## Wissenswertes

  * **Bildgrenzen** : mindestens 300 px pro Seite, Seitenverhältnis zwischen 1:2.5 und 2.5:1.
  * **Audiogrenzen** : 4 bis 300 Sekunden. Das Video ist so lang wie das Audio, aufgerundet auf ganze Sekunden.
  * **Seed** : steuert nur, ob der Node erneut ausgeführt wird. Die Ergebnisse bleiben nicht deterministisch, daher liefert derselbe Seed nicht dasselbe Video.
  * **Prompt-Guidance** : Halten Sie den Prompt kurz und schreiben Sie nicht die gesprochenen Worte hinein, da das Audio sie trägt. Befinden sich mehrere Personen im Bild, benennen Sie, wer spricht.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/omnihuman-2-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/omnihuman-2-0)

[Flux Video Upscale](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-video-upscale)[Seedance 2 5](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5)
