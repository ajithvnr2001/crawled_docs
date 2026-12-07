---
url: https://docs.comfy.org/de/built-in-nodes/Preview3D/
title: 3D & Animation Vorschau (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:58.951982+00:00
---

# 3D & Animation Vorschau (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Preview3D/

3d

# 3D & Animation Vorschau (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Preview3D-Node dient hauptsächlich zur Vorschau von 3D-Modellausgaben.

Seite kopierenSeite kopieren

Der Preview3D-Node dient hauptsächlich zur Vorschau von 3D-Modellausgaben. Dieser Node nimmt zwei Eingaben entgegen: eine ist die `camera_info` vom Load3D-Node, die andere ist der Pfad zur 3D-Modelldatei. Der Pfad zur Modelldatei muss sich im Ordner `ComfyUI/output` befinden. **Unterstützte Formate** Derzeit unterstützt dieser Node mehrere 3D-Dateiformate, darunter `.gltf`, `.glb`, `.obj`, `.fbx` und `.stl`. **3D-Node-Einstellungen** Einige zugehörige Einstellungen für 3D-Nodes können im Einstellungsmenü von ComfyUI konfiguriert werden. Entsprechende Einstellungen finden Sie in der folgenden Dokumentation: [Einstellungsmenü](https://docs.comfy.org/interface/settings/3d)

## Eingaben

Parametername| Beschreibung| Typ  
---|---|---  
camera_info| Kamerainformationen| LOAD3D_CAMERA  
model_file| Pfad der Modelldatei unter `ComfyUI/output/`| LOAD3D_CAMERA  
  
## Beschreibung des Canvas-Bereichs

Derzeit verwenden die 3D-bezogenen Nodes im ComfyUI-Frontend dieselbe Canvas-Komponente, daher sind ihre grundlegenden Bedienvorgänge größtenteils identisch, abgesehen von einigen funktionalen Unterschieden.

> Der folgende Inhalt und die folgende Oberfläche basieren hauptsächlich auf dem Load3D-Node. Bitte beachten Sie die tatsächliche Node-Oberfläche für spezifische Funktionen.

Der Canvas-Bereich umfasst verschiedene Ansichtsoperationen, wie z. B.:

  * Einstellungen der Vorschauansicht (Raster, Hintergrundfarbe, Vorschauansicht)
  * Kamerasteuerung: FOV, Kameratyp
  * Globale Beleuchtungsintensität: Beleuchtung anpassen
  * Modell-Export: unterstützt die Formate `GLB`, `OBJ`, `STL`
  * usw.

![Benutzeroberfläche des Load 3D-Nodes](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Preview3D/preview3d_canvas.jpg?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=7c4d516fa7630be4da39092454aac14f)

  1. Enthält mehrere Menüs und versteckte Menüs des Load 3D-Nodes
  2. Bedienachse der 3D-Ansicht



### 1\. Ansichtsoperationen

Ihr Browser unterstützt die Videowiedergabe nicht.Bedienung der Ansicht:

  * Linksklick + Ziehen: Ansicht drehen
  * Rechtsklick + Ziehen: Ansicht verschieben
  * Mausrad scrollen oder Mittelklick + Ziehen: Hinein-/Herauszoomen
  * Koordinatenachse: Ansichten wechseln



### 2\. Funktionen des linken Menüs

![Menü](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu.webp) Im Vorschaubereich sind einige Bedienmenüs für die Ansicht im Menü verborgen. Klicken Sie auf die Menüschaltfläche, um verschiedene Menüs zu erweitern.

  *     1. Szene: Enthält Raster des Vorschaufensters, Hintergrundfarbe, Miniaturansicht-Einstellungen
  *     2. Modell: Modell-Renderingmodus, Texturmaterial, Einstellungen für die Aufwärtsrichtung
  *     3. Kamera: Zwischen orthografischer und perspektivischer Ansicht wechseln, Perspektivwinkel festlegen
  *     4. Licht: Globale Beleuchtungsintensität der Szene
  *     5. Export: Modell in andere Formate exportieren (GLB, OBJ, STL)



#### Szene

![Szenenmenü](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_scene.webp) Das Szenenmenü bietet einige grundlegende Funktionen zur Szeneneinstellung:

  1. Raster ein-/ausblenden
  2. Hintergrundfarbe festlegen
  3. Klicken, um ein Hintergrundbild hochzuladen
  4. Vorschauminiatur ausblenden



#### Modell

![Menü_Modell](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_model.webp) Das Modellmenü bietet einige modellbezogene Funktionen:

  1. **Aufwärtsrichtung** : Festlegen, welche Achse die Aufwärtsrichtung des Modells ist
  2. **Materialmodus** : Modell-Renderingmodi umschalten – Original, Normal, Wireframe, Lineart



#### Kamera

![Menü_Kamera](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_camera.webp) Dieses Menü bietet das Umschalten zwischen orthografischer und perspektivischer Ansicht sowie Einstellungen für die Perspektivwinkelgröße:

  1. **Kamera** : Schnell zwischen orthografischer und perspektivischer Ansicht wechseln
  2. **FOV** : FOV-Winkel anpassen



#### Licht

![Menü_Licht](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_light.webp) Über dieses Menü können Sie die globale Beleuchtungsintensität der Szene schnell anpassen.

#### Export

![Menü_Export](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_export.webp) Dieses Menü bietet die Möglichkeit, Modellformate schnell zu konvertieren und zu exportieren.

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Preview3D/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Preview3D.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Preview3D)

[3D-Datei erstellen (aus Mesh)](https://docs.comfy.org/de/built-in-nodes/MeshToFile3D)[3D-Vorschau (Erweitert)](https://docs.comfy.org/de/built-in-nodes/Preview3DAdvanced)
