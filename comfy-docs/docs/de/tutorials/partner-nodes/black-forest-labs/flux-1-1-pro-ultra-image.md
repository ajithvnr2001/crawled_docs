---
url: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image/
title: FLUX 1.1 Pro Ultra in ComfyUI: Text zu Bild mit 4 MP und Image Remix - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.350920+00:00
---

# FLUX 1.1 Pro Ultra in ComfyUI: Text zu Bild mit 4 MP und Image Remix - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image/

## Auf dieser Seite

Nach oben

  * Was FLUX 1.1 Pro Ultra Image besonders gut kann
  * Beispielausgaben
  * So verwenden Sie es
  * FLUX 1.1 Pro Ultra Image Node-Dokumentation
  * FLUX 1.1 [pro] Text-zu-Bild-Tutorial
    * 1\. Workflow-Datei herunterladen
    * 2\. Workflow-Schritte abschließen
  * FLUX 1.1[pro] Tutorial für Bild zu Bild
    * 1\. Workflow-Datei herunterladen
    * 2\. Die Workflow-Schritte ausführen



Black Forest Labs

# FLUX 1.1 Pro Ultra in ComfyUI: Text zu Bild mit 4 MP und Image Remix

Seite kopierenSeite kopieren

Nutzen Sie den FLUX 1.1 Pro Ultra Partner-Node in ComfyUI für Text zu Bild mit 4 MP im Ultra- oder Raw-Modus sowie für Image Remix.

Seite kopierenSeite kopieren

FLUX 1.1 Pro Ultra ist ein leistungsstarkes Werkzeug zur KI-Bildgenerierung von BlackForestLabs mit ultrahoher Auflösung und effizienter Generierung. Es unterstützt Auflösungen bis zu 4 MP (das Vierfache der Standardversion) und hält die Generierungszeit für ein einzelnes Bild unter 10 Sekunden. Das ist 2,5-mal schneller als bei vergleichbaren hochauflösenden Modellen. Das Werkzeug bietet zwei zentrale Modi:

  * **Ultra Mode** : Für hohe Auflösungsanforderungen konzipiert, ideal für Werbung und E-Commerce, wo die Vergrößerung von Details wichtig ist. Er gibt Prompts präzise wieder und behält dabei die Generierungsgeschwindigkeit bei.
  * **Raw Mode** : Fokussiert auf natürlichen Realismus und optimiert Hauttöne, Beleuchtung und Landschaftsdetails. Reduziert den „KI-Look“ und ist ideal für Fotografie und die Erstellung realistischer Stile.



## Was FLUX 1.1 Pro Ultra Image besonders gut kann

  * **Ultrahohe Auflösung** : Erzeugt Bilder mit bis zu 4 MP, also die 4-fache Auflösung der Standardversion
  * **Schnelle Generierung** : Die Erzeugung eines einzelnen Bildes bleibt unter 10 Sekunden, 2,5-mal schneller als vergleichbare hochauflösende Modelle
  * **Prompt-Genauigkeit auch bei hoher Auflösung** : Der Ultra Mode setzt Prompts präzise um und behält dabei die Generierungsgeschwindigkeit bei, ideal für Werbung und E-Commerce
  * **Natürlicher Realismus** : Der Raw Mode optimiert Hauttöne, Beleuchtung und Landschaftsdetails, um den „KI-Look“ zu reduzieren
  * **Bild zu Bild-Remixing** : Eine `image_prompt`-Eingabe mischt Merkmale eines Eingabebildes ein, wobei `image_prompt_strength` das Mischungsverhältnis steuert



## Beispielausgaben

Text-zu-Bild-Generierung mit dem Node Flux 1.1 [pro] Ultra Image: ![FLUX 1.1 pro Text-zu-Bild-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_1_pro_t2i.png) Bild-zu-Bild-Remixing, bei dem Merkmale aus einem Eingabebild in die Ausgabe eingemischt werden: ![FLUX 1.1 pro Bild-zu-Bild-Remix](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_1_pro_i2i.png)

## So verwenden Sie es

## Aus Code aufrufen

Rufen Sie es über HTTP durch Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Raten pro Modell, und unter [Grenzen für parallele Anfragen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## FLUX 1.1 Pro Ultra Image Node-Dokumentation

Prüfen Sie die folgende Dokumentation für detaillierte Einstellungen der Node-Parameter:

  * [FLUX 1.1 Pro Ultra Image](https://docs.comfy.org/images/built-in-nodes/api_nodes/bfl/flux-1-1-pro-ultra-image.jpg)



## FLUX 1.1 [pro] Text-zu-Bild-Tutorial

### 1\. Workflow-Datei herunterladen

Laden Sie die folgende Datei herunter und ziehen Sie sie in ComfyUI, um den Workflow zu laden: ![FLUX 1.1 pro Text-zu-Bild-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_1_pro_t2i.png)

### 2\. Workflow-Schritte abschließen

![Workflow-Schritte](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_1_pro_t2i_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=b9403dd3baf434686961672addef2a39) Folgen Sie den nummerierten Schritten, um den grundlegenden Workflow abzuschließen:

  1. (Optional) Ändern Sie den Prompt im Node `Flux 1.1 [pro] Ultra Image`
  2. (Optional) Setzen Sie den Parameter `raw` auf `false`, um eine realistischere Ausgabe zu erhalten
  3. Klicken Sie auf `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  4. Nachdem die API die Ergebnisse zurückgegeben hat, sehen Sie sich das generierte Bild im Node `Save Image` an. Die Bilder werden im Verzeichnis `ComfyUI/output/` gespeichert



## FLUX 1.1[pro] Tutorial für Bild zu Bild

Wenn Sie dem Node-Eingang einen `image_prompt` hinzufügen, mischt die Ausgabe Merkmale des Eingabebilds bei (Remix). Der Wert `image_prompt_strength` beeinflusst das Mischungsverhältnis: Höhere Werte machen die Ausgabe dem Eingabebild ähnlicher.

### 1\. Workflow-Datei herunterladen

Laden Sie die folgende Datei herunter und ziehen Sie sie in ComfyUI, oder klicken Sie mit der rechten Maustaste auf den lila Node im Text-zu-Bild-Workflow und setzen Sie `mode` auf `always`, um die `image_prompt`-Eingabe zu aktivieren: ![FLUX 1.1 pro Bild zu Bild Remix](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_1_pro_i2i.png) Wir verwenden dieses Bild als Eingabe: ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai-dall-e-3/text2image.png)

### 2\. Die Workflow-Schritte ausführen

![Workflow-Schritte](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_1_pro_i2i_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=0217606be6c3f599e3d6ebd2fb14829a) Folgen Sie diesen nummerierten Schritten:

  1. Klicken Sie auf **Upload** im Node `Load Image`, um Ihr Eingabebild hochzuladen
  2. (Optional) Passen Sie `image_prompt_strength` in `Flux 1.1 [pro] Ultra Image` an, um das Mischungsverhältnis zu ändern
  3. Klicken Sie auf `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  4. Nachdem die API die Ergebnisse zurückgegeben hat, sehen Sie das generierte Bild im Node `Save Image`. Die Bilder werden im Verzeichnis `ComfyUI/output/` gespeichert

Hier ein Vergleich der Ausgaben mit unterschiedlichen Werten für `image_prompt_strength`: ![Vergleich](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_1_pro_image_prompt_strength.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=eea7014b92e63f0b8d1bb50d5dae11c3)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image)

[FLUX 3 Image](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-image)[FLUX 1 Kontext](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext)
