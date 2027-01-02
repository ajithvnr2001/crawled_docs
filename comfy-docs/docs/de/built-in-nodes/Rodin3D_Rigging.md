---
url: https://docs.comfy.org/de/built-in-nodes/Rodin3D_Rigging/
title: Rodin 3D-Rigging - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:18.498991+00:00
---

# Rodin 3D-Rigging - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Rodin3D_Rigging/

Rodin

# Rodin 3D-Rigging - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Rodin 3D Rigging-Node fügt einem 3D-Charakter oder einer Kreatur über die Rodin API ein Skelett und Skinning-Gewichte hinzu

Seite kopierenSeite kopieren

Der Rodin 3D Rigging-Node fügt einem 3D-Charakter oder einer Kreatur über die Rodin API ein Skelett und Skinning-Gewichte hinzu, optional mit einer vorgefertigten Animation. Er nimmt eine Rodin-Task-ID oder eine 3D-Modelldatei entgegen und gibt das geriggte Modell zurück.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`rodin_task_id`| Task-ID aus einem Rodin Gen-2.5-Node. Verknüpfe entweder diese oder `model_3d`.| RODIN_TASK_ID, STRING| Nein| N/A  
`model_3d`| Eine GLB-, FBX-, OBJ-, STL- oder USDZ-Datei eines Charakters, aufrecht stehend und nach vorne ausgerichtet: +Y oben und +Z vorne bzw. für STL +Z oben und -Y vorne. Verknüpfe entweder diese oder `rodin_task_id`.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| Nein| N/A  
`Skelett`| `auto` wählt das passendste Skelett aus. Wähle selbst eines aus, um eine Animation hinzuzufügen.| DYNAMIC_COMBO| Ja| `"auto"`  
`"human"`  
`"quadruped"`  
`"bird"`  
`"dragon"`  
`"kaiju"`  
`skinning_method`| Wie die Oberfläche den Knochen folgt. Probiere die andere Methode aus, wenn Teile sich dehnen oder reißen. Erweiterte Eingabe (Standard: `"core"`).| COMBO| Ja| `"shell"`  
`"core"`  
`seed`| Wird nicht an Rodin gesendet. Ändere ihn, um mit denselben Eingaben erneut auszuführen (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
### auto Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`export_format`| Bei model_3d beschädigt fbx die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps; verwende glb oder rodin_task_id statt model_3d (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
  
### human Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`animation`| Vorgefertigter Animationsclip, der auf dem Rig abgespielt wird. `none` fügt keine Animation hinzu (Standard: `"none"`).| COMBO| Ja| `"none"`  
Mehrere Optionen verfügbar (220 menschliche Animationen)  
`in_place`| Behält eine Loop-Animation wie das Gehen auf der Stelle bei, anstatt sich vorwärts zu bewegen (Standard: False).| BOOLEAN| Ja| False  
True  
`export_format`| Bei model_3d beschädigt fbx die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps; verwende glb oder rodin_task_id statt model_3d. Die Skelette für Unreal Engine 5, Unity und ActorCore benötigen rodin_task_id von einem Gen-2.5-Modell; Modelle, die im Fast-Modus oder mit polygon_count 2K-Triangle oder 20K-Triangle erstellt wurden, werden nicht unterstützt (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
`"fbx (Unreal Engine 5)"`  
`"fbx (Unity)"`  
`"fbx (ActorCore)"`  
  
### quadruped Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`animation`| Vorgefertigter Animationsclip, der auf dem Rig abgespielt wird. `none` fügt keine Animation hinzu (Standard: `"none"`).| COMBO| Ja| `"none"`  
Mehrere Optionen verfügbar (187 Vierbeiner-Animationen)  
`in_place`| Behält eine Loop-Animation wie das Gehen auf der Stelle bei, anstatt sich vorwärts zu bewegen (Standard: False).| BOOLEAN| Ja| False  
True  
`export_format`| Bei model_3d beschädigt fbx die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps; verwende glb oder rodin_task_id statt model_3d (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
  
### bird Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`animation`| Vorgefertigter Animationsclip, der auf dem Rig abgespielt wird. `none` fügt keine Animation hinzu (Standard: `"none"`).| COMBO| Ja| `"none"`  
`"fly (bird_000001)"`  
`"fly start (bird_000000)"`  
`"glide (bird_000002)"`  
`"hovering (bird_000003)"`  
`"idle standing (bird_000004)"`  
`"run (bird_000005)"`  
`"walk (bird_000006)"`  
`in_place`| Behält eine Loop-Animation wie das Gehen auf der Stelle bei, anstatt sich vorwärts zu bewegen (Standard: False).| BOOLEAN| Ja| False  
True  
`export_format`| Bei model_3d beschädigt fbx die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps; verwende glb oder rodin_task_id statt model_3d (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
  
### dragon Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`animation`| Vorgefertigter Animationsclip, der auf dem Rig abgespielt wird. `none` fügt keine Animation hinzu (Standard: `"none"`).| COMBO| Ja| `"none"`  
Mehrere Optionen verfügbar (187 Vierbeiner-Animationen)  
`in_place`| Behält eine Loop-Animation wie das Gehen auf der Stelle bei, anstatt sich vorwärts zu bewegen (Standard: False).| BOOLEAN| Ja| False  
True  
`export_format`| Bei model_3d beschädigt fbx die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps; verwende glb oder rodin_task_id statt model_3d (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
  
### kaiju Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`animation`| Vorgefertigter Animationsclip, der auf dem Rig abgespielt wird. `none` fügt keine Animation hinzu (Standard: `"none"`).| COMBO| Ja| `"none"`  
Mehrere Optionen verfügbar (220 menschliche Animationen)  
`in_place`| Behält eine Loop-Animation wie das Gehen auf der Stelle bei, anstatt sich vorwärts zu bewegen (Standard: False).| BOOLEAN| Ja| False  
True  
`export_format`| Bei model_3d beschädigt fbx die Texturen von Modellen mit Normal-, Metallic- oder Roughness-Maps; verwende glb oder rodin_task_id statt model_3d (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
  
**Hinweis:** Verknüpfe genau eines von `rodin_task_id` und `model_3d`; ein Loader ohne Datei gilt als leer. Die Exportformate für Unreal Engine 5, Unity und ActorCore benötigen `rodin_task_id` aus einem Rodin Gen-2.5-Node anstelle von `model_3d`.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model_file`| Das geriggte 3D-Modell im ausgewählten Exportformat, mit der gewählten Animation, falls eine festgelegt wurde.| FILE3DANY  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Rigging/de.md)

* * *

**Source fingerprint (SHA-256):** `374ba1bce958123db385fa85848efe709eed674314b7d458a20415bbc8c5fe14`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Rodin3D_Rigging.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Rodin3D_Rigging)

[Rodin 3D-Generierung – Reguläre Generierung](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Regular)[Rodin 3D-Generierung – Skizzengenerierung](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Sketch)
