---
url: https://docs.comfy.org/de/tutorials/utility/video-upscale/
title: Video-Upscaling in ComfyUI: Modelle und Anwendungsf\u00e4lle - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.980523+00:00
---

# Video-Upscaling in ComfyUI: Modelle und Anwendungsfälle - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/video-upscale/

## Auf dieser Seite

Nach oben

  * TL;DR
  * Schlüsselkonzepte
    * Upscaling vs. Verbesserung
    * Konservatives vs. kreatives Upscaling
  * Anwendungsfälle
    * Qualitätsmodus
    * Geschwindigkeitsmodus
    * KI-Videos reparieren
    * Archivrestaurierung
    * CGI-/3D-Rendering
    * Animation und Motion Graphics
  * Upscale-Geschwindigkeitsvergleich (10-Sekunden-Clips in 720p)
  * Verfügbare Modelle
    * Partner-Nodes
    * Funktionen von Topaz Video Enhance
  * Erste Schritte mit Topaz Video Enhance
  * Tipps



Hochskalieren & Wiederherstellen

# Video-Upscaling in ComfyUI: Modelle und Anwendungsfälle

Seite kopierenSeite kopieren

Videos in ComfyUI mit SeedVR2, Topaz Astra, FlashVSR, HitPaw, Fast GAN und Wan 2.2 für Qualität, Geschwindigkeit, Restaurierung und CGI upscalen.

Seite kopierenSeite kopieren

Diese Anleitung behandelt Video-Upscaling-Workflows in ComfyUI, einschließlich lokaler Modelle und Partner-Node-Optionen für verschiedene Anwendungsfälle.

## The Complete AI Upscaling Handbook

Einen umfassenden Deep-Dive mit Benchmarks und visuellen Vergleichen finden Sie im vollständigen Artikel im ComfyUI Blog.

## TL;DR

  * **Qualitätsmodus** : SeedVR2 und HitPaw liefern den genauesten und konsistentesten Realismus.
  * **Geschwindigkeitsmodus** : FlashVSR und HitPaw sind die schnellsten Optionen.
  * **KI-Videokorrektur** : Topaz Astra Creative ist am stärksten für cineastischen Feinschliff und die Korrektur KI-generierter Videos.
  * **Archivrestaurierung** : SeedVR2 bewahrt die ursprüngliche Struktur und verbessert gleichzeitig die Klarheit.
  * **CGI-/3D-Rendering** : Topaz, SeedVR2 und HitPaw erzeugen alle saubere, scharfe Ergebnisse.



## Schlüsselkonzepte

### Upscaling vs. Verbesserung

  * **Upscaling** erhöht die Auflösung und rekonstruiert dabei Details.
  * **Verbesserung** steigert die wahrgenommene Qualität (Denoise, Schärfen, Wiederherstellen, zeitliche Konsistenz usw.).

Video-Upscaling bringt zeitliche Aspekte mit sich: Die Konsistenz zwischen den Frames muss gewahrt bleiben, während die Auflösung verbessert wird.

### Konservatives vs. kreatives Upscaling

| Konservativ| Kreativ  
---|---|---  
**Ansatz**|  Das Original bewahren| Neu interpretieren und verbessern  
**Stärken**|  Hohe Genauigkeit, zeitliche Konsistenz, produktionstauglich| Detailreich, schärfer, visuell beeindruckender  
**Grenzen**|  Kann flach wirken, begrenzte Verbesserung bei schlechter Eingabe| Mögliche Halluzinationen, zeitliches Flimmern  
**Modelle**|  Topaz Starlight Fast, FlashVSR, SeedVR2, HitPaw| Topaz Starlight Creative (Astra), Wan 2.2, HitPaw  
  
## Anwendungsfälle

### Qualitätsmodus

**SeedVR2** und **HitPaw** liefern die präzisesten Ergebnisse, mit starker Bildqualität und hervorragender Charakterkonsistenz. **Topaz** bietet ebenfalls ein effektives Upscaling, kann aber manchmal kreativer sein als erwartet. Dadurch eignet es sich besonders für cineastisches Filmmaterial, bei dem ein stilisierter Look akzeptabel ist.

## SeedVR2 - Conservative (WaveSpeed API)

Auf Comfy Cloud testen oder Workflow herunterladen

## SeedVR2 - Conservative (Open Source)

Auf Comfy Cloud testen oder Workflow herunterladen

## HitPaw - All-in-one

Auf Comfy Cloud testen oder Workflow herunterladen

## Topaz Astra - Creative

Auf Comfy Cloud testen oder Workflow herunterladen

### Geschwindigkeitsmodus

**FlashVSR** schneidet hervorragend ab, wenn Geschwindigkeit Priorität hat. Das Upscaling von 720p auf 1080p dauert etwa **41 Sekunden für ein 10-Sekunden-Video** , womit es eine der schnellsten verfügbaren Optionen ist. **HitPaw** ist ebenfalls relativ schnell. In **Topaz** rendern die Modi Fast und Creative mit ähnlicher Geschwindigkeit, daher wird im Allgemeinen der Modus **Creative** empfohlen, um ohne Zeitverlust bessere visuelle Ergebnisse zu erzielen.

## FlashVSR - Conservative (WaveSpeed API)

Auf Comfy Cloud testen oder Workflow herunterladen

## HitPaw - All-in-one

Auf Comfy Cloud testen oder Workflow herunterladen

## Topaz Astra - Creative

Auf Comfy Cloud testen oder Workflow herunterladen

### KI-Videos reparieren

**Topaz Astra Creative** erzeugt sehr glatte und visuell konsistente Ergebnisse und ist damit eine gute Wahl für die Reparatur KI-generierter Videos. Ein nützlicher Workflow-Tipp: Führen Sie zuerst einen **Fix- oder Bereinigungsdurchlauf** aus, skalieren Sie dann auf **1080p** hoch und abschließend schrittweise auf **4K**. Dieses schrittweise Vorgehen führt in der Regel zu besserer Stabilität und mehr Detail.

## Topaz Astra - Creative

Auf Comfy Cloud testen oder Workflow herunterladen

## Wan 2.2 Upscale - Creative

Auf Comfy Cloud testen oder Workflow herunterladen

### Archivrestaurierung

**SeedVR2** ist besonders beeindruckend bei der Archivrestaurierung. Es bewahrt die ursprüngliche Struktur und die Details des Quellmaterials und verbessert gleichzeitig die Klarheit, ohne künstliche oder übertriebene Merkmale einzuführen.

## SeedVR2 - Conservative (Open Source)

Auf Comfy Cloud testen oder Workflow herunterladen

## SeedVR2 - Conservative (WaveSpeed API)

Auf Comfy Cloud testen oder Workflow herunterladen

## Fast GAN - Traditional

Auf Comfy Cloud testen oder Workflow herunterladen

### CGI-/3D-Rendering

**Topaz, SeedVR2 und HitPaw** schneiden bei CGI- und 3D-gerendertem Filmmaterial sehr gut ab. Sie liefern saubere, scharfe Ergebnisse und bewahren die scharfen Kanten, die für synthetische Bilder wichtig sind.

## Topaz Astra - Creative

Auf Comfy Cloud testen oder Workflow herunterladen

## SeedVR2 - Conservative (WaveSpeed API)

Auf Comfy Cloud testen oder Workflow herunterladen

## HitPaw - All-in-one

Auf Comfy Cloud testen oder Workflow herunterladen

### Animation und Motion Graphics

Saubere Linien und konsistente Farben sind entscheidend. Konservatives Upscaling bewahrt den beabsichtigten Stil. **EMPFOHLEN** : Topaz Starlight Fast, Fast GAN

## Fast GAN - Traditional

Auf Comfy Cloud testen oder Workflow herunterladen

## Upscale-Geschwindigkeitsvergleich (10-Sekunden-Clips in 720p)

Modell| Auflösung| Zeit  
---|---|---  
FlashVSR (local)| 1080p| ~41s  
FlashVSR (local)| 4K| ~52s  
HitPaw| 2K| ~80s  
HitPaw| 4K| ~175s  
SeedVR2 (local, 5090)| 1080p| ~312s  
Topaz Astra| 1080p| ~374s  
Topaz Astra| 4K| ~560s  
  
## Verfügbare Modelle

### Partner-Nodes

Partner-Nodes bieten über die API Zugriff auf erweiterte Video-Upscaling-Modelle.

Modell| Typ| Max. Auflösung| Funktionen  
---|---|---|---  
Topaz Starlight Fast| Konservativ| 4K| Schnelles, präzises Upscaling  
Topaz Starlight Creative (Astra)| Kreativ| 4K| Diffusionsbasiertes kreatives Upscaling  
Topaz Apollo| -| -| Frame-Interpolation  
WaveSpeed SeedVR2| Konservativ| -| Hohe Wiedergabetreue  
WaveSpeed FlashVSR| Konservativ| -| Schnelle Video-Superauflösung  
HitPaw| Beides| -| All-in-One-Videoverbesserung  
  
### Funktionen von Topaz Video Enhance

  * **Upscaling** : Starlight (Astra) unterstützt schnelles Video-Upscaling auf FullHD (1080p) oder 4K bei gleichbleibender Klarheit.
  * **Interpolation** : Apollo-Modell für Frame-Interpolation mit Slowmo-Einstellungen und benutzerdefinierten Bildraten (z. B. 60fps).
  * **Dynamische Komprimierung** : Erkennt und behandelt Kompressionsartefakte intelligent, um die Bildreinheit zu verbessern.



## Erste Schritte mit Topaz Video Enhance

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Suchen Sie in der Node-Liste nach dem Node `Topaz Video Enhance`.
  3. Verbinden Sie Ihre Videoeingabe und konfigurieren Sie die Einstellungen.
  4. Führen Sie den Workflow aus.



## Tipps

  * Kombinieren Sie Upscaling mit der [Frame-Interpolation](https://docs.comfy.org/de/tutorials/utility/frame-interpolation), um eine flüssigere Ausgabe mit höherer Auflösung zu erhalten.
  * Bei KI-generierten Videos sollten Sie Artefakte vor dem Upscaling korrigieren, anstatt sich darauf zu verlassen, dass kreatives Upscaling sie behebt.
  * Testen Sie verschiedene Modelle an Beispielclips, bevor Sie vollständige Videos verarbeiten.
  * Verwenden Sie zurückhaltendes Upscaling für Inhalte, die eine strikte Originaltreue erfordern.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/video-upscale.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/video-upscale)

[Bild-Upscaling](https://docs.comfy.org/de/tutorials/utility/image-upscale)[SeedVR2](https://docs.comfy.org/de/tutorials/utility/seedvr2)
