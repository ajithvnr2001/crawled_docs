---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-lite/
title: Nano Banana 2 Lite: Schnelle KI-Bildgenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.188939+00:00
---

# Nano Banana 2 Lite: Schnelle KI-Bildgenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-lite/

## Auf dieser Seite

Nach oben

  * Was Nano Banana 2 Lite besonders gut kann
  * Beispielausgaben
  * Verwenden
  * Workflows
    * Text zu Bild
    * Bildbearbeitung
  * Welches Modell sollten Sie wählen?
  * Loslegen



Google

# Nano Banana 2 Lite: Schnelle KI-Bildgenerierung

Seite kopierenSeite kopieren

Bilder mit höchster Geschwindigkeit und geringsten Kosten erzeugen: mit Nano Banana 2 Lite, dem Gemini 3.1 Flash-Lite Image-Modell in ComfyUI

Seite kopierenSeite kopieren

Nano Banana 2 Lite ist das schnellste und kosteneffizienteste Gemini-Image-Modell von Google DeepMind und wurde für schnelle Ideenfindung und Workflows mit hohem Durchsatz entwickelt. Angetrieben von `gemini-3.1-flash-lite-image`, liefert es Text-zu-Bild-Generierung in etwa 4 Sekunden bei $0.041 pro Bild. Damit eignet es sich ideal für die schnelle Konzeptvisualisierung, zügiges Prototyping und iterative Designexploration.

## Was Nano Banana 2 Lite besonders gut kann

  * **Ultraschnelle Generierung** : Ergebnisse für Text zu Bild in nur 4 Sekunden, konzipiert für interaktives Prototyping und schnelles visuelles Entwerfen
  * **Kosteneffizient** : Mit $0.041 pro Bild mit 1K-Auflösung die günstigste Option in der Nano-Banana-Familie
  * **Charakterkonsistenz** : Behalten Sie Charakteridentitäten und Objekttreue über mehrere schnelle Generierungen hinweg bei
  * **Textdarstellung im Bild** : Entwerfen Sie Werbetexte und rendern Sie lesbaren Text direkt in generierte Bilder für lokalisierte Werbevarianten
  * **Konfigurierbare Modellauswahl** : Wählen Sie zwischen Nano Banana 2 Lite, Nano Banana 2 und Nano Banana Pro im selben Node



## Beispielausgaben

Text zu Bild aus einem einzelnen Prompt: ![Nano Banana 2 Lite Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_2_lite_t2i.png) Bildbearbeitung anhand einer Textanweisung: ![Nano Banana 2 Lite Bildbearbeitung - Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_2_lite_image_edit.png)

## Verwenden

## Aus Code aufrufen

Rufen Sie es über HTTP durch Comfy Router auf, mit Snippets zum Kopieren und Einfügen für Python, TypeScript, Swift und cURL

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell, und unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## Workflows

### Text zu Bild

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Nano Banana 2 Lite: Text to Image“ suchen

Generieren Sie Bilder aus Textbeschreibungen. Es sind keine Dateieingaben erforderlich: Geben Sie einfach Ihren Prompt ein, und der Workflow erzeugt ein oder mehrere generierte Bilder, mit Unterstützung für verschachtelte Text- und Bildeingaben. ![Nano Banana 2 Lite Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_2_lite_t2i.png)

### Bildbearbeitung

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Nano Banana 2 Lite: Image Edit“ suchen

## Beispielbild herunterladen

Das Beispiel-Eingabebild für diesen Workflow abrufen

Laden Sie ein Bild hoch und geben Sie eine Textanweisung an, um es zu bearbeiten. Der Workflow erzeugt einen direkten Vergleich des Originals mit dem bearbeiteten Ergebnis.

![Nano Banana 2 Lite Bildbearbeitung - Eingabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/red_f1_track_car.png)![Nano Banana 2 Lite Bildbearbeitung - Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_2_lite_image_edit.png)

## Welches Modell sollten Sie wählen?

Modell| Ideal für  
---|---  
**Nano Banana 2 Lite**|  Geschwindigkeit und Kosten: schnelle Iteration, Pipelines mit hohem Durchsatz, Anwendungen mit niedriger Latenz  
**[Nano Banana 2](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2)**|  Die meisten Creator: ausgewogene Qualität und Geschwindigkeit für allgemeine Bildgenerierung und -bearbeitung  
**[Nano Banana Pro](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-pro)**|  Professionelle Anwendungsfälle: maximale Qualität, 4K-Generierung, komplexe Layouts und präzise Kontrolle  
  
## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Doppelklicken Sie auf den Canvas und suchen Sie nach dem Node „Nano Banana 2“ (Nano Banana 2 Lite ist dort als Modelloption enthalten)
  3. Oder wechseln Sie zur Vorlagen-Bibliothek, um den fertigen Workflow zu verwenden
  4. Wählen Sie „Nano Banana 2 Lite“ im Modell-Dropdown aus, um die schnellste Generierung zu erhalten



Nano Banana 2 Lite ist im bestehenden Node „Nano Banana 2“ verfügbar. Wenn Sie alte Workflows mit diesem Node verwenden, können Sie „Nano Banana 2 Lite“ im Dropdown für die Modellversion auswählen, ohne Ihren Workflow neu aufzubauen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/nano-banana-2-lite.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/nano-banana-2-lite)

[Nano Banana 2](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2)[Übersicht](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-overview)
