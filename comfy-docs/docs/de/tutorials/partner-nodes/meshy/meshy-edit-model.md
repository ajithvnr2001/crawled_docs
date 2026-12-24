---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-edit-model/
title: Meshy Edit Model: 3D-Mesh aus einem Satz und 5 Referenzansichten in ComfyUI umformen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.783868+00:00
---

# Meshy Edit Model: 3D-Mesh aus einem Satz und 5 Referenzansichten in ComfyUI umformen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-edit-model/

## Auf dieser Seite

Nach oben

  * Wofür Meshy Edit Model geeignet ist
  * Meshy Edit Model-Workflow
  * Wissenswertes



Meshy

# Meshy Edit Model: 3D-Mesh aus einem Satz und 5 Referenzansichten in ComfyUI umformen

Seite kopierenSeite kopieren

Meshy: Edit Model formt ein 3D-Mesh in ComfyUI um: wasserdichtes GLB ohne Textur oder Meshy-Task-ID, Änderung in einem Satz, bis zu fünf Referenzansichten.

Seite kopierenSeite kopieren

Meshy: Edit Model ändert die Form eines Modells, das Sie bereits haben. Es nimmt eine untexturierte, wasserdichte GLB oder die Task-ID eines untexturierten Meshy-Modells, bis zu fünf Referenzansichten und einen Satz, der die Änderung beschreibt, entgegen und gibt dann eine neue untexturierte High-Poly-GLB zurück. Es bearbeitet nur die Geometrie, sodass Farbe und Materialien `Meshy: Texture Model` überlassen bleiben.

## Wofür Meshy Edit Model geeignet ist

  * **Formänderungen aus einem Satz** : Teile hinzufügen, entfernen, vergrößern oder umformen, etwa Flügel auf dem Rücken eines Roboters. Das gesamte Modell kann sich verschieben, daher hält eine eng gefasste, konkrete Anfrage den Rest näher am Original
  * **Referenzansichten** : Bis zu fünf Bilder zeigen, wie die Änderung aussehen soll, zum Beispiel eine Rückansicht der gewünschten Flügel
  * **Zwei Möglichkeiten, auf das Modell zu verweisen** : die Task-ID eines untexturierten Meshy-Modells oder ein GLB, das Sie selbst laden
  * **Farbe in einem weiteren Schritt** : Die Ausgabe `meshy_task_id` des Nodes wird unverändert an `Meshy: Texture Model` weitergegeben, und die Texturierung akzeptiert das untexturierte Ergebnis so, wie es ist
  * **Wiederverwendbare Task-ID** : Die Bearbeitung liefert eine eigene Task-ID zurück, sodass eine spätere Bearbeitung auf dieser aufbauen kann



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

## Meshy Edit Model-Workflow

Die Vorlage bearbeitet einen untexturierten Roboter. Sie lädt die GLB-Datei des Roboters, stellt eine Rückansicht-Referenz der hinzuzufügenden Flügel bereit und fordert gepfeilte Flügel sowie ein kompaktes Jetpack an, während Helm, Torso und Gliedmaßen unverändert bleiben. Das bearbeitete Modell wird als neue GLB-Datei gespeichert. ![Meshy Edit Model-Workflow: die untexturierte Roboterfigur, die die Vorlage bearbeitet](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_edit_model-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Meshy: Edit Model“ suchen

**Eingabedateien**

## meshy_orbit_robot.glb

In den Node `Load 3D (Advanced)` laden. Der untexturierte Roboter, der bearbeitet werden soll

## meshy_wing_reference.png

In den Node `Load Image` laden. Die Rückansicht mit den hinzuzufügenden Flügeln

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Beim Importieren der heruntergeladenen JSON-Datei ist das nicht der Fall. Laden Sie die Dateien daher herunter und wählen Sie jede in ihrem jeweiligen Lade-Node aus.

## Wissenswertes

  * **Nur ein Eingang gleichzeitig** : Verbinden Sie genau einen von `model_3d` und `meshy_task_id`
  * **Nur untexturiert und wasserdicht** : Meshy lehnt texturierte Dateien und Dateien mit Löchern ab. Ergebnisse aus Smart Topology und Low-Poly-Modelle werden ebenfalls abgelehnt
  * **Referenzen sind optional** : Verbinden Sie insgesamt bis zu fünf Bilder. Für eine reine Textbearbeitung trennen Sie den Bildeingang und beschreiben die Änderung im Prompt
  * **Prompt-Länge** : ein Satz, höchstens 600 Zeichen
  * **Ergebnisgröße** : Die zurückgegebene GLB ist untexturiert und hochpolygonig, wodurch sie das Limit für das Rigging überschreitet. `Meshy: Rig Model` lehnt sie ab; führen Sie daher zuerst ein Remesh durch, wenn Sie ein Rig benötigen
  * **Abrechnung** : Bearbeitung und Texturierung sind getrennte Läufe und werden separat abgerechnet
  * **Seed** : wird nicht an Meshy gesendet. Ändern Sie ihn, um die Bearbeitung mit denselben Eingaben erneut auszuführen
  * **Version** : Der Workflow erfordert ComfyUI 0.49.0 oder später

Um die bearbeitete Figur stattdessen zu animieren, lesen Sie [Meshy: Video to Motion](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-video-to-motion). Für die Generierungs-Nodes und die übrigen Meshy-Optionen lesen Sie [Meshy 7.5](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7-5).

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-edit-model.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-edit-model)

[Video to Motion](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-video-to-motion)[Meshy 7.5](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7-5)
