---
url: https://docs.comfy.org/de/built-in-nodes/Load3D/
title: 3D & Animation laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:40.770014+00:00
---

# 3D & Animation laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Load3D/

3d

# 3D & Animation laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Load3D-Node ist ein Kern-Node zum Laden und Verarbeiten von 3D-Modell-Dateien.

Seite kopierenSeite kopieren

Der Load3D-Node ist ein Kern-Node zum Laden und Verarbeiten von 3D-Modell-Dateien. Beim Laden des Nodes ruft er automatisch verfügbare 3D-Ressourcen aus `ComfyUI/input/3d/` ab. Sie können außerdem unterstützte 3D-Dateien über die Upload-Funktion zur Vorschau hochladen. **Unterstützte Formate** Derzeit unterstützt dieser Node mehrere 3D-Dateiformate, darunter `.gltf`, `.glb`, `.obj`, `.fbx` und `.stl`. **3D-Node-Einstellungen** Einige zugehörige Einstellungen für 3D-Nodes können im Einstellungsmenü von ComfyUI konfiguriert werden. Weitere Informationen zu den entsprechenden Einstellungen finden Sie in der folgenden Dokumentation: [Einstellungsmenü](https://docs.comfy.org/interface/settings/3d) Neben regulären Node-Ausgaben verfügt Load3D über viele Einstellungen für die 3D-Ansicht im Canvas-Menü.

## Eingaben

Parametername| Beschreibung| Typ| Standard| Bereich  
---|---|---|---|---  
model_file| Pfad zur 3D-Modell-Datei, unterstützt Upload, liest standardmäßig Modelldateien aus `ComfyUI/input/3d/`| Dateiauswahl| -| Unterstützte Formate  
width| Canvas-Renderbreite| INT| 1024| 1-4096  
height| Canvas-Renderhöhe| INT| 1024| 1-4096  
  
## Ausgaben

Parametername| Beschreibung| Datentyp  
---|---|---  
image| Von der Canvas gerendertes Bild| IMAGE  
mask| Maske, die die aktuelle Modellposition enthält| MASK  
mesh_path| Pfad zur Modelldatei| STRING  
normal| Normal Map| IMAGE  
lineart| Line-Art-Bildausgabe; der entsprechende `edge_threshold` kann im Canvas-Modellmenü angepasst werden| IMAGE  
camera_info| Kamerainformationen| LOAD3D_CAMERA  
recording_video| Aufgezeichnetes Video (nur wenn eine Aufzeichnung vorhanden ist)| VIDEO  
  
Vorschau aller Ausgaben: ![Demo der Ansichtsoperationen](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/load3d_outputs.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=9f5a50adc39a7614a8f83ee709f1fbda)

## Beschreibung des Canvas-Bereichs

Der Canvas-Bereich des Load3D-Nodes enthält zahlreiche Ansichtsoperationen, darunter:

  * Vorschauansicht-Einstellungen (Raster, Hintergrundfarbe, Vorschauansicht)
  * Kamerasteuerung: FOV und Kameratyp steuern
  * Globale Beleuchtungsintensität: Beleuchtungsintensität anpassen
  * Videoaufzeichnung: Videos aufzeichnen und exportieren
  * Modellexport: Unterstützt die Formate `GLB`, `OBJ`, `STL`
  * Und mehr

![Benutzeroberfläche des Load 3D Nodes](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/load3d_ui.jpg?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=ee504a68a45a19e68bf27635cf5d1436)

  1. Enthält mehrere Menüs und versteckte Menüs des Load 3D-Nodes
  2. Menü zum `Ändern der Größe des Vorschaufensters` und für die `Canvas-Videoaufzeichnung`
  3. Achse für 3D-Ansichtsoperationen
  4. Vorschauminiatur
  5. Einstellungen für die Vorschaugröße: Skalieren Sie die Anzeige der Vorschauansicht, indem Sie die Abmessungen festlegen und dann die Fenstergröße ändern



### 1\. Ansichtsoperationen

Ihr Browser unterstützt die Videowiedergabe nicht.Ansichtssteuerungsoperationen:

  * Linksklick + Ziehen: Ansicht drehen
  * Rechtsklick + Ziehen: Ansicht verschieben
  * Mausrad scrollen oder Mittelklick + Ziehen: Vergrößern/Verkleinern
  * Koordinatenachse: Ansichten wechseln



### 2\. Funktionen des linken Menüs

![Menü](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=8d906a62632bc4a4eae4e76aada77862) In der Canvas sind einige Einstellungen im Menü ausgeblendet. Klicken Sie auf die Menüschaltfläche, um verschiedene Menüs zu erweitern

  *     1. Szene: Enthält Vorschaufenster-Raster, Hintergrundfarbe und Vorschau-Einstellungen
  *     2. Modell: Modell-Rendering-Modus, Texturmaterialien und Einstellungen für die Aufwärtsrichtung
  *     3. Kamera: Zwischen orthografischer und perspektivischer Ansicht wechseln und die Größe des Perspektivwinkels festlegen
  *     4. Licht: Globale Beleuchtungsintensität der Szene
  *     5. Export: Modell in andere Formate exportieren (GLB, OBJ, STL)



#### Szene

![Szenenmenü](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_scene.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=ecbfa96b458f8a1799d447557a49bd6e) Das Szenenmenü bietet einige grundlegende Funktionen zur Szeneneinstellung

  1. Raster ein-/ausblenden
  2. Hintergrundfarbe festlegen
  3. Klicken, um ein Hintergrundbild hochzuladen
  4. Vorschau ausblenden



#### Modell

![Modellmenü](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_model.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=755a3f4e1aec5042b9893b37c6d987e8) Das Modellmenü bietet einige modellbezogene Funktionen

  1. **Aufwärtsrichtung** : Bestimmt, welche Achse die Aufwärtsrichtung für das Modell ist
  2. **Materialmodus** : Wechselt die Modell-Rendering-Modi – Original, Normal, Wireframe, Lineart



#### Kamera

![Kameramenü](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_camera.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=575bff41361272230d0928595da65d16) Dieses Menü ermöglicht das Umschalten zwischen orthografischer und perspektivischer Ansicht sowie Einstellungen für die Größe des Perspektivwinkels

  1. **Kamera** : Schnell zwischen orthografischer und perspektivischer Ansicht wechseln
  2. **FOV** : FOV-Winkel anpassen



#### Licht

![Lichtmenü](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_light.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=d242f04c2061d2458ffc8a5906d7747b) Über dieses Menü können Sie die globale Beleuchtungsintensität der Szene schnell anpassen

#### Export

![Exportmenü](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_export.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=a6df9da61ff0168f4d403ff20f087c7e) Dieses Menü bietet die Möglichkeit, Modellformate schnell zu konvertieren und zu exportieren

### 3\. Funktionen des rechten Menüs

Ihr Browser unterstützt die Videowiedergabe nicht.Das rechte Menü hat zwei Hauptfunktionen:

  1. **Ansichtsverhältnis zurücksetzen** : Nach Klicken der Schaltfläche passt die Ansicht das Rendering-Bereichsverhältnis der Canvas gemäß der festgelegten Breite und Höhe an
  2. **Videoaufzeichnung** : Ermöglicht das Aufzeichnen aktueller 3D-Ansichtsoperationen als Video, erlaubt den Import und kann als `recording_video` an nachfolgende Nodes ausgegeben werden



> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Load3D/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Load3D.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Load3D)

[3D-Komponenten abrufen](https://docs.comfy.org/de/built-in-nodes/Get3DComponents)[3D laden (Erweitert)](https://docs.comfy.org/de/built-in-nodes/Load3DAdvanced)
