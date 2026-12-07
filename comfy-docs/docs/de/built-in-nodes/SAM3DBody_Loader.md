---
url: https://docs.comfy.org/de/built-in-nodes/SAM3DBody_Loader/
title: SAM3D-K\u00f6rpermodell laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:06.912344+00:00
---

# SAM3D-Körpermodell laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SAM3DBody_Loader/

Detection

# SAM3D-Körpermodell laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Lädt ein SAM3D-Body-Modell aus einer im Detection-Ordner gespeicherten Checkpoint-Datei und bereitet es für die Verwendung zur 3D-Körpererkennung vor.

Seite kopierenSeite kopieren

Lädt ein SAM3D-Body-Modell aus einer im Detection-Ordner gespeicherten Checkpoint-Datei und bereitet es für die Verwendung zur 3D-Körpererkennung vor. Der Node lädt die Modellgewichte, erkennt und wendet Quantisierungseinstellungen an, falls vorhanden, und umhüllt das Modell für die automatische Speicherverwaltung.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_file`| Die zu ladende SAM3D-Body-Checkpoint-Datei. Die Datei muss im Detection-Ordner abgelegt werden. Alle im Detection-Ordner verfügbaren Modelldateien werden als Optionen aufgelistet.| COMBO| Ja| Alle im Detection-Ordner verfügbaren Modelldateien  
  
Hinweis: Die Modelldatei muss sich im Detection-Ordner befinden. Das Laden schlägt mit einem Fehler fehl, wenn die Schlüssel des State-Dictionarys des Checkpoints nicht mit der Struktur des SAM3D-Body-Modells übereinstimmen.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`sam3d_body_model`| Das geladene SAM3D-Body-Modell, umhüllt für die automatische Speicherverwaltung zwischen GPU und CPU. Die Gewichte der Hand-Erkennung werden entfernt, sodass das Modell ausschließlich auf die Körpererkennung spezialisiert ist.| SAM3D_BODY_MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SAM3DBody_Loader/de.md)

* * *

**Source fingerprint (SHA-256):** `c66a1639b5f19dafcfb1466d68908969a4d33ab0d01c30e8b31d1f1ce41fd782`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SAM3DBody_Loader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SAM3DBody_Loader)

[Gesichtsausdruck zu SAM3D-Körper](https://docs.comfy.org/de/built-in-nodes/SAM3DBody_FaceExpression)[SAM3D-Körpervorhersage ausführen](https://docs.comfy.org/de/built-in-nodes/SAM3DBody_Predict)
