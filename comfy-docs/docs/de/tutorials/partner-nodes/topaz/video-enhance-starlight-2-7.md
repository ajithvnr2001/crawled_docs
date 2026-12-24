---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7/
title: Topaz Starlight 2.7: KI-Video-Upscaling auf 4K mit einstellbarer Sch\u00e4rfe - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.511343+00:00
---

# Topaz Starlight 2.7: KI-Video-Upscaling auf 4K mit einstellbarer Schärfe - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Starlight 2.7 geeignet ist
  * Topaz Starlight 2.7
    * Steuerung
    * Schritte zur Ausführung
  * Topaz Starlight 2.7 (Action)
  * Loslegen



Topaz

# Topaz Starlight 2.7: KI-Video-Upscaling auf 4K mit einstellbarer Schärfe

Seite kopierenSeite kopieren

Video mit Topaz Starlight 2.7 in ComfyUI auf 1080p oder 4K hochskalieren: mit Schärfekontrolle, HDR-Eingabe und optionaler apo-8-Frame-Interpolation.

Seite kopierenSeite kopieren

Topaz Starlight 2.7 ist ein Video-Upscaling-Modell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es vergrößert einen Clip auf FullHD oder 4K und bietet eine Schärfesteuerung, sodass feine Details aus der Quelle scharf statt weich zurückkommen. Es läuft auf dem Node **Topaz Video Enhance** und akzeptiert HDR-Quellen.

## Wofür Topaz Starlight 2.7 geeignet ist

  * **4K-Upscaling** : Vergrößert SD- und HD-Material auf FullHD (1080p) oder 4K (2160p)
  * **Schärfe nach Ihrem Wunsch** : Ein Regler von 1 bis 5, um Kanten weicher zu machen oder die neuen Details weiter zu verstärken
  * **HDR-Quellen** : Akzeptiert HDR-Eingaben, die die anderen beiden Upscaler im Dropdown ablehnen
  * **Feine Details wiederherstellen** : Gedacht für Archivfilme, Stoffe, Laub und Körnung, die die Quelle nicht mehr auflösen kann
  * **Optionale Frame-Interpolation** : Fügen Sie `apo-8` hinzu, um die Bildrate zu erhöhen und Bewegungen zu glätten
  * **Seitenverhältnis bleibt erhalten** : Die Ausgabe passt in den 1080p- oder 4K-Rahmen, statt gestreckt zu werden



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

## Topaz Starlight 2.7

Skalieren Sie einen Clip mit dem Preset Starlight 2.7 hoch. Der Workflow lädt ein Video, skaliert es auf die ausgewählte Auflösung hoch und speichert das Ergebnis.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Video Upscale: Topaz Starlight 2.7“ suchen

### Steuerung

Steuerung| Funktion  
---|---  
`upscaler_model`| Auf dem Node **Topaz Video Enhance** auf `Starlight 2.7` eingestellt. Das gleiche Dropdown listet `Starlight Fast 3`, `Astra 2` und `Disabled`  
`upscaler_resolution`| `FullHD (1080p)` oder `4K (2160p)`. 4K ist auf 2000 Eingabe-Frames begrenzt, etwa 66 Sekunden bei 30 fps  
`sharpness`| Nur Starlight 2.7. 1 bis 5, Standard 5. Verringern Sie den Wert, wenn an Kanten helle Ränder entstehen  
`interpolation_model`| Standardmäßig `Disabled`, wodurch die Quellbildrate beibehalten wird. `apo-8` aktiviert die Frame-Interpolation mit `interpolation_frame_rate` von 15 bis 240, Standard 60  
  
Das Hochskalieren passt den Clip im eigenen Seitenverhältnis in das Zielbild ein, sodass eine 4:3-Quelle innerhalb des 1080p- oder 4K-Rechtecks landet und nicht zum Ausfüllen gestreckt wird. Die gespeicherte Datei ist ein MP4, codiert als H265 Main10, wobei die Audiospur übernommen wird.

### Schritte zur Ausführung

  1. **Video laden** : Laden Sie Ihren Clip in **LoadVideo** hoch oder wählen Sie ihn aus
  2. **Upscaler auswählen** : Behalten Sie `Starlight 2.7` auf dem Node **Topaz Video Enhance** bei
  3. **Auflösung festlegen** : `FullHD (1080p)` oder `4K (2160p)`
  4. **Schärfe anpassen** : Verringern Sie `sharpness`, wenn die hochskalierten Kanten überschärft wirken
  5. **Queue anklicken** : Drücken Sie `Ctrl+Enter`, um den Workflow auszuführen



## Topaz Starlight 2.7 (Action)

Dasselbe Modell enthält eine zweite Clip-Voreinstellung für Action-Aufnahmen, bei der die Schärfe an schnellen Details statt an Körnung erhalten bleiben muss.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Upscale: Topaz Starlight 2.7 (Action)“ suchen

Die Vorlagendatei heißt weiterhin `api_topaz_starlight_precise25.json` aus der Veröffentlichung von Starlight Precise 2.5, mit der sie ausgeliefert wurde. Der Workflow selbst führt `Starlight 2.7` auf dem Node **Topaz Video Enhance** mit derselben 1080p-Voreinstellung aus, die die oben beschriebenen Steuerelemente verwenden.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.50.0 oder neuer
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `Video Upscale: Topaz Starlight 2.7` oder nach `Video Upscale: Topaz Starlight 2.7 (Action)` für die Action-Voreinstellung



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)

[Starlight Fast 3](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)[Starlight Precise 2.5](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)
