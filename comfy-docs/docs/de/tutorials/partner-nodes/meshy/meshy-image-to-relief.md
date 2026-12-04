---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-image-to-relief/
title: Meshy Image to Relief in ComfyUI: Vom Foto zum gefr\u00e4sten 3D-Modell - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.854693+00:00
---

# Meshy Image to Relief in ComfyUI: Vom Foto zum gefrästen 3D-Modell - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-image-to-relief/

## Auf dieser Seite

Nach oben

  * Image-to-Relief-Workflow
  * Das Motiv einrichten
  * Ausgaben
  * Grenzen



Meshy

# Meshy Image to Relief in ComfyUI: Vom Foto zum gefrästen 3D-Modell

Seite kopierenSeite kopieren

Erzeugen Sie aus einem Foto ein Basrelief-Mesh und eine 16-Bit-Tiefenkarte mit Meshy Image to Relief in ComfyUI für 3D-Druck, Lasergravur und CNC-Fräsen.

Seite kopierenSeite kopieren

Der Partner-Node Meshy Image to Relief verwandelt ein frontales Foto in ein Basrelief-Mesh und eine 16-Bit-Tiefenkarte. Die Reliefhöhe folgt der Helligkeit des Fotos, sodass dunkle Motive auf hellem Hintergrund erhaben herauskommen. Damit ist er ein Werkzeug für 3D-Druck, Lasergravur und CNC-Fräsen und nicht dazu gedacht, ein Objekt rundum zu modellieren.

## Image-to-Relief-Workflow

![Meshy Image to Relief Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_image_to_relief-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Meshy: Image to Relief“ suchen

## Beispiel-Eingabebild herunterladen

Holen Sie sich das Beispielmotiv für diesen Workflow.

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

## Das Motiv einrichten

  1. Laden Sie ein frontales Bild. Setzen Sie ein dunkles Motiv auf einen hellen Hintergrund und legen Sie Transparenz zuerst auf Weiß flach
  2. Wählen Sie `relief_type`: `low` fräst 3 mm für Lasergravur, CNC und Plaketten, `high` fräst 6 mm für 3D-gedruckte Teile
  3. Legen Sie `size_mm` für die längere Seite des Fotos auf dem Modell fest (20 bis 250 mm) und wählen Sie `emboss` oder `engrave`
  4. Wählen Sie eine `base`: `plate` fügt eine Trägerplatte mit `base_thickness_mm` hinzu, `none` schneidet den Hintergrund weg
  5. Setzen Sie `bend` auf `off`, `convex` oder `concave`, um das Relief um einen Zylinder zu wickeln
  6. Verbinden Sie die benötigten Ausgänge und klicken Sie dann auf **Run**



## Ausgaben

Verbinden Sie nur, was Sie brauchen. Meshy erzeugt und lädt die Formate herunter, die mit den Ausgängen verbunden sind: GLB, STL, OBJ, FBX, USDZ, 3MF, die Tiefenkarte oder ein Vorschau-Rendering.

  * Die Tiefenkarte ist 16-Bit. Speichern Sie sie mit **Save Image (Advanced)** als 16-Bit-PNG für eine Höhenkarte für Laser oder CNC
  * `mesh_resolution` reicht von 512 bis 2048 und legt die Mesh-Dichte fest. Bei 1024 ist das GLB etwa 50 MB groß, und eine Biegung verdoppelt das in etwa
  * `color_mapping` färbt GLB, OBJ, FBX und USDZ anhand des Fotos ein. STL und 3MF bleiben weiß



## Grenzen

  * Die Höhe ergibt sich aus der Helligkeit: ein unruhiger oder dunkler Hintergrund flacht das Relief ab
  * Ein Motiv pro Aufruf, nur als Frontansicht. Um ein Objekt rundum zu modellieren, nutzen Sie stattdessen [Meshy 7](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7) Image to 3D
  * Der Seed entscheidet nur, ob der Node erneut ausgeführt wird. Ergebnisse sind nicht reproduzierbar



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-image-to-relief.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-image-to-relief)

[Hy3D 3.0](https://docs.comfy.org/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[T2.5: Smarte Topologie](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-t2-5)
