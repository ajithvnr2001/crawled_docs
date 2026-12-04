---
url: https://docs.comfy.org/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation/
title: Moonvalley Marey in ComfyUI: Videoerzeugung (veraltet) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.701349+00:00
---

# Moonvalley Marey in ComfyUI: Videoerzeugung (veraltet) - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation/

## Auf dieser Seite

Nach oben

  * Was Moonvalley besonders gut kann
  * Moonvalley Text-zu-Video-Workflow
    * 1\. Workflow-Datei herunterladen
    * 2\. Schritte zum Ausführen des Workflows befolgen
  * Moonvalley Workflow für Bild zu Video
    * 1\. Workflow-Datei herunterladen
    * 2\. Schritte zum Ausführen des Workflows befolgen
  * Moonvalley Workflow für Video-zu-Video
    * 1\. Workflow-Datei herunterladen
    * 2\. Schritte zum Ausführen des Workflows befolgen



Moonvalley

# Moonvalley Marey in ComfyUI: Videoerzeugung (veraltet)

Seite kopierenSeite kopieren

Veraltete Moonvalley-Marey-Partner-Nodes in ComfyUI für Text zu Video, Bild zu Video und Video zu Video. Die API ist nicht mehr verfügbar.

Seite kopierenSeite kopieren

**Dienst nicht verfügbar** : Der Moonvalley API-Dienst ist nicht mehr verfügbar. Diese Nodes sind veraltet und funktionieren möglicherweise nicht wie erwartet.

Moonvalley Marey Realism v1.5 ist ein KI-Videogenerierungsmodell für die Erstellung auf Kinoniveau. Das Modell wurde **vollständig mit kommerziell lizenzierten Inhalten trainiert** , was **Urheberrechtskonformität und kommerzielle Sicherheit** gewährleistet.

## Was Moonvalley besonders gut kann

  * Herausragendes Prompt-Verständnis: Komplexe Prompt-Anweisungen werden präzise interpretiert.
  * Native 1080p-HD-Qualität: Der Trainingsdatensatz basiert auf **1080P** -Videos, was feine und detaillierte Ergebnisse liefert.
  * Realistische Physik und dynamische Darstellung: Physikalische Bewegungsmodelle und natürliche Dynamiken werden präzise simuliert, für professionelle Realitätstreue.
  * Komplexe Szenenschichtung und erweiterte Lichteffekte: Unterstützt Vordergrund-, Mittelgrund- und Hintergrundebenen in komplexen Szenen mit intelligentem Verständnis räumlicher Beziehungen.
  * Steuerungsfunktionen auf Produktionsniveau wie Motion- und Pose-Transfer: Erzeugt automatisch realistisches Licht für zusammengesetzte Szenen.

Derzeit werden die zugehörigen Partner-Nodes von Moonvalley in ComfyUI nativ unterstützt. Sie können die entsprechenden Funktionen für Text zu Video, Bild zu Video und Video zu Video direkt in ComfyUI nutzen.

**Dienst nicht verfügbar** : Der Moonvalley-API-Dienst ist nicht mehr verfügbar. Diese Nodes sind veraltet und funktionieren möglicherweise nicht wie erwartet.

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

## Moonvalley Text-zu-Video-Workflow

### 1\. Workflow-Datei herunterladen

[Workflow-Datei im JSON-Format herunterladen](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_text_to_video.json)

### 2\. Schritte zum Ausführen des Workflows befolgen

![Text-zu-Video-Workflow](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/moonvalley/api_moonvalley_text_to_video.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=75dc005efbab705ab95cea22b36f7a24)

  1. Geben Sie den positiven Prompt ein (Inhalt, der im Video erscheinen soll)
  2. Geben Sie den negativen Prompt ein (Inhalt, der nicht im Video erscheinen soll)
  3. Ändern Sie die Auflösung der Videoausgabe
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung zu starten
  5. Nachdem die API das Ergebnis zurückgegeben hat, können Sie das generierte Video im Node `Save Video` ansehen. Das Video wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert



## Moonvalley Workflow für Bild zu Video

### 1\. Workflow-Datei herunterladen

[Workflow-Datei im JSON-Format herunterladen](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_image_to_video.json) Laden Sie das untenstehende Bild als Eingabebild herunter ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_image_to_video_input.webp)

### 2\. Schritte zum Ausführen des Workflows befolgen

![Workflow für Bild zu Video](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/moonvalley/api_moonvalley_image_to_video.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=9467e0f19d709f9b77cc4778a97f04a8)

  1. Laden Sie das Eingabebild im Node `Load Image`
  2. Geben Sie den positiven Prompt ein (Inhalt, der im Video erscheinen soll)
  3. Geben Sie den negativen Prompt ein (Inhalt, der nicht im Video erscheinen soll)
  4. Ändern Sie die Ausgabeauflösung des Videos
  5. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videoerzeugung zu starten
  6. Nachdem die API das Ergebnis zurückgegeben hat, können Sie das generierte Video im Node `Save Video` ansehen. Das Video wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert



## Moonvalley Workflow für Video-zu-Video

Der Node `Moonvalley Marey Video to Video` ermöglicht es Ihnen, ein Referenzvideo für die Neuzeichnung eines Videos einzugeben. Sie können die Bewegung oder die Posen der Charaktere aus dem Referenzvideo für die Videogenerierung verwenden.

### 1\. Workflow-Datei herunterladen

[Workflow-Datei im JSON-Format herunterladen](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_video_to_video.json) Laden Sie das folgende Video als Eingabevideo herunter:

### 2\. Schritte zum Ausführen des Workflows befolgen

![Video-to-Video Workflow](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/moonvalley/api_moonvalley_video_to_video.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ee9e202bdc9a3b39c8dc6ba5b10577b5)

  1. Laden Sie das Referenzvideo (oder Ihr eigenes Material) im Node `Load Video`
     * Wenn die endgültige Videodauer 5s beträgt, muss das Eingabevideo länger als 5s sein
     * Wenn die endgültige Videodauer 10s beträgt, muss das Eingabevideo länger als 10s sein
  2. Geben Sie den positiven Prompt ein (Inhalte, die im Video erscheinen sollen)
  3. Geben Sie den negativen Prompt ein (Inhalte, die im Video nicht erscheinen sollen)
  4. Legen Sie den Parameter `control_type` fest, um den Referenztyp für die Video-Neuzeichnung zu wählen 
     * `Motion Transfer`: Generierung basierend auf der Bewegung im Referenzvideo
     * `Pose Transfer`: Generierung basierend auf den Posen der Charaktere im Referenzvideo
  5. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung zu starten
  6. Nachdem die API das Ergebnis zurückgegeben hat, können Sie das generierte Video im Node `Save Video` ansehen. Das Video wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)

[Minimax H3 Max Editing](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing)[Pika H3 Flex](https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-h3-flex)
