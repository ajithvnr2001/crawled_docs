---
url: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext/
title: FLUX.1 Kontext in ComfyUI: Bildbearbeitung mit Pro und Max - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.096070+00:00
---

# FLUX.1 Kontext in ComfyUI: Bildbearbeitung mit Pro und Max - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext/

## Auf dieser Seite

Nach oben

  * Wofür FLUX.1 Kontext geeignet ist
  * Beispielausgaben
  * Verwenden
  * Workflow mit mehreren Bildeingaben für FLUX.1 Kontext
    * 1\. Workflow-Datei herunterladen
    * 2\. Den Workflow Schritt für Schritt abschließen
  * FLUX.1 Kontext Pro Image Partner-Nodes-Workflow
    * 1\. Workflow-Datei herunterladen
    * 2\. Workflow Schritt für Schritt abschließen
  * FLUX.1 Kontext Max Image Partner-Nodes-Workflow
    * 1\. Workflow-Datei herunterladen
    * 2\. Workflow Schritt für Schritt abschließen
  * FLUX Kontext Prompt-Techniken
    * 1\. Einfache Änderungen
    * 2\. Stiltransfer
    * 3\. Konsistenz der Figuren
    * 4\. Textbearbeitung
  * Lösungen für häufige Probleme
    * Die Figur verändert sich zu stark
    * Die Position in der Komposition verändert sich
    * Ungenaue Stilanwendung
  * Grundprinzipien
  * Vorlagen für bewährte Vorgehensweisen



Black Forest Labs

# FLUX.1 Kontext in ComfyUI: Bildbearbeitung mit Pro und Max

Seite kopierenSeite kopieren

Bilder in ComfyUI bearbeiten mit FLUX.1 Kontext Pro und Max Partner-Nodes: Objekt- und Stiländerungen, Hintergrundwechsel, Textbearbeitung.

Seite kopierenSeite kopieren

FLUX.1 Kontext ist ein professionelles Modell für die Bild-zu-Bild-Bearbeitung von Black Forest Labs, das sich auf das intelligente Verständnis des Bildkontexts und präzise Bearbeitung konzentriert. Es erledigt vielfältige Bearbeitungsaufgaben ohne komplexe Beschreibungen, darunter das Ändern von Objekten, Stilübertragung, den Austausch des Hintergrunds, Bearbeitung mit konsistenten Charakteren und Textbearbeitung. Der Kernvorteil von Kontext liegt in seiner hervorragenden Fähigkeit, den Kontext zu verstehen und die Konsistenz von Charakteren zu wahren. So bleiben zentrale Elemente wie Charaktermerkmale und die Komposition des Bildes auch nach mehreren Bearbeitungsiterationen stabil. Derzeit unterstützt ComfyUI zwei Modelle von FLUX.1 Kontext:

  * **Kontext Pro** eignet sich ideal zum Bearbeiten, Komponieren und Remixen.
  * **Kontext Max** verschiebt die Grenzen bei Typografie, Prompt-Präzision und Geschwindigkeit.



## Wofür FLUX.1 Kontext geeignet ist

  * **Vielseitige Bearbeitung ohne komplexe Beschreibungen** : Objektänderung, Stilübertragung, Hintergrundaustausch, Bearbeitung bei gleichbleibender Charakterkonsistenz und Textbearbeitung
  * **Kontextverständnis** : Das intelligente Verständnis des Bildkontexts ermöglicht präzise, gezielte Bearbeitungen
  * **Charakterkonsistenz** : Merkmale der Charaktere und das Kompositionslayout bleiben auch nach mehreren Bearbeitungsdurchläufen stabil
  * **Mehrere Bildeingaben** : Der Node `Image Stitch` fügt mehrere Bilder zu einem einzigen Bild zusammen, das sich mit FLUX.1 Kontext bearbeiten lässt
  * **Zwei Modellstufen** : Kontext Pro zum Bearbeiten, Komponieren und Remixen; Kontext Max für Typografie, Prompt-Präzision und Geschwindigkeit



## Beispielausgaben

Bearbeiten einer zusammengesetzten Eingabe aus mehreren Bildern (ein Mädchen, ein Hund und ein Sofa, kombiniert zu einer Szene): ![FLUX.1 Kontext Beispiel mit mehreren Bildeingaben](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/multiple_image_input.png) Bildbearbeitung mit Kontext Pro, ideal zum Bearbeiten, Zusammensetzen und Remixen: ![FLUX.1 Kontext Pro Beispiel zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image.png) Bildbearbeitung mit Kontext Max, das die Grenzen bei Typografie, Prompt-Präzision und Geschwindigkeit auslotet: ![FLUX.1 Kontext Max Beispiel zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image.png)

## Verwenden

## Aus Code aufrufen

Rufen Sie Kontext Pro oder Max über HTTP über den Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell und unter [Grenzen für parallele Anfragen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits), wie viele Anfragen Sie gleichzeitig ausführen können.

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

## Workflow mit mehreren Bildeingaben für FLUX.1 Kontext

Wir haben kürzlich die Unterstützung für Workflows mit mehreren Bildeingaben hinzugefügt. Mit dem neuen `Image Stitch` Node können Sie mehrere Bilder zu einem einzigen Bild zusammenfügen und dieses mit FLUX.1 Kontext bearbeiten.

### 1\. Workflow-Datei herunterladen

Die `metadata` der untenstehenden Bilder enthält die Workflow-Informationen. Laden Sie die Bilder herunter und ziehen Sie sie in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/multiple_image_input.png) Laden Sie die folgenden Bilder als Eingabe herunter oder verwenden Sie Ihre eigenen Bilder: ![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/girl.jpg) ![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/dog.jpg) ![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/sofa.jpg)

### 2\. Den Workflow Schritt für Schritt abschließen

![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow-Schritte](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_multiple_image_input_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=bf6e2ac1877f37556b354699f1960129) Sie können den nummerierten Schritten im Bild folgen, um den Workflow abzuschließen:

  1. Laden Sie die bereitgestellten Bilder im `Load image` Node hoch.
  2. Passen Sie die notwendigen Parameter in `Flux.1 Kontext Pro Image` an: 
     * `prompt` Geben Sie den Prompt für das Bild ein, das Sie bearbeiten möchten
     * `aspect_ratio` Legen Sie das Seitenverhältnis des Originalbilds fest; es muss zwischen 1:4 und 4:1 liegen
     * `prompt_upsampling` Legen Sie fest, ob Prompt-Upsampling verwendet wird. Wenn aktiviert, wird der Prompt automatisch angepasst, um reichere Ergebnisse zu erzielen, die Ergebnisse sind jedoch nicht reproduzierbar
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie den Kurzbefehl `Ctrl(cmd) + Enter`, um die Bildbearbeitung auszuführen.
  4. Nachdem die API die Ergebnisse zurückgegeben hat, können Sie das bearbeitete Bild im `Save Image` Node ansehen; das entsprechende Bild wird zusätzlich im Verzeichnis `ComfyUI/output/` gespeichert.



Die beiden folgenden Workflows unterscheiden sich nur in den verwendeten Partner-Nodes. Tatsächlich müssen Sie nur den Workflow mit mehreren Bildeingaben anpassen, es gibt keine wesentlichen Unterschiede.

## FLUX.1 Kontext Pro Image Partner-Nodes-Workflow

### 1\. Workflow-Datei herunterladen

Die `metadata` des unten abgebildeten Bildes enthält die Workflow-Informationen. Laden Sie das Bild herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image.png) Laden Sie das unten abgebildete Bild als Eingabe herunter oder verwenden Sie Ihr eigenes Bild: ![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image_input.png)

### 2\. Workflow Schritt für Schritt abschließen

![ComfyUI FLUX.1 Kontext Pro Image Partner-Nodes-Workflow-Schritte](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_pro_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ff2c42a34894ae54e32a24058ad12755) Sie können den nummerierten Schritten im Bild folgen, um den Workflow abzuschließen:

  1. Laden Sie das Bild, das Sie bearbeiten möchten, im Node `Load Image`
  2. (Optional) Ändern Sie die erforderlichen Parameter in `Flux.1 Kontext Pro Image`
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Bildbearbeitung auszuführen
  4. Nachdem die API die Ergebnisse zurückgegeben hat, können Sie das bearbeitete Bild im Node `Save Image` ansehen; das entsprechende Bild wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert



## FLUX.1 Kontext Max Image Partner-Nodes-Workflow

### 1\. Workflow-Datei herunterladen

Die `metadata` des untenstehenden Bildes enthält die Workflow-Informationen. Laden Sie das Bild herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI FLUX.1 Kontext Max Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image.png) Laden Sie das untenstehende Bild als Eingabe herunter oder verwenden Sie Ihr eigenes Bild zur Demonstration: ![ComfyUI FLUX.1 Kontext Max Image Partner-Nodes-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image_input.png)

### 2\. Workflow Schritt für Schritt abschließen

![ComfyUI FLUX.1 Kontext Max Image Partner-Nodes-Workflow: Schritte](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_max_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=3f91d4f54822bef88bca4e7024170950) Sie können den nummerierten Schritten im Bild folgen, um den Workflow abzuschließen:

  1. Laden Sie das Bild, das Sie bearbeiten möchten, im `Load Image`-Node.
  2. (Optional) Ändern Sie die erforderlichen Parameter in `Flux.1 Kontext Max Image`.
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Bildbearbeitung auszuführen.
  4. Nachdem Sie darauf gewartet haben, dass die API Ergebnisse zurückgibt, können Sie das bearbeitete Bild im `Save Image`-Node anzeigen; das entsprechende Bild wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert.



## FLUX Kontext Prompt-Techniken

### 1\. Einfache Änderungen

  * Einfach und direkt: `"Change the car color to red"`
  * Stil beibehalten: `"Change to daytime while maintaining the same style of the painting"`



### 2\. Stiltransfer

**Prinzipien:**

  * Stil klar benennen: `"Transform to Bauhaus art style"`
  * Eigenschaften beschreiben: `"Transform to oil painting with visible brushstrokes, thick paint texture"`
  * Komposition bewahren: `"Change to Bauhaus style while maintaining the original composition"`



### 3\. Konsistenz der Figuren

**Vorgehen:**

  * Genaue Beschreibung: `"The woman with short black hair"` statt „she“
  * Merkmale bewahren: `"while maintaining the same facial features, hairstyle, and expression"`
  * Schrittweise Änderungen: Zuerst den Hintergrund ändern, dann die Aktionen



### 4\. Textbearbeitung

  * Anführungszeichen verwenden: `"Replace 'joy' with 'BFL'"`
  * Format beibehalten: `"Replace text while maintaining the same font style"`



## Lösungen für häufige Probleme

### Die Figur verändert sich zu stark

❌ Falsch: `"Transform the person into a Viking"` ✅ Richtig: `"Change the clothes to be a viking warrior while preserving facial features"`

### Die Position in der Komposition verändert sich

❌ Falsch: `"Put him on a beach"` ✅ Richtig: `"Change the background to a beach while keeping the person in the exact same position, scale, and pose"`

### Ungenaue Stilanwendung

❌ Falsch: `"Make it a sketch"` ✅ Richtig: `"Convert to pencil sketch with natural graphite lines, cross-hatching, and visible paper texture"`

## Grundprinzipien

  1. **Präzise und klar sein** : Genaue Beschreibungen verwenden, vage Formulierungen vermeiden
  2. **Schrittweises Bearbeiten** : Komplexe Änderungen in mehrere einfache Schritte aufteilen
  3. **Explizites Bewahren** : Angeben, was unverändert bleiben soll
  4. **Wahl der Verben** : „change“, „replace“ statt „transform“ verwenden



## Vorlagen für bewährte Vorgehensweisen

**Objektänderung:** `"Change [object] to [new state], keep [content to preserve] unchanged"` **Stiltransfer:** `"Transform to [specific style], while maintaining [composition/character/other] unchanged"` **Hintergrundaustausch:** `"Change the background to [new background], keep the subject in the exact same position and pose"` **Textbearbeitung:** `"Replace '[original text]' with '[new text]', maintain the same font style"`

> **Denken Sie daran:** Je präziser, desto besser. Kontext ist hervorragend darin, detaillierte Anweisungen zu verstehen und Konsistenz zu wahren.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext)

[FLUX 1 1 Pro Ultra Image](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image)[Beeble Switchx](https://docs.comfy.org/de/tutorials/partner-nodes/beeble/beeble-switchx)
