---
url: https://docs.comfy.org/de/built-in-nodes/Get3DComponents/
title: 3D-Komponenten abrufen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:22.741047+00:00
---

# 3D-Komponenten abrufen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Get3DComponents/

3d

# 3D-Komponenten abrufen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Get3DComponents parst eine 3D-Modelldatei (GLB, GLTF, OBJ oder STL) in ein editierbares Mesh, das von Mesh-Verarbeitungs-Nodes wie Decimate, Remesh

Seite kopierenSeite kopieren

Get3DComponents parst eine 3D-Modelldatei (GLB, GLTF, OBJ oder STL) in ein editierbares Mesh, das von Mesh-Verarbeitungs-Nodes wie Decimate, Remesh, UV Unwrap und Bake verwendet werden kann. Alle Szenen-Nodes und Primitive werden unter Anwendung ihrer Transformationen zu einem einzigen Mesh zusammengeführt; Texturen und Materialeinstellungen stammen vom ersten Material. Es ist das Gegenstück zum Node MeshToFile3D.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_3d`| 3D-Modelldatei von Load 3D oder einem anderen 3D-Node. FBX/USDZ werden nicht unterstützt – zuerst in GLB konvertieren.| File3DGLB  
File3DGLTF  
File3DOBJ  
File3DSTL  
File3DAny| Ja| GLB  
GLTF  
OBJ  
STL  
  
Hinweis: FBX- und USDZ-Dateien werden nicht unterstützt und verursachen einen Fehler; konvertieren Sie sie zuerst in GLB oder GLTF. Wenn das Dateiformat nicht als GLB, GLTF, OBJ oder STL erkannt werden kann, löst der Node einen Fehler aus und listet die unterstützten Formate auf. Wenn die glTF-Szene keine Dreiecksgeometrie enthält oder die Datei Flächenindizes enthält, die außerhalb der Vertexliste liegen (ein Hinweis auf eine beschädigte Datei), löst der Node einen Fehler aus. Wenn die 3D-Datei mehrere Materialien enthält, werden nur die Texturen und Materialfaktoren des ersten Materials beibehalten (eine Warnung wird protokolliert). Alle Szenenprimitive werden unter Anwendung ihrer Transformationen zu einem einzigen Mesh zusammengeführt. Dieser Node ist experimentell.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`mesh`| Editierbares Mesh mit Vertices, Faces, UVs, Vertexfarben, Normalen und Tangenten sowie Materialinformationen aus der Datei (Textur, Metallic-Roughness, Normal Map, Emissionsfarbe, Unlit-Flag, Occlusion-in-Metallic-Roughness-Flag und Materialdaten).| MESH  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Get3DComponents/de.md)

* * *

**Source fingerprint (SHA-256):** `f2cdc9767a50503988484f09d2b3d110caf086b8cd84f65034a4a1e17a94405e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Get3DComponents.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Get3DComponents)

[Kameraorbit erstellen](https://docs.comfy.org/de/built-in-nodes/CreateCameraOrbit)[3D & Animation laden](https://docs.comfy.org/de/built-in-nodes/Load3D)
