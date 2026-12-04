---
url: https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet/
title: BiRefNet: Bildhintergrund in ComfyUI entfernen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.560112+00:00
---

# BiRefNet: Bildhintergrund in ComfyUI entfernen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet/

## Auf dieser Seite

Nach oben

  * Wichtige Stärken
  * BiRefNet-Workflow zur Hintergrundentfernung
    * 1\. Workflow herunterladen
    * BiRefNet: Hintergrund entfernen
    * 2\. Modelle herunterladen
    * 3\. Workflow verwenden
  * Zusätzliche Hinweise



Segmentierung & Hintergrund

# BiRefNet: Bildhintergrund in ComfyUI entfernen

Seite kopierenSeite kopieren

Erfahren Sie, wie Sie mit dem BiRefNet-Modell Bildhintergründe entfernen, das ComfyUI nativ unterstützt.

Seite kopierenSeite kopieren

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

BiRefNet (Bilateral Reference Network) ist ein hochwertiges Modell zur Hintergrundentfernung bei Bildern. Es erzeugt saubere, detaillierte Masken für eine breite Palette von Motiven, darunter Personen, Produkte, Tiere und komplexe Objekte mit feinen Details wie Haaren oder Fell. BiRefNet wird in ComfyUI nativ unterstützt (PR [#12747](https://github.com/Comfy-Org/ComfyUI/pull/12747)). Die Modellgewichte sind unter der [MIT License](https://github.com/ZhengPeng7/BiRefNet/blob/main/LICENSE) verfügbar. [BiRefNet auf Hugging Face](https://huggingface.co/ZhengPeng7/BiRefNet) | [Comfy-Org Model Repository](https://huggingface.co/Comfy-Org/BiRefNet) | [Paper (arXiv)](https://arxiv.org/abs/2401.00807)

### Wichtige Stärken

  * **Hochwertige Masken** : präzise Kantenerkennung für Haare, Fell und feine Details
  * **Vielseitige Motiverkennung** : funktioniert gut bei Personen, Produkten, Tieren und komplexen Szenen
  * **Einfacher Ein-Klick-Workflow** : Sie laden nur ein Bild, den Rest übernimmt das Modell
  * **RGBA-Ausgabe** : erzeugt ein Bild mit transparentem Hintergrund, bereit für Compositing



> **Einschränkungen:** Bei extrem unruhigen Hintergründen oder Motiven, die mit dem Hintergrund verschmelzen, können die Masken weniger präzise ausfallen. Das Modell verarbeitet immer nur ein Bild gleichzeitig.

## BiRefNet-Workflow zur Hintergrundentfernung

### 1\. Workflow herunterladen

Aktualisieren Sie Ihr ComfyUI auf die neueste Version, gehen Sie anschließend zu `Workflow` -> `Browse Templates` und suchen Sie „BiRefNet: Remove Background“ in der Kategorie Utility.

### BiRefNet: Hintergrund entfernen

Laden Sie ein Bild mit einem beliebigen Hintergrund hoch. Generieren Sie eine Version mit entferntem Hintergrund sowie eine präzise Segmentierungsmaskierung. ![Vorschau des BiRefNet-Workflows zur Hintergrundentfernung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_remove_background-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „BiRefNet: Remove Background“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## the_lily_veil.png

`LoadImage`-Node 17 · `the_lily_veil.png`

### 2\. Modelle herunterladen

Das BiRefNet-Modell wird im [BiRefNet-Modell-Repository von Comfy-Org](https://huggingface.co/Comfy-Org/BiRefNet) gehostet.

  * [birefnet.safetensors](https://huggingface.co/Comfy-Org/BiRefNet/blob/main/background_removal/birefnet.safetensors)

Legen Sie es in der folgenden Verzeichnisstruktur ab:
    
    
    📂 ComfyUI/
    └── 📂 models/
        └── 📂 background_removal/
            └── birefnet.safetensors
    

### 3\. Workflow verwenden

  * **Bild** : Laden Sie ein Bild über den `Load Image`-Node (legen Sie es im Ordner `input/` von ComfyUI ab)
  * Der Subgraph `Remove Background (BiRefNet)` verarbeitet das Bild und gibt aus: 
    * **IMAGE** : das Ergebnis mit transparentem Hintergrund (RGBA)
    * **mask** : die extrahierte Vordergrundmaskierung

Die Ausgänge können in der Vorschau angezeigt und als Eingänge für andere Nodes verwendet werden, etwa für Compositing, weitere Bearbeitung oder zum Speichern.

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für eine modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern können.

## Zusätzliche Hinweise

  * **Modellverzeichnis** : Das Modell muss in `ComfyUI/models/background_removal/` abgelegt werden, nicht im Ordner `checkpoints`.
  * **Aktualisierung erforderlich** : Die Unterstützung für BiRefNet ist in neueren ComfyUI-Versionen verfügbar. Stellen Sie sicher, dass Ihr ComfyUI auf dem neuesten Stand ist.
  * **RGBA-Ausgabe** : Das Ergebnis mit transparentem Hintergrund kann direkt auf neue Hintergründe komponiert oder in nachgelagerten Workflows verwendet werden.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/remove-background-birefnet.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/remove-background-birefnet)

[WeVisOne-VL](https://docs.comfy.org/de/tutorials/utility/wevisone-vl)[RMBG 3.0](https://docs.comfy.org/de/tutorials/utility/rmbg-3-0)
