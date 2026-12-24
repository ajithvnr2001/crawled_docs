---
url: https://docs.comfy.org/de/tutorials/partner-nodes/rodin/rigging/
title: Rodin 3D Rigging: 3D-Charakter automatisch riggen und 220 Stock-Animationen in ComfyUI abspielen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.084073+00:00
---

# Rodin 3D Rigging: 3D-Charakter automatisch riggen und 220 Stock-Animationen in ComfyUI abspielen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/rodin/rigging/

## Auf dieser Seite

Nach oben

  * Wofür Rodin 3D Rigging geeignet ist
  * Rodin 3D Rigging-Workflow
  * Wissenswertes



Rodin

# Rodin 3D Rigging: 3D-Charakter automatisch riggen und 220 Stock-Animationen in ComfyUI abspielen

Seite kopierenSeite kopieren

Skelett, Skin-Weights und Stock-Animation für 3D-Charaktere in ComfyUI: Partner-Node Rodin 3D Rigging von einer Rodin Gen-2.5 Task-ID oder eigenem Modell.

Seite kopierenSeite kopieren

Rodin 3D Rigging versieht eine 3D-Figur oder Kreatur mit einem Skelett und Skin-Weights und kann eine vorgefertigte Animation darauf abspielen. Es akzeptiert entweder die Task-ID eines Rodin Gen-2.5-Laufs oder eine von Ihnen bereitgestellte 3D-Datei und gibt eine geriggte GLB- oder FBX-Datei zurück. Nichts wird mit Keyframes versehen: Wählen Sie das Rig und, wenn Sie Bewegung wünschen, die Animation.

## Wofür Rodin 3D Rigging geeignet ist

  * **Rig aus einer Aufgabe oder Datei** : Verknüpfen Sie den `rodin_task_id` eines Rodin Gen-2.5 Nodes, oder stellen Sie einen GLB-, FBX-, OBJ-, STL- oder USDZ-Charakter bereit, der aufrecht steht und nach vorne blickt
  * **Sechs Skelett-Presets** : `auto` wählt die passendste Variante, und mit `human`, `quadruped`, `bird`, `dragon` und `kaiju` wählen Sie das Rig selbst
  * **Fertige Animationen** : 220 menschliche Clips, 187 für Vierbeiner und 7 für Vögel. `none` liefert ein Rig ohne Bewegung
  * **Loops an Ort und Stelle** : `in_place` hält einen Gang oder Lauf auf der Stelle, anstatt vorwärts zu wandern
  * **Engine-Exporte** : GLB oder FBX für jedes Skelett, plus FBX-Exporte für Unreal Engine 5, Unity und ActorCore-Skelette
  * **Zwei Skinning-Methoden** : `core` standardmäßig, mit `shell` für den Fall, dass Teile der Oberfläche gedehnt werden oder reißen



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

## Rodin 3D Rigging-Workflow

Von einem Foto zum animierten Charakter. Rodin Gen-2.5 erstellt das Modell aus einem Ganzkörperbild und speichert es als `api_rodin3d_rigging_base`. Anschließend fügt der Rigging-Node ein humanoides Skelett, Skin-Weights und einen Gehzyklus hinzu und speichert eine zweite GLB-Datei. Beide API-Aufrufe sind kostenpflichtig. ![Rodin 3D Rigging-Workflow: eine Ganzkörperfigur in einem Rennanzug, aus einem einzigen Foto erstellt und als Mensch geriggt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_rigging-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Rodin 3D: Rigging“ suchen

**Eingabematerial**

## racer.png

In den Node `Load Image` laden. Ein Ganzkörperbild einer aufrecht stehenden Figur, die zur Kamera blickt

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird das Bild für Sie geladen. Beim Importieren der heruntergeladenen JSON-Datei ist das nicht der Fall. Laden Sie daher `racer.png` herunter und wählen Sie es im Node `Load Image` aus.

## Wissenswertes

  * **Genau eine Quelle** : Verknüpfen Sie entweder `rodin_task_id` oder `model_3d`. Der Node lehnt beides gleichzeitig ab und auch den Fall, dass keines von beiden angegeben ist
  * **Wo die Animation zu finden ist** : `animation` erscheint, sobald ein Skelett anders als `auto` gewählt wurde. Die Vorlage wählt `human` mit `walking (human_000089)` und deaktiviertem `in_place`
  * **Engine-Skelette** : `fbx (Unreal Engine 5)`, `fbx (Unity)` und `fbx (ActorCore)` benötigen `rodin_task_id` von einem Gen-2.5-Modell. Modelle, die im Fast-Modus erstellt oder bei denen `polygon_count` auf `2K-Triangle` oder `20K-Triangle` gesetzt wurde, werden nicht unterstützt
  * **FBX aus einer Datei** : Bei `model_3d` zerstört FBX die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps. Verwenden Sie `glb` oder verknüpfen Sie eine Task-ID anstelle einer Datei
  * **Ausrichtung** : Ein von Ihnen bereitgestellter Charakter muss eine einzelne aufrechte Figur sein, die nach vorn blickt: `+Y` nach oben mit `+Z` nach vorn oder `+Z` nach oben und `-Y` nach vorn für STL
  * **Ein geriggtes GLB wiederverwenden** : Trennen Sie die Verbindung zu `rodin_task_id`, laden Sie die Datei in `Load 3D` und verbinden Sie sie mit `model_3d`, führen Sie dann nur das Speichern des geriggten Modells aus
  * **Seed** : wird nicht an Rodin gesendet. Ändern Sie ihn, um den Node mit denselben Eingängen erneut auszuführen
  * **Version** : Der Workflow benötigt ComfyUI 0.49.3 oder neuer

Wenn Sie ein Modell zuerst als Low-Poly-Mesh neu aufbauen möchten, lesen Sie [Rodin 3D Smart Low-Poly](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/polygen). Für die Generierungs-Nodes, die einen Charakter von Grund auf erstellen, lesen Sie [Rodin-Modellgenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/model-generation).

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/rodin/rigging.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/rodin/rigging)

[Smart Low-Poly](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/polygen)[Modellgenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/model-generation)
