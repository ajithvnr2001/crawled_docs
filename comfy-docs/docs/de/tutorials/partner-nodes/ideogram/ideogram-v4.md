---
url: https://docs.comfy.org/de/tutorials/partner-nodes/ideogram/ideogram-v4/
title: Ideogram 4.0 in ComfyUI: Text zu Bild mit JSON-Prompts - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.374709+00:00
---

# Ideogram 4.0 in ComfyUI: Text zu Bild mit JSON-Prompts - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/ideogram/ideogram-v4/

## Auf dieser Seite

Nach oben

  * Was Ideogram 4.0 gut kann
  * Beispielausgaben
  * Live-Gespräch mit Ideogram & ComfyOrg
  * Verwendung
  * Ideogram 4.0 Partner Node Text zu Bild Workflow
    * Prompt-Format
    * Workflow-Schritte
    * Den JSON Prompt Builder verwenden (optional)
  * Zusätzliche Hinweise



Ideogram

# Ideogram 4.0 in ComfyUI: Text zu Bild mit JSON-Prompts

Seite kopierenSeite kopieren

Erzeugen Sie mit Ideogram 4.0 in ComfyUI Bilder aus natürlicher Sprache oder JSON-Prompts, mit Kontrolle über Layout, Farbpaletten und Text.

Seite kopierenSeite kopieren

Ideogram 4.0 ist ein Text zu Bild-Modell von Ideogram, das fotorealistische Qualität, präzise Textwiedergabe und fein abgestimmte Stilsteuerung bietet. Sie können entweder einfache natürliche Sprache oder **strukturierte JSON-Prompts** verwenden, um Layout, Farben und Text im Bild gezielt zu steuern. Ideogram 4.5 ist das neuere Modell der Familie und hat eine eigene Seite: [Ideogram 4.5 in ComfyUI](https://docs.comfy.org/de/tutorials/partner-nodes/ideogram/ideogram-4-5).

## Was Ideogram 4.0 gut kann

  * **Fotorealistische Qualität** : Überlegener Fotorealismus bei generierten Bildern
  * **Präzise Textwiedergabe** : Gibt wörtlichen Text im Bild wieder, gut geeignet für posterartige Kompositionen
  * **Präzise Stilsteuerung** : Strukturierte JSON-Prompts steuern die Stilpalette, die Platzierung von Elementen (`bbox`) und die Farbpaletten pro Element
  * **Flexibles Prompting** : Akzeptiert einfache natürliche Sprache für schnelle Ideen oder strukturiertes JSON für die Feinsteuerung
  * **Keine negativen Prompts erforderlich** : Verwendet asymmetrische classifier-free Guidance statt eines separaten negativen Prompt-Strings



## Beispielausgaben

Text-zu-Bild-Generierung aus einem strukturierten JSON-Prompt: ![Ideogram 4.0 Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_ideogram_v4_t2i.png) _Beispielausgabe aus der Ideogram 4.0 API_

## Live-Gespräch mit Ideogram & ComfyOrg

Ein besonderes Live-Gespräch mit Mohammad Norouzi (CEO, Ideogram) und Yoland Yan (CEO, ComfyOrg), moderiert von Purz & Rob.

## Verwendung

## Im Code aufrufen

Rufen Sie es per HTTP über Comfy Router auf, mit Copy-paste-fähigen Python-, TypeScript-, Swift- und cURL-Snippets

Dies wird über dasselbe Comfy-Konto ausgeführt und mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell und unter [Gleichzeitige Limits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits), wie viele Anfragen gleichzeitig laufen können.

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

## Ideogram 4.0 Partner Node Text zu Bild Workflow

![Vorschau des Ideogram 4.0 Text zu Bild Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ideogram_v4_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Ideogram v4: Text to Image (API)“ suchen

![Ideogram 4.0 Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_ideogram_v4_t2i.png) _Beispielausgabe der Ideogram 4.0 API_

### Prompt-Format

Der Node Ideogram V4 unterstützt zwei Prompt-Formate:

  1. **Natürliche Sprache** : Einfach und intuitiv, ideal für schnelle Ideen.
  2. **Strukturiertes JSON** : Bietet feingranulare Kontrolle über Stilpalette, Elementplatzierung (`bbox`) und die wörtliche Textdarstellung im Bild. Empfohlen für posterartige Kompositionen.

Das Standard-Workflow-Beispiel verwendet einen strukturierten JSON-Prompt, der Folgendes enthält:

  * `high_level_description`: Gesamtbeschreibung der Szene
  * `style_description`: Ästhetik, Beleuchtung, Medium, Farbpalette
  * `compositional_deconstruction`: Begrenzungsrahmen, Beschreibungen und Farbpaletten pro Element



### Workflow-Schritte

  1. Laden Sie die Workflow-Datei herunter und ziehen Sie sie in ComfyUI
  2. Der Node `Ideogram V4` enthält bereits einen standardmäßigen strukturierten JSON-Prompt: Sie können ihn bearbeiten oder einfach natürliche Sprache schreiben
  3. Klicken Sie auf `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  4. Nachdem die API Ergebnisse zurückgegeben hat, sehen Sie das generierte Bild im Node `Save Image`. Die Bilder werden im Verzeichnis `ComfyUI/output/` gespeichert



### Den JSON Prompt Builder verwenden (optional)

Der Workflow enthält einen integrierten **Gemini** -Node (Gemini 3.1 Pro), mit dem Sie strukturierte JSON-Prompts erstellen können:

  1. Beschreiben Sie Ihre Idee im Benutzer-Prompt-Feld des Gemini-Nodes
  2. Das Modell generiert einen JSON-Prompt, der dem Schema entspricht
  3. Verbinden Sie die Ausgabe `STRING` mit der Eingabe `prompt` des Nodes `Ideogram V4`
  4. Führen Sie den Workflow aus



## Zusätzliche Hinweise

  * **Negative Prompts sind nicht erforderlich** : Das Modell Ideogram 4.0 nutzt eine asymmetrische Classifier-Free-Guidance, bei der der unbedingte Durchlauf Text-Tokens verwirft, statt einen separaten String für den Negative Prompt zu benötigen.
  * **Modellgestützter Prompt-Aufbau** : Ziehen Sie den **Ideogram 4 Prompt Builder** (KJNodes) in Betracht, um den Prompt-Aufbau in ComfyUI visuell zu steuern.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/ideogram/ideogram-v4.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/ideogram/ideogram-v4)

[Ideogram P Image](https://docs.comfy.org/de/tutorials/partner-nodes/ideogram/ideogram-p-image)[Krea 3](https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-3)
