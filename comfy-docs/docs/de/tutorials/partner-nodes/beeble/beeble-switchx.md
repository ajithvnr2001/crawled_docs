---
url: https://docs.comfy.org/de/tutorials/partner-nodes/beeble/beeble-switchx/
title: Beeble SwitchX in ComfyUI: Relighting und Bearbeitung der Umgebung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.215692+00:00
---

# Beeble SwitchX in ComfyUI: Relighting und Bearbeitung der Umgebung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/beeble/beeble-switchx/

## Auf dieser Seite

Nach oben

  * Wofür Beeble SwitchX geeignet ist
  * Beeble SwitchX: Bildbearbeitung
    * So funktioniert es
    * Schritte zum Ausführen
    * Node-Parameter
  * Beeble SwitchX: Video Edit
    * Funktionsweise
    * Schritte zum Ausführen
    * Ausgaben



Beeble

# Beeble SwitchX in ComfyUI: Relighting und Bearbeitung der Umgebung

Seite kopierenSeite kopieren

Bilder und Videos mit Beeble SwitchX in ComfyUI neu beleuchten: Hintergründe ersetzen, Motive in neue Szenen setzen, Freisteller und Alpha-Mattes exportieren.

Seite kopierenSeite kopieren

Die [Beeble SwitchX](https://docs.comfy.org/built-in-nodes/BeebleSwitchXImageEdit) Partner-Nodes ermöglichen es Ihnen, Umgebung, Beleuchtung und Stil bestehender Bilder und Videos zu verändern und dabei das ursprüngliche Motiv zu erhalten. Laden Sie ein Bild einer Person oder eines Motivs zusammen mit einer Referenzumgebung hoch, und SwitchX setzt Ihr Motiv mit realistischer Beleuchtung und realistischen Schatten in die neue Szene ein.

## Wofür Beeble SwitchX geeignet ist

  * **Umgebung ersetzen** : Ersetzt die Hintergrundumgebung eines Bildes oder Videos durch eine Referenzszene und behält dabei das ursprüngliche Motiv bei
  * **Realistisches Relighting** : Fügt das Motiv mit passender Beleuchtung, Schatten und Perspektive in die neue Umgebung ein
  * **Videobearbeitung mit erhaltener Bewegung** : Wendet Relighting auf maskierte Motivbereiche in einem Video an, während nicht maskierte Bereiche die ursprünglichen Pixel und die Bewegung behalten
  * **Bereite Ausgänge fürs Compositing** : Der Bild-Workflow speichert einen maskierten Cutout, und der Video-Workflow erzeugt eine separate Alpha-Matte für einfaches Compositing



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

## Beeble SwitchX: Bildbearbeitung

Ersetzen Sie die Hintergrundumgebung und beleuchten Sie Ihr Motiv mit einem Referenzbild neu. ![Beeble SwitchX Bildbearbeitung Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_beeble_switchx_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagen-Bibliothek nach „Relight: Beeble SwitchX“ suchen

### So funktioniert es

Dieser Workflow verwendet zwei Eingabebilder:

  * **Subjektbild** : Ihre Figur oder Ihr Hauptmotiv (mit Hintergrund)
  * **Referenzumgebung** : die neue Szene, Beleuchtung oder der Stil, den Sie anwenden möchten

Der Node erzeugt eine Ausgabe, in der das Subjekt mit passender Beleuchtung, Schatten und Perspektive natürlich in die neue Umgebung eingefügt wird.

### Schritte zum Ausführen

  1. **Subjektbild hochladen** : Verwenden Sie den ersten **LoadImage** -Node, um Ihr Subjektbild zu laden (z. B. eine Person mit Kopfhörern)
  2. **Referenzbild hochladen** : Verwenden Sie den zweiten **LoadImage** -Node, um die Zielumgebung oder den Stil zu laden
  3. **Prompt eingeben** : Beschreiben Sie die Szene im **BeebleSwitchXImageEdit** -Node
  4. **Auflösung festlegen** : Wählen Sie die Ausgabeauflösung
  5. **Seed anpassen** : Ändern Sie den Seed für andere Ergebnisse
  6. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter`, um zu generieren
  7. **Ergebnisse ansehen** : Das bearbeitete Bild erscheint in **SaveImage** , und ein maskierter Ausschnitt wird separat gespeichert



### Node-Parameter

Parameter| Beschreibung  
---|---  
`prompt`| Beschreibung der Szene und der Umgebung  
`resolution`| Ausgabeauflösung (z. B. 720p)  
`seed`| Zufälliger Seed für reproduzierbare Ergebnisse  
  
## Beeble SwitchX: Video Edit

Wenden Sie ein Umgebungs-Relighting auf ein Video an und erhalten Sie dabei die ursprüngliche Bewegung und die nicht maskierten Bereiche. ![Beeble SwitchX Video Edit Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_beeble_switchx_video_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie das JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Video Edit: Beeble SwitchX“

### Funktionsweise

Dieser Workflow nimmt ein Quellvideo und ein Referenzbild entgegen und wendet dann die Beleuchtung und Umgebung der Referenz auf die maskierten Motivbereiche im Video an. Nicht maskierte Bereiche behalten die ursprünglichen Pixel und die Bewegung bei. Der Workflow generiert außerdem eine Alpha-Matte für einfaches Compositing.

### Schritte zum Ausführen

  1. **Quellvideo hochladen** : Verwenden Sie den **LoadVideo** -Node, um Ihr Eingabevideo zu laden
  2. **Referenzbild hochladen** : Verwenden Sie den **LoadImage** -Node, um die Zielumgebung bzw. den Zielstil zu laden
  3. **Videobereich festlegen** : Der **Video Slice** -Node steuert, welche Frames verarbeitet werden (Start, Ende, einschließlich)
  4. **Prompt eingeben** : Beschreiben Sie die gewünschte Umgebung und Beleuchtung im **BeebleSwitchXVideoEdit** -Node
  5. **Auflösung festlegen** : Wählen Sie die Ausgabeauflösung
  6. **Seed anpassen** : Ändern Sie den Seed für abweichende Ergebnisse
  7. **Queue anklicken** : Drücken Sie `Ctrl+Enter`
  8. **Ergebnisse ansehen** : Das bearbeitete Video wird gespeichert und zusätzlich ein separates Alpha-Matte-Video für das Compositing generiert



### Ausgaben

Ausgabe| Beschreibung  
---|---  
**Bearbeitetes Video** (`SaveVideo`)| Das fertige Video mit neuer Umgebung bzw. Beleuchtung, angewendet auf die maskierten Bereiche  
**Alpha-Matte** (`SaveVideo`)| Ein separates Alpha-Video zum Compositing der bearbeiteten Bereiche  
  
War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/beeble/beeble-switchx.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/beeble/beeble-switchx)

[FLUX 1 Kontext](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext)[Upscale Exact](https://docs.comfy.org/de/tutorials/partner-nodes/bria/upscale-exact)
