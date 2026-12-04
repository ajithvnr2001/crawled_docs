---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-pro/
title: Nano Banana Pro: KI-Bildgenerierung in Studioqualit\u00e4t - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.367932+00:00
---

# Nano Banana Pro: KI-Bildgenerierung in Studioqualität - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-pro/

## Auf dieser Seite

Nach oben

  * Was Nano Banana Pro gut kann
  * Beispielausgaben
  * Verwendung
  * Nano Banana Pro
  * Workflow für Sprite-Sheet-Generierung
  * Welches Modell sollten Sie wählen?
  * Loslegen



Google

# Nano Banana Pro: KI-Bildgenerierung in Studioqualität

Seite kopierenSeite kopieren

Produktionsreife 4K-Bilder mit Nano Banana Pro (Gemini 3 Pro Image) in ComfyUI erzeugen und bearbeiten, inklusive Textdarstellung und Charakterkonsistenz.

Seite kopierenSeite kopieren

Nano Banana Pro ist das Flaggschiff-Bildmodell von Google DeepMind (Gemini 3 Pro Image) für Bildgenerierung und Bildbearbeitung in Studioqualität. Es geht über beiläufiges Gestalten hinaus und liefert produktionsreife Visuals mit erweiterten Funktionen wie nativer 4K-Auflösung, präziser Textwiedergabe in 10 Sprachen, dem Mischen mehrerer Bilder und durch Suche gestütztem Weltwissen für akkurate Darstellungen der realen Welt.

## Was Nano Banana Pro gut kann

  * **4K-Generierung** : Erstellen und bearbeiten Sie Bilder in nativer 4K-Auflösung mit Farbkorrektur in Studioqualität, Winkelsteuerung und Anpassungen des Fokus
  * **Weltwissen** : Erzeugt präzise, realitätsgetreue Bilder, indem es die Wissensbasis von Google Search für weniger bekannte Sehenswürdigkeiten, Nischenobjekte und kulturelle Details nutzt
  * **Text und Übersetzung** : Gibt sauberen, gut lesbaren Text wieder und unterstützt Erkennung und Übersetzung in 10 Sprachen
  * **Mischen mehrerer Bilder** : Kombinieren Sie bis zu 14 Bilder mit präziser Kontrolle über die Komposition
  * **Konsistenz von Charakteren und Subjekten** : Behalten Sie die Ähnlichkeit von Charakteren und die Objekttreue bei komplexen Kompositionen mit mehreren Subjekten bei
  * **Erweitertes Reasoning** : Konfigurierbare Denkstufen. Wählen Sie Minimal für schnelle Erkundung oder High/Dynamic für komplexe Layouts und präzise Steuerung



## Beispielausgaben

Mehrbild-Mischung, bei der zwei Referenzbilder zu einem Ergebnis in Studioqualität kombiniert werden: ![Nano Banana Pro Beispiel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_pro.png)

## Verwendung

## Aus Code aufrufen

Über HTTP durch Comfy Router aufrufen, mit Copy-Paste-Snippets für Python, TypeScript, Swift und cURL

Dies läuft im selben Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell und unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## Nano Banana Pro

Nano Banana Pro (Gemini 3.0 Pro Image) für Bildgenerierung und -bearbeitung in Studioqualität mit 4K sowie verbesserter Textwiedergabe und Charakterkonsistenz. ![Vorschau des Nano Banana Pro Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Nano Banana Pro” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## api_nano_banana_pro_input_image_1.png

`LoadImage`-Node 11 · `api_nano_banana_pro_input_image_1.png`

## api_nano_banana_pro_input_image_2.png

`LoadImage`-Node 12 · `api_nano_banana_pro_input_image_2.png`

**Beispielausgabe** ![Nano Banana Pro Beispiel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_pro.png)

## Workflow für Sprite-Sheet-Generierung

Verwandeln Sie einen einzelnen Charakter-Sprite in vier 4-Frame-Pixel-Art-Animationen für Leerlauf, Gehen, Springen und Angriff. Nano Banana Pro erzeugt jede Animation als Sprite-Sheet im 2x2-Raster auf einem grünen Chroma-Key-Hintergrund. Anschließend schneidet der Workflow das Raster in einzelne Frames und setzt daraus eine Animationsschleife zusammen. Ein Durchlauf liefert Ihnen die Sprite-Sheets, die einzelnen Frames und die Animationen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Sprite Sheet Generator” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## input-sprite-1.png

`LoadImage`-Node 1 · der zu animierende Charakter-Sprite

## 2x2_grid_image.png

`LoadImage`-Node 76 · die Referenz für das 2x2-Rasterlayout

Der Workflow ruft Nano Banana Pro viermal auf, einmal pro Animation, und jeder Aufruf erfolgt in 2K. Ersetzen Sie den geladenen Sprite durch Ihren eigenen Charakter und bearbeiten Sie die vier Prompts, um den Kunststil oder die Aktionen zu ändern.

## Welches Modell sollten Sie wählen?

Modell| Am besten für  
---|---  
**[Nano Banana 2 Lite](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-lite)**|  Geschwindigkeit und Kosten: schnelle Iteration, Pipelines mit hohem Durchsatz, Anwendungen mit geringer Latenz  
**[Nano Banana 2](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2)**|  Die meisten Creator: ausgewogene Qualität und Geschwindigkeit für allgemeine Bildgenerierung und -bearbeitung  
**Nano Banana Pro**|  Professionelle Anwendungsfälle: maximale Qualität, 4K-Generierung, komplexe Layouts und präzise Kontrolle  
  
## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Doppelklicken Sie auf den Canvas und suchen Sie nach dem Node „Nano Banana Pro“
  3. Oder wechseln Sie zur Vorlagen-Bibliothek, um den fertigen Workflow zu verwenden
  4. Laden Sie Ihre Referenzbilder hoch, geben Sie Ihren Prompt ein und wählen Sie die gewünschte Thinking-Stufe



Nano Banana Pro liefert die höchste Ausgabequalität innerhalb der Nano-Banana-Familie. Für eine schnellere Generierung zu geringeren Kosten ziehen Sie [Nano Banana 2 Lite](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-lite) oder [Nano Banana 2](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2) in Betracht.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/nano-banana-pro.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/nano-banana-pro)

[Nano Banana 2.1](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-1)[Nano Banana 2](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2)
