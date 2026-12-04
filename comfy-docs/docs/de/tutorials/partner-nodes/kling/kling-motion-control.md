---
url: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-motion-control/
title: Kling 2.6 Motion Control in ComfyUI: Bewegungs\u00fcbertragung aus Referenzvideos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.966580+00:00
---

# Kling 2.6 Motion Control in ComfyUI: Bewegungsübertragung aus Referenzvideos - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-motion-control/

## Auf dieser Seite

Nach oben

  * Wofür Kling 2.6 Motion Control geeignet ist
  * Ausrichtungsmodi der Figur
  * Modellstufen
  * Kling2.6: Bewegungskontrolle
  * Anforderungen an die Eingabe
  * Tipps für bessere Ergebnisse



Kling

# Kling 2.6 Motion Control in ComfyUI: Bewegungsübertragung aus Referenzvideos

Seite kopierenSeite kopieren

Übertragen Sie Bewegung aus einem Referenzvideo auf ein Charakterbild in ComfyUI mit dem Kling 2.6 Motion Control Node, inklusive Ausrichtungsmodi und Stufen.

Seite kopierenSeite kopieren

Kling 2.6 Motion Control ist ein spezialisiertes multimodales Modell von Kuaishou, das eine präzise Bewegungsübertragung von Referenzvideos auf Charakterbilder ermöglicht. Durch die Kombination eines **Referenzbilds** (Ihre Figur) und eines **Motion-Referenzvideos** (der Bewegung) überträgt die KI Bewegung, Mimik und Tempo des Videos auf Ihre statische Figur und bewahrt dabei deren Identität. Anders als die standardmäßige Bild-zu-Video-Generierung, die Bewegungen aus Text-Prompts erraten muss, nutzt Motion Control ein Referenzvideo als Bewegungsvorlage. Das Modell wirkt wie ein digitaler Puppenspieler: Es extrahiert die Choreografie aus Ihrem Referenzvideo und überträgt sie mit kinoreifer Genauigkeit auf Ihre Figur.

## Wofür Kling 2.6 Motion Control geeignet ist

  * **Umgang mit komplexen Bewegungen** : Führen Sie komplizierte Sequenzen wie Tanzroutinen, Kampfkünste oder sportliche Bewegungen aus, ohne die Kohärenz der Figur zu verlieren. Das Modell versteht Gewichtsverlagerung und Impuls für eine realistische physische Wirkung.
  * **Präzise Hand- und Fingerbewegungen** : Hände waren für KI-Videos traditionell ein Schwachpunkt. Diese Funktion verbessert gezielt die Fingergelenkigkeit und Handbewegungen, indem sie echtes Filmmaterial nachahmt, und eignet sich damit ideal für Präsentationen und Demonstrationen.
  * **Flexibilität bei Szene und Umgebung** : Ändern Sie die Umgebung mit Text-Prompts, während die Figur ihre referenzierte Bewegung fortsetzt. Sie sind nicht auf den Hintergrund des Referenzvideos beschränkt.
  * **Erweiterte Kamera- und Perspektivmodi** : Detaillierte Kontrolle darüber, wie die Kamera Ihre Referenz mit unterschiedlichen Ausrichtungsmodi interpretiert.
  * **Unterstützung für 30-sekündige One-Shots** : Generieren Sie kontinuierliche Aktionen von bis zu 30 Sekunden in einer einzigen Generierung, was eine ununterbrochene Bewegung der Figur für narrative Szenen ermöglicht.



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

## Ausrichtungsmodi der Figur

Der Parameter `character_orientation` legt fest, wie das Modell räumliche Informationen interpretiert und die Ausgabedauer begrenzt:

Modus| Beschreibung| Max. Dauer  
---|---|---  
`video`| Die Ausrichtung der Figur in der Ausgabe entspricht dem Referenzvideo. Am besten geeignet für komplexe Ganzkörperaufführungen wie Tanzsequenzen und aufwendige Choreografien.| 30 Sekunden  
`image`| Die Ausrichtung der Figur in der Ausgabe entspricht dem Referenzbild. Am besten geeignet für Porträtanimationen mit Kamerabewegung wie Schwenks, Neigungen und Tracking-Shots.| 10 Sekunden  
  
## Modellstufen

Stufe| Auflösung| Ideal für  
---|---|---  
**Standard**|  720p| Einfache Animationen, Inhalte für soziale Medien, Memes und schnelle Tests. Schneller und effizienter im Credit-Verbrauch.  
**Pro**|  1080p| Komplexe Choreografien, filigrane Handbewegungen, professionelle Marketing-Assets und Inhalte in Broadcast-Qualität.  
  
## Kling2.6: Bewegungskontrolle

Übertragen Sie präzise Aktionen und Gesichtsausdrücke eines Referenzvideos auf Ihr Charakterbild mit synchronisierter Bewegungskontrolle. ![Kling2.6: Motion Control Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_motion_control-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kling2.6: Motion Control” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`\- und `LoadVideo`-Nodes hoch:

## streetwear_fox.jpg

`LoadImage`-Node 11 · `streetwear_fox.jpg`

## street_dancer.mp4

`LoadVideo`-Node 2 · `street_dancer.mp4`

![streetwear_fox.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/streetwear_fox.jpg)

## Anforderungen an die Eingabe

  * **Bildformate** : JPG, PNG, WEBP, GIF, AVIF (max 10MB)
  * **Videoformate** : MP4, MOV, WEBM, M4V, GIF (max 100MB)
  * **Videodauer** : 3-30 Sekunden, abhängig vom Ausrichtungsmodus
  * **Minimale Auflösung** : 720px Breite und Höhe
  * **Sichtbarkeit der Person** : Die Person muss Kopf, Schultern und Oberkörper deutlich zeigen



## Tipps für bessere Ergebnisse

  * **Seitenverhältnisse angleichen** : Achten Sie darauf, dass Ihr Charakterbild und Ihr Referenzvideo ähnliche Seitenverhältnisse haben (z. B. beide 16:9 oder beide 9:16), um unschönes Verzerren oder Beschneiden zu vermeiden.
  * **Saubere Hintergründe** : Verwenden Sie Referenzvideos mit einfachen oder statischen Hintergründen für die beste Bewegungsextraktion. Am besten eignen sich kontrastreiche Videos, in denen die Silhouette der Person deutlich erkennbar ist.
  * **Eindeutige Charakteransichten** : Wenn Ihr Referenzvideo eine Drehung zeigt, verwenden Sie 3D-artige Charaktere oder realistische Fotos, die mit Drehungen besser zurechtkommen. Flache 2D-Cartoons haben möglicherweise Schwierigkeiten mit Rückansichten.
  * **Sichtbare Gliedmaßen** : Stellen Sie sicher, dass die Gliedmaßen des Charakters im Quellbild sichtbar sind. Wenn ein Charakter die Hände in den Taschen hat, die Bewegung aber Winken erfordert, erfindet die KI Hände hinzu, was oft zu Artefakten führt.
  * **Platz zum Atmen lassen** : Lassen Sie Negativraum um das Motiv. Wenn der Charakter tanzt oder die Arme weit ausstreckt, braucht er Platz im Bild, um Abschneiden zu vermeiden.
  * **Bildausschnitt angleichen** : Gleichen Sie den Bildausschnitt zwischen Ihrem Bild und dem Referenzvideo an. Verwenden Sie eine Nahaufnahme als Referenz für Gesichtsanimationen oder eine Ganzkörperreferenz für Geh- und Tanzsequenzen.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/kling/kling-motion-control.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/kling/kling-motion-control)

[Kling Virtual Try-On](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-virtual-try-on)[Ltx 2 5](https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-2-5)
