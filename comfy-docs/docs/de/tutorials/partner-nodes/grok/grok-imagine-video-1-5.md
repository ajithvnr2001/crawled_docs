---
url: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5/
title: Grok Imagine Video 1.5 in ComfyUI: Bild und Text zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.663352+00:00
---

# Grok Imagine Video 1.5 in ComfyUI: Bild und Text zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5/

## Auf dieser Seite

Nach oben

  * Stärken von Grok Imagine Video 1.5
  * Grok Imagine Video 1.5: Bild zu Video
    * Workflow-Übersicht
    * Schritte zum Ausführen
    * Ausgabe
    * Tipps
  * Grok Imagine Video 1.5 Lite
    * Lite-Workflow für Text zu Video
    * Lite-Workflow für Bild zu Video



Grok

# Grok Imagine Video 1.5 in ComfyUI: Bild und Text zu Video

Seite kopierenSeite kopieren

Mit dem Grok Imagine Video 1.5 Partner-Node in ComfyUI Videos aus Bild oder Text-Prompt mit nativem Audio erzeugen, inklusive Lite-Workflows.

Seite kopierenSeite kopieren

Der Partner-Node [Grok Imagine Video 1.5](https://docs.comfy.org/built-in-nodes/GrokVideoNode) ermöglicht die Generierung hochwertiger Videos mit nativem Audio aus einem Bild oder einem Text-Prompt. Er basiert auf dem neuesten Grok-Modell von xAI, erzeugt realistische Bewegungen mit synchronisiertem Audio und unterstützt Auflösungen bis **1080p**. Der Node unterstützt drei Modellvarianten, die über den Parameter `model` ausgewählt werden:

  * **`grok-imagine-video`** : das Modell der vorherigen Generation, unterstützt optionale Bildeingabe
  * **`grok-imagine-video-1.5`** : das 1.5-Modell in voller Qualität, unterstützt 1080p-Ausgabe
  * **`grok-imagine-video-1.5-lite`** : eine schnellere, kostengünstigere Variante von 1.5, die aus einem Text-Prompt oder einem Bild generiert, mit Ausgabe in 480p, 720p und 1080p

Alle Varianten generieren **natives Audio** : Soundeffekte, Atmosphäre und Dialoge werden im selben Durchlauf synthetisiert, eine separate Audio-Pipeline ist nicht erforderlich. Die Videodauer reicht von **1 bis 15 Sekunden**.

## Stärken von Grok Imagine Video 1.5

  * **Bild zu Video** : erzeugt aus einem einzigen Eingabebild ein hochwertiges Video
  * **Text zu Video** : die Variante `grok-imagine-video-1.5-lite` generiert auch allein aus einem Text-Prompt
  * **Schnellere, günstigere Option** : `grok-imagine-video-1.5-lite` läuft zu einem niedrigeren Preis pro Sekunde als 1.5
  * **Native Audio** : Toneffekte, Atmosphäre und Dialoge werden im selben Durchlauf synthetisiert, eine separate Audio-Pipeline ist nicht erforderlich
  * **Realistische Bewegung** : die Bewegung bleibt mit dem generierten Audio synchron
  * **Ausgabe bis 1080p** : die 1.5-Modelle unterstützen eine Auflösung von 1080p
  * **Flexible Dauer** : Videolänge von 1 bis 15 Sekunden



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

## Grok Imagine Video 1.5: Bild zu Video

![Grok Imagine Video 1.5 Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_video_1_5-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Grok Imagine Video 1.5: Image to Video“ suchen

## Beispiel-Eingabebild herunterladen

Holen Sie sich das Beispiel-Eingabebild für diesen Workflow.

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadImage** : liefert das Ausgangsbild als ersten Frame
  * **GrokVideoNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-video-1.5`
  * **SaveVideo** : speichert das generierte Video mit nativem Audio



### Schritte zum Ausführen

  1. **Startbild hochladen** : Verwenden Sie den **LoadImage** -Node, um Ihr Referenzbild zu laden
  2. **Prompt eingeben** : Beschreiben Sie Bewegung, Atmosphäre und Szenendynamik im **GrokVideoNode** -Node
  3. **Modell auswählen** : Stellen Sie sicher, dass `grok-imagine-video-1.5` ausgewählt ist
  4. **Auflösung festlegen** : Wählen Sie die Ausgabeauflösung (`720p` empfohlen)
  5. **Dauer festlegen** : Wählen Sie die Videolänge in Sekunden
  6. **Seed festlegen** : steuert, ob der Node erneut ausgeführt wird; die Ausgaben sind unabhängig vom Seed nicht reproduzierbar
  7. **Warteschlange anklicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



### Ausgabe

Das generierte Video enthält **natives Audio** , das mit der Bewegung synchronisiert ist, und wird über den **SaveVideo** -Node automatisch gespeichert.

### Tipps

  * Verwenden Sie hochwertige Eingabebilder für beste Ergebnisse
  * Der Prompt funktioniert am besten, wenn er sowohl die **visuelle Szene** als auch die **Bewegungsdynamik** beschreibt
  * Für andere Ergebnisse variieren Sie den Seed-Wert



## Grok Imagine Video 1.5 Lite

`grok-imagine-video-1.5-lite` ist die schnellere und kostengünstigere Variante von 1.5. Die Generierung erfolgt aus einem Text-Prompt oder einem Startbild, und die Ausgabe wird in 480p, 720p und 1080p unterstützt. Zwei Vorlagen decken das Modell ab.

### Lite-Workflow für Text zu Video

![Grok Imagine Video 1.5 Lite Workflow für Text zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_video_1_5_lite_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Grok Imagine Video 1.5 Lite: Text to Video“

  1. Wählen Sie `grok-imagine-video-1.5-lite` als `model` im Node **GrokVideoNode** aus
  2. Geben Sie einen Prompt ein, der Szene, Bewegung und Ton beschreibt
  3. Legen Sie `resolution` (480p, 720p oder 1080p) und `duration` (1 bis 15 Sekunden) fest
  4. Klicken Sie auf **Queue** , um das Video zu generieren



### Lite-Workflow für Bild zu Video

![Grok Imagine Video 1.5 Lite Workflow für Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_video_1_5_lite_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Grok Imagine Video 1.5 Lite: Image to Video“

## Beispiel-Eingabebild herunterladen

Laden Sie das Beispiel-Eingabebild für diesen Workflow herunter.

  1. Laden Sie ein Startbild in den Node **LoadImage** hoch
  2. Wählen Sie `grok-imagine-video-1.5-lite` als `model` im Node **GrokVideoNode** aus
  3. Beschreiben Sie die Bewegung im Prompt und legen Sie anschließend `resolution` und `duration` fest
  4. Klicken Sie auf **Queue** , um das Video zu generieren



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5)

[Grok Video](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-video)[Happyhorse1 1](https://docs.comfy.org/de/tutorials/partner-nodes/happyhorse/happyhorse1-1)
