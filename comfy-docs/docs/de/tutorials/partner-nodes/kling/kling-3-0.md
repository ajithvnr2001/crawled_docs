---
url: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-3-0/
title: Kling 3.0 in ComfyUI: Video- und Bilderzeugung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.840472+00:00
---

# Kling 3.0 in ComfyUI: Video- und Bilderzeugung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-3-0/

## Auf dieser Seite

Nach oben

  * Was Kling 3.0 gut kann
  * Beispielausgaben
  * Verfügbare Modelle
  * Mehr erfahren
  * Kling 3.0: Text zu Bild
  * Kling 3.0: Videogenerierung
  * Kling 3.0: Erstes und letztes Bild zu Video
  * Kling 3.0: Bewegungssteuerung
  * Veraltete Kling-Modelle (EOL)
    * Eingestellte Workflow-Vorlagen und Ersatz



Kling

# Kling 3.0 in ComfyUI: Video- und Bilderzeugung

Seite kopierenSeite kopieren

Kling 3.0 in ComfyUI für Multi-Shot-Videos mit nativem Audio, First-Last-Frame und Motion Control sowie Kling Image 3.0 für Text zu Bild.

Seite kopierenSeite kopieren

Kling 3.0 ist eines der fortschrittlichsten multimodalen Generierungssysteme und jetzt in ComfyUI über Partner-Nodes verfügbar. Dieses Release umfasst **Kling Video 3.0** , **Kling Video 3.0 Omni** , **Kling Image 3.0** und **Kling Image 3.0 Omni** , die Video-, Bild-, audiovisuelle und narrative Generierungsfunktionen direkt in Ihre Node-basierten Workflows bringen.

## Was Kling 3.0 gut kann

  * **Multi-Shot-Generierung** : Mehrere Shots mit Dauersteuerung in einer einzigen Generierung erzeugen
  * **Gesperrte Subjektkonsistenz** : Bewahren Sie die Identität von Charakteren und Objekten bei Kamerabewegungen und Szenenveränderungen
  * **Native Audio mit Charakterbewusstsein** : Mehrsprachiger Dialog mit präziser Lippensynchronisation und Ausrichtung der Gesichtsausdrücke
  * **Native Textdarstellung** : Klare, strukturierte Bildschirmtexte für Werbung, UI-Szenen und Markeninhalte



## Beispielausgaben

Text-zu-Bild-Generierung mit dem Modell Kling 3.0: ![Kling 3.0: Text zu Bild-Beispiel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_kling_v3_t2i.png)

## Verfügbare Modelle

Modell| Typ| Beschreibung  
---|---|---  
**Kling Video 3.0**|  Video| Standard-Videogenerierung mit Multi-Shot-Unterstützung  
**Kling Video 3.0 Omni**|  Video| Erweiterte Videogenerierung mit audiovisuellen Funktionen  
**Kling Image 3.0**|  Bild| Hochwertige Bildgenerierung  
**Kling Image 3.0 Omni**|  Bild| Multimodale Bildgenerierung mit erweiterten Funktionen  
  
## Mehr erfahren

Ausführliche Beispiele, Prompts und Videodemonstrationen der Funktionen von Kling 3.0 finden Sie in unserem Blogbeitrag:

## Kling 3.0 Models Are Now Available

Lesen Sie die vollständige Ankündigung mit Videobeispielen, Prompt-Tipps und ausführlichen Einblicken in die Funktionen.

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

## Kling 3.0: Text zu Bild

Generieren Sie mit dem Modell Kling 3.0 ein Bild aus einem Text-Prompt. ![Kling 3.0: Text zu Bild Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_v3_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kling 3.0: Text to Image” suchen

**Beispielausgabe** ![Kling 3.0: Text zu Bild Beispiel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_kling_v3_t2i.png)

## Kling 3.0: Videogenerierung

Geben Sie Text- oder Bild-Prompts ein, um 15-sekündige Videosequenzen mit Multi-Shot-Kompositionen, komplexen Kamerabewegungen und gleichbleibenden Motiven zu generieren. ![Vorschau des Workflows „Kling 3.0: Videogenerierung“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_v3_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kling 3.0: Video Generation“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## boxing.png

`LoadImage`-Node 1 · `boxing.png`

![boxing.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/boxing.png)

## Kling 3.0: Erstes und letztes Bild zu Video

Geben Sie ein Bild für das erste und ein Bild für das letzte Frame ein, um eine durchgehende Videosequenz mit Multi-Shot-Generierung und präziser Kontrolle über die Elemente zu erzeugen. ![Kling 3.0: First Last Frame to Video Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_v3_flf2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kling 3.0: First Last Frame to Video” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## goldenfish_in_bag.png

`LoadImage`-Node 1 · `goldenfish_in_bag.png`

## man_in_daydream.png

`LoadImage`-Node 13 · `man_in_daydream.png`

![goldenfish_in_bag.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/goldenfish_in_bag.png)![man_in_daydream.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/man_in_daydream.png)

## Kling 3.0: Bewegungssteuerung

Übertragen Sie die Bewegung eines Referenzvideos auf ein Charakterbild. Laden Sie ein Charakterbild und ein Bewegungsreferenzvideo hoch, und das Modell führt Ihre Figur durch die Aktion im Clip, während die Identität erhalten bleibt. Dieser Workflow nutzt das Modell Kling 3.0, das die Gesichtskonsistenz gegenüber früheren Versionen verbessert. ![Vorschau des Workflows Kling 3.0: Bewegungssteuerung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_motion_control3-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kling 3.0: Motion Control“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`\- und `LoadVideo`-Nodes hoch:

## future_robot.png

`LoadImage`-Node 2 · `future_robot.png`

## boxing_man.mp4

`LoadVideo`-Node 3 · `boxing_man.mp4`

![future_robot.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/future_robot.png)

**Einstellungen für die Bewegungssteuerung** Setzen Sie `character_orientation` auf `video`, wenn Kamera und Bildausschnitt dem Bewegungsclip folgen sollen; damit sind Referenzclips bis zu 30 Sekunden möglich. Setzen Sie den Wert auf `image`, wenn die Figur den Bildausschnitt des Standbilds beibehält; dann ist der Clip auf 10 Sekunden begrenzt. Lassen Sie `mode` für die finale Ausgabe auf `pro` und wechseln Sie für günstigere Tests zu `std`. `keep_original_sound` übernimmt das Audio des Clips in das Ergebnis, und mit `model` wechseln Sie für die vorherige Generation zurück zu `kling-v2-6`. Dieser Workflow verwendet denselben Node `Kling Motion Control` wie das Beispiel [Kling 2.6 Motion Control](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-motion-control), daher gelten die Eingabehinweise auf dieser Seite auch hier.

## Veraltete Kling-Modelle (EOL)

**Ende des Lebenszyklus (EOL)** : Die folgenden veralteten Kling-Modelle und Workflow-Vorlagen werden am **15\. September 2026** außer Betrieb genommen: Kling V1.5, V1.6, V2.1, V2.1 Master und die Kolors Virtual Try-On API. Die zugehörigen Partner-Nodes bleiben in ComfyUI verfügbar, die Modelloptionen funktionieren nach dem Datum der Außerbetriebnahme jedoch nicht mehr.

### Eingestellte Workflow-Vorlagen und Ersatz

Entfernte Vorlage| Empfohlener Ersatz  
---|---  
`api_kling_i2v` (V2.1 Master)| [`api_kling_o3_i2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling_o3_i2v.json) oder [`api_kling2_6_i2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling2_6_i2v.json)  
`api_kling_effects` (V1.6)| Kling 3.0 Effekt-Workflows (`api_kling_v3_*`)  
`api_kling_flf` (V1.6)| [`api_kling_v3_flf2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling_v3_flf2v.json) oder [`api_kling_o3_flf2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling_o3_flf2v.json)  
`api_kling_dual_characters_effects` (V1.6)| Kling 3.0 Effekt-Workflows (`api_kling_v3_*`)  
  
Für virtuelle Anproben verwenden Sie [Flux Virtuelle Anprobe](https://docs.comfy.org/built-in-nodes/FluxVTONode) (`api_flux_vto`) oder andere unterstützte Alternativen. FLUX VTO und Gemini-basierte Mode-Vorlagen sind von dieser Außerbetriebnahme nicht betroffen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/kling/kling-3-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/kling/kling-3-0)

[Kling 4.0](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-4-0)[Kling Virtual Try-On](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-virtual-try-on)
