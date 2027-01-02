---
url: https://docs.comfy.org/de/built-in-nodes/Direct3DV3Decode/
title: Direct3D-V3-Dekodierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.596746+00:00
---

# Direct3D-V3-Dekodierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Direct3DV3Decode/

Direct3d V3

# Direct3D-V3-Dekodierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Direct3D-V3 Decode-Node extrahiert die Oberfläche der abgetasteten SDF mit Surface Nets im Koordinatensystem des Eingabe-Meshes.

Seite kopierenSeite kopieren

Der Direct3D-V3 Decode-Node extrahiert die Oberfläche der abgetasteten SDF mit Surface Nets im Koordinatensystem des Eingabe-Meshes. Er wandelt das von einem Direct3D-V3-Sampling-Schritt erzeugte Latent wieder in ein Mesh um.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Samples`| Abgetastete SDF-Latent-Zeilen zum Dekodieren. Jede Zeile wird im Koordinatensystem des Meshes platziert, aus dem sie stammt.| LATENT| Ja| N/A  
  
**Hinweis:** Wenn der Batch eine einzelne Latent-Zeile enthält, ist die Ausgabe ein einzelnes Mesh; mehrere Zeilen werden zu einem variablen Mesh-Batch zusammengefasst.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`Mesh`| Das extrahierte Oberflächen-Mesh.| MESH  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3Decode/de.md)

* * *

**Source fingerprint (SHA-256):** `223113801987132073fcccecf5e5f90bd005c205508cd20283a253313c895c49`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Direct3DV3Decode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Direct3DV3Decode)

[Leeres ACE Music Flash Latent-Audio](https://docs.comfy.org/de/built-in-nodes/EmptyAceMusicFlashLatentAudio)[Audio-Encoder laden](https://docs.comfy.org/de/built-in-nodes/AudioEncoderLoader)
