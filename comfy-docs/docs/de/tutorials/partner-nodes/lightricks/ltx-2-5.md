---
url: https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-2-5/
title: LTX-2.5 API-Videogenerierung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.417500+00:00
---

# LTX-2.5 API-Videogenerierung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-2-5/

## Auf dieser Seite

Nach oben

  * Was LTX-2.5 gut kann
  * Beispielausgaben
  * LTX-2.5 API-Workflows
    * LTX-2.5 Text to Video
    * Prompting-Tipps
    * LTX-2.5 Image to Video
    * Prompting-Tipps
    * LTX-2.5 FLF2V
    * Prompting-Tipps



Lightricks

# LTX-2.5 API-Videogenerierung in ComfyUI

Seite kopierenSeite kopieren

Nutzen Sie die LTX-2.5 API-Nodes in ComfyUI für Text zu Video, Bild zu Video und First-/Last-Frame-Workflows in der Cloud, mit den Modellstufen Fast und Pro.

Seite kopierenSeite kopieren

[LTX-2.5](https://ltx.io/model/ltx-2-5) ist das Open-Weights-Video- und Weltmodell von Lightricks, verfügbar in ComfyUI über die LTX-2.5 API-Nodes. Die API-Workflows führen die Generierung auf den Servern von Lightricks aus, daher sind weder Modelldownloads noch eine lokale GPU erforderlich, und jede Sekunde generierten Videos wird Ihrem Comfy API-Konto in Rechnung gestellt. Die LTX-2.5 API bietet zwei Modellstufen: **LTX-2.5 (Pro)** für maximale Qualität und **LTX-2.5 (Fast)** für eine schnellere Generierung mit dem destillierten Modell. Beide Stufen unterstützen die synchronisierte Generierung von Audio und Video mit nativen Multishot-Szenen und geben in der Fast-Stufe Auflösungen bis zu 4K aus.

## Was LTX-2.5 gut kann

  * **Synchronisiertes Audio und Video** : Beide Stufen generieren Audio und Video zusammen, mit nativen Multishot-Szenen
  * **Zwei Modellstufen** : LTX-2.5 (Pro) für maximale Qualität, LTX-2.5 (Fast) für schnellere Generierung mit dem destillierten Modell
  * **Ausgabe bis zu 4K** : Die Stufe Fast liefert Ausgaben mit bis zu 4K-Auflösung
  * **Keine lokale GPU erforderlich** : Die Generierung läuft auf den Servern von Lightricks, ohne Modell-Downloads
  * **Mehrere Generierungsmodi** : Text zu Video, Bild zu Video und First-Last-Frame zu Video



## Beispielausgaben

Generierung von Text zu Video mit synchronisiertem Audio: Generierung von Bild zu Video aus einem einzelnen Startbild: Generierung aus erstem und letztem Bild zu Video, bei der zwei Frames zu einer animierten Sequenz überblendet werden:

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

## LTX-2.5 API-Workflows

Die Vorlagenbibliothek enthält drei API-Beispiel-Workflows:

  * **Text to Video** : Videos aus Text-Prompts generieren
  * **Image to Video** : Videos aus einem einzelnen Startbild generieren
  * **FLF2V** : Ein Video zwischen einem ersten und einem letzten Frame generieren



### LTX-2.5 Text to Video

Generieren Sie Videos aus Text-Prompts über die LTX-2.5 API, mit synchronem Audio.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.5 T2V“ suchen

#### Prompting-Tipps

  1. **Modell** : Wählen Sie `LTX-2.5 (Pro)` für die höchste Qualität oder `LTX-2.5 (Fast)` für eine schnellere Generierung
  2. **Dauer** : Pro unterstützt 2-10 Sekunden, Fast unterstützt 2-20 Sekunden. Dauern über 10 Sekunden erfordern eine Auflösung von 720p oder 1080p sowie 24/25 FPS
  3. **Auflösung und Seitenverhältnis** : Wählen Sie eine Auflösungsvorgabe wie `1280x720` (Querformat) oder `720x1280` (Hochformat); Fast bietet zusätzlich die Optionen `2560x1440` und `3840x2160`
  4. **FPS** : Wählen Sie bei Fast zwischen 24, 25, 48 oder 50 FPS und bei Pro zwischen 24, 25 oder 50 FPS
  5. **Audio** : Die Audio-Generierung ist standardmäßig aktiviert; deaktivieren Sie sie in den erweiterten Einstellungen des Nodes, wenn Sie nur ein stummes Video benötigen
  6. **Prompt** : Beschreiben Sie die gesamte Szene in einem zusammenhängenden Absatz, einschließlich Einstellung, Handlung, Charakteren, Kamerabewegung und dem gewünschten Audio



### LTX-2.5 Image to Video

Generieren Sie ein Video aus einem einzelnen Startbild über die LTX-2.5 API, mit synchronem Audio.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.5 I2V“ suchen

## Eingabebild: space_battle.png

Start-Frame für den Workflow oder verwenden Sie Ihr eigenes Bild.

#### Prompting-Tipps

  1. **Modell** : Dieser Workflow wird mit ausgewähltem `LTX-2.5 (Fast)` für schnellere Iterationen ausgeliefert; wechseln Sie zu `LTX-2.5 (Pro)` für maximale Qualität
  2. **Nur ein einzelnes Bild** : Der Bild-Eingang akzeptiert genau ein Startbild
  3. **Prompt** : Beschreiben Sie, was als Nächstes passiert: die Bewegung, die Kamerabewegung und die Geräusche, die sich aus dem Startbild ergeben. Formulierungen wie „Verwenden Sie das bereitgestellte Startbild als erstes Frame“ helfen, die Generierung zu verankern
  4. **Dauer und Auflösung** : Die Fast-Stufe unterstützt bis zu 20 Sekunden und Auflösungen bis 4K; Dauern über 10 Sekunden erfordern 720p/1080p bei 24/25 FPS



### LTX-2.5 FLF2V

Generieren Sie über die LTX-2.5 API ein Video zwischen einem ersten und einem letzten Frame-Bild und verbinden Sie beide Frames zu einer einzigen animierten Sequenz.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.5 FLF2V“ suchen

## Erstes Frame: porsche_car_01.png

Erstes Frame des Videos.

## Letztes Frame: porsche_car_02.png

Letztes Frame des Videos, verbunden mit dem Eingang `last_frame` des Nodes.

#### Prompting-Tipps

  1. **Frames** : Der Workflow verbindet das erste Bild mit dem Eingang `image` und das zweite Bild mit dem Eingang `last_frame`; das Modell generiert die Bewegung zwischen ihnen
  2. **Frames ausgerichtet halten** : Verwenden Sie Bilder mit demselben Seitenverhältnis für eine glatte Interpolation
  3. **Modell** : Dieser Workflow wird mit ausgewähltem `LTX-2.5 (Pro)` ausgeliefert; wechseln Sie zu `LTX-2.5 (Fast)` für eine schnellere Generierung
  4. **Prompt** : Beschreiben Sie den Übergang zwischen den Frames und das gewünschte Audio (Dialoge, SFX, Musik)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/lightricks/ltx-2-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/lightricks/ltx-2-5)

[Kling Motion Control](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-motion-control)[LTX Video VFX](https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-video-vfx)
