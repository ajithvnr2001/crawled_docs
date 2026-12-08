---
url: https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-shot-edit/
title: LTX Video Shot Edit in ComfyUI: Einen Shot aus bemalten Frames bearbeiten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:03.190239+00:00
---

# LTX Video Shot Edit in ComfyUI: Einen Shot aus bemalten Frames bearbeiten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-shot-edit/

## Auf dieser Seite

Nach oben

  * Workflow „Shot Edit“
  * Wissenswertes
  * Loslegen



Lightricks

# LTX Video Shot Edit in ComfyUI: Einen Shot aus bemalten Frames bearbeiten

Seite kopierenSeite kopieren

Bearbeiten Sie einen fertigen Clip mit dem LTX Video Shot Edit Partner-Node: ein oder zwei Frames bemalen, LTX überträgt es auf den ganzen Shot.

Seite kopierenSeite kopieren

**LTX Video Shot Edit** nimmt einen fertigen Clip sowie ein oder mehrere bearbeitete Standbilder entgegen und überträgt die in diesen Standbildern gezeigte Änderung auf die gesamte Aufnahme: Umfärben, Entfernen, Ersetzen, Hinzufügen, neu ausleuchten oder neu gestalten. Das Ergebnis behält die Größe der Quelle, die Bildrate, die Frame-Anzahl und das Audio bei, sodass es sich direkt wieder in Ihre Timeline einfügt. Dies ist ein Cloud-API-Node von Lightricks. Er benötigt ein Comfy-Konto mit Credits und lädt kein Modell herunter. Die Preise pro Sekunde finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

## Workflow „Shot Edit“

Die Vorlage lädt einen fertigen Clip, entnimmt ihm ein Einzelbild, schickt dieses Bild zum Neuzeichnen an einen Image-Node und gibt das bearbeitete Bild anschließend unter derselben Framenummer an LTX Video Shot Edit zurück. ![LTX Video Shot Edit workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_shot_edit-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach “Shot Edit: LTX VFX”

Beispielausgabe der Vorlage: Die Maskierung im Beispielclip wird in jedem Frame entfernt. **Eingabematerial**

## masked_woman_desert_golden_hour.mp4

In den Node `Load Video` laden. Die Aufnahme, die die Vorlage bearbeitet

## Wissenswertes

  * **Standbilder** : 1 bis 10. Ein Standbild auf Frame 0 deckt eine durchgehende Aufnahme ab; fügen Sie direkt nach jedem Schnitt eines hinzu sowie eines, wenn eine Schwenkbewegung neuen Inhalt zeigt oder sich die Größe des Motivs ändert.
  * **Framenummern** zählen ab 0 und entsprechen `batch_index` aus dem Node zur Frame-Extraktion, sodass ein Standbild und sein Frame immer übereinstimmen.
  * **Bearbeitungsstärke** : 0.5 bis 1.5, Standard 1.0. Unter etwa 0.85 verblasst die Bearbeitung zurück zur Quelle; verwenden Sie 1.3 bis 1.4, um ein Objekt zu entfernen oder die Garderobe zu ändern.
  * **Prompt** : Erforderlich, bis zu 5,000 Zeichen. Beschreiben Sie das Ergebnis in einem kurzen Satz, etwa `The jacket is bright green.` Lange Anweisungen der Art „alles andere beibehalten“ ziehen die Bearbeitung zurück zur Quelle.
  * **Grenzen der Quelle** : 20 bis 30 fps, bis zu 241 Frames, maximal 1920x1080 in beiden Ausrichtungen. Ein Standbild, dessen Seitenverhältnis vom Clip abweicht, wird auf die Framegröße des Clips skaliert.



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Öffnen Sie die Vorlagenbibliothek, suchen Sie nach `Shot Edit: LTX VFX` und öffnen Sie den Workflow.
  3. Legen Sie den Zeitstempel des Frames fest, den Sie ändern möchten, führen Sie für diesen Frame ein Repaint durch und führen Sie anschließend den gesamten Workflow aus.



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

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/lightricks/ltx-shot-edit.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/lightricks/ltx-shot-edit)

[Kling Motion Control](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-motion-control)[Ltx 2 5](https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-2-5)
