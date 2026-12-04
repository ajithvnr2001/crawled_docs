---
url: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-video/
title: Grok Imagine Video in ComfyUI: KI-Videos generieren, bearbeiten und erweitern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.552049+00:00
---

# Grok Imagine Video in ComfyUI: KI-Videos generieren, bearbeiten und erweitern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-video/

## Auf dieser Seite

Nach oben

  * Wofür Grok Imagine Video geeignet ist
  * Beispielausgaben
  * Grok: Videogenerierung
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Grok: Video Edit
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Grok: Video verlängern
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Grok: Referenz zu Video
    * Workflow-Übersicht
    * Schritte zum Ausführen



Grok

# Grok Imagine Video in ComfyUI: KI-Videos generieren, bearbeiten und erweitern

Seite kopierenSeite kopieren

Videos mit Grok Imagine in ComfyUI generieren, bearbeiten und erweitern: Text/Bild zu Video, Videobearbeitung, Videoerweiterung und Referenz-zu-Video-Workflows

Seite kopierenSeite kopieren

Grok Imagine Video ist die Videogenerierungs-Familie von xAI und in ComfyUI über die Grok Partner-Nodes verfügbar. Sie umfasst die Videogenerierung aus Text oder einem Bild, die Videobearbeitung, die nahtlose Videoerweiterung sowie die Referenz-zu-Video-Generierung, die durch Charakter- oder Stilbilder gesteuert wird. Informationen zum neuesten Modell finden Sie unter [Grok Imagine Video 1.5](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5).

## Wofür Grok Imagine Video geeignet ist

  * **Videogenerierung mit Audio** : erzeugt aus einem Text-Prompt Clips von bis zu 15 Sekunden mit synchronisiertem Audio, optional mit einem Startbild
  * **Videobearbeitung in natürlicher Sprache** : gestaltet Filmmaterial um, ändert die Szene oder wendet eine neue Ästhetik an und behält dabei die ursprüngliche Bewegung und den ursprünglichen Inhalt bei
  * **Nahtlose Videoerweiterung** : setzt ein kurzes Video mit einem neuen Clip fort, der an das ursprüngliche Filmmaterial anschließt, auf Grundlage einer Beschreibung der nächsten Szene in natürlicher Sprache
  * **Referenz-zu-Video** : erzeugt anhand von bis zu 7 Referenzbildern ein Video und hält dabei Figuren, Produkte oder Stile konsistent
  * **Auflösungsoptionen** : Ausgabe in 480p oder 720p



## Beispielausgaben

Videogenerierung aus einem Text-Prompt mit synchronisiertem Audio: Videobearbeitung mit Anweisungen in natürlicher Sprache, wobei die ursprüngliche Bewegung erhalten bleibt: Videoerweiterung, bei der ein kurzer Clip mit einer neuen Szene fortgesetzt wird: Referenz-zu-Video, wobei das Motiv aus den Referenzbildern konsistent bleibt:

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

## Grok: Videogenerierung

Generieren Sie ein kurzes Video aus einem Text-Prompt, optional mit einem Startbild. Dieser Workflow verwendet das Modell `grok-imagine-video`, um Clips von bis zu 15 Sekunden mit synchronisiertem Audio zu erzeugen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Grok: Video generation“

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadImage** : stellt das optionale Startbild bereit
  * **GrokVideoNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-video`
  * **SaveVideo** : speichert das generierte Video mit Audio



### Schritte zum Ausführen

  1. **Prompt eingeben** : Beschreiben Sie Bewegung, Atmosphäre und Szenendynamik im **GrokVideoNode**
  2. **Optional ein Startbild laden** : Verbinden Sie ein Bild mit dem Node **LoadImage**
  3. **Auflösung festlegen** : `480p` oder `720p`
  4. **Dauer festlegen** : Wählen Sie eine Länge von 1 bis 15 Sekunden
  5. **Seed festlegen** : legt fest, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht reproduzierbar
  6. **Queue anklicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Grok: Video Edit

Bearbeiten Sie ein hochgeladenes Video mit Anweisungen in natürlicher Sprache. Ändern Sie den Stil des Materials, wechseln Sie die Szenerie oder wenden Sie eine neue Ästhetik an, während die ursprüngliche Bewegung und der Inhalt erhalten bleiben.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Grok: Video Edit“ suchen

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadVideo** : stellt das Quellvideo zur Bearbeitung bereit
  * **GrokVideoEditNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-video`
  * **SaveVideo** : speichert das bearbeitete Video



### Schritte zum Ausführen

  1. **Video laden** : Verbinden Sie Ihr Video mit dem **LoadVideo** -Node (1 bis 8.7 Sekunden, bis zu 50MB)
  2. **Bearbeitung beschreiben** : Teilen Sie dem Modell im Prompt des **GrokVideoEditNode** mit, wie das Material transformiert werden soll
  3. **In die Warteschlange stellen** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Grok: Video verlängern

Verlängern Sie ein kurzes Video mit einer nahtlosen Fortsetzung. Beschreiben Sie die nächste Szene in natürlicher Sprache, und das Modell generiert einen neuen Clip, der an das Ausgangsmaterial anschließt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Extend: Grok“ suchen

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadVideo** : stellt das Quellvideo bereit, das verlängert werden soll
  * **GrokVideoExtendNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-video`
  * **SaveVideo** : speichert das verlängerte Video



### Schritte zum Ausführen

  1. **Video laden** : Verbinden Sie Ihr Video mit dem **LoadVideo** -Node (MP4, 2 bis 15 Sekunden, bis zu 50MB)
  2. **Nächste Szene beschreiben** : Geben Sie dem Modell im Prompt des **GrokVideoExtendNode** an, was als Nächstes passieren soll
  3. **Dauer festlegen** : Wählen Sie die Länge der Erweiterung (2 bis 10 Sekunden)
  4. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Grok: Referenz zu Video

Generieren Sie ein Video, das durch bis zu 7 Referenzbilder gesteuert wird. Verwenden Sie Charakter-, Produkt- oder Stilreferenzen, damit das Motiv konsistent bleibt, während der Prompt die Bewegung und die Szene beschreibt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Grok: Reference to Video“ suchen

### Workflow-Übersicht

Dieser Workflow verwendet vier Nodes:

  * **LoadImage** x2: stellen die Charakter- und Objektreferenzbilder bereit
  * **GrokVideoReferenceNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-video` und den Referenzbildern
  * **SaveVideo** : speichert das generierte Video



### Schritte zum Ausführen

  1. **Referenzen laden** : verbinden Sie bis zu 7 Referenzbilder mit den **LoadImage** -Nodes
  2. **Prompt eingeben** : beschreiben Sie die Szene, die Bewegung und wie die Referenzen im **GrokVideoReferenceNode** erscheinen
  3. **Auflösung festlegen** : `480p` oder `720p`
  4. **Seitenverhältnis festlegen** : wählen Sie von `16:9` bis `9:16`
  5. **Dauer festlegen** : wählen Sie eine Länge von 2 bis 10 Sekunden
  6. **Auf Queue klicken** : drücken Sie `Ctrl+Enter`, um zu generieren



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/grok/grok-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/grok/grok-video)

[Gemini Omni Flash](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash)[Grok Imagine Video 1 5](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5)
