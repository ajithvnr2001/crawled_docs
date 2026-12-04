---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini/
title: Google Gemini in ComfyUI: Chat und Bildverst\u00e4ndnis - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.075767+00:00
---

# Google Gemini in ComfyUI: Chat und Bildverständnis - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini/

## Auf dieser Seite

Nach oben

  * Was Google Gemini gut kann
  * Verwenden
  * Google Gemini
  * Workflow-Ausführung Schritt für Schritt durchführen
  * Zusätzliche Hinweise



Google

# Google Gemini in ComfyUI: Chat und Bildverständnis

Seite kopierenSeite kopieren

Verwenden Sie den Google Gemini Partner-Node in ComfyUI für multimodalen Chat, Bildinterpretation und zum Umwandeln eines Bildes in einen Zeichnen-Prompt.

Seite kopierenSeite kopieren

Google Gemini ist ein leistungsstarkes KI-Modell von Google, das Konversations- und Textgenerierungsfunktionen unterstützt. Derzeit ist die Google Gemini API in ComfyUI integriert, sodass Sie die zugehörigen Nodes direkt in ComfyUI verwenden können, um Dialogfunktionen auszuführen.

## Was Google Gemini gut kann

  * **Konversation und Textgenerierung** : Chatten Sie direkt in einem ComfyUI Workflow mit der multimodalen KI von Google
  * **Multimodales Reasoning** : Interpretieren Sie Bilder mit den Reasoning-Fähigkeiten von Gemini
  * **Bild-zu-Prompt-Interpretation** : Die offizielle Vorlage enthält einen Prompt, der Ihre Bilder in entsprechende Zeichen-Prompts umwandelt
  * **Eingabe mehrerer Bilder** : Verwenden Sie `Batch Images`, um mehrere Bilder in einem einzigen Durchlauf zur KI-Interpretation zu senden



## Verwenden

## Aus Code aufrufen

Rufen Sie es über HTTP durch Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell und unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits), wie viele Anfragen Sie gleichzeitig in Bearbeitung haben können.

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

## Google Gemini

Erleben Sie Googles multimodale KI mit den Schlussfolgerungsfähigkeiten von Gemini. ![Google Gemini Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Google Gemini” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## example.png

`LoadImage`-Node 2 · `example.png`

![example.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/example.png)

## Workflow-Ausführung Schritt für Schritt durchführen

![Schritt-für-Schritt-Anleitung für OpenAI Chat](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/google/tripo_image_to_model_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=f5069d4edbc353783cf79fc1898df568)

In der entsprechenden Vorlage haben wir einen Prompt zum Analysieren und Erzeugen von Rollen-Prompts eingerichtet, mit dem Ihre Bilder in passende Zeichen-Prompts umgesetzt werden.

Sie können die Zahlen im Bild als Orientierung nutzen, um die grundlegende Ausführung des Text-zu-Bild-Workflows abzuschließen:

  1. Laden Sie im Node `Load Image` das Bild, das die KI interpretieren soll.
  2. (Optional) Bei Bedarf können Sie den Prompt in `Google Gemini` ändern, damit die KI bestimmte Aufgaben ausführt.
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Konversation auszuführen.
  4. Nachdem die API die Ergebnisse zurückgegeben hat, können Sie den entsprechenden von der KI zurückgegebenen Inhalt im Node `Preview Any` anzeigen.



## Zusätzliche Hinweise

  * Derzeit müssen Dateien zuerst in das Verzeichnis `ComfyUI/input/` hochgeladen werden, bevor der Dateieingabe-Node `Gemini Input Files` sie verwenden kann. Dieser Node wird derzeit verbessert, und wir passen die Vorlage nach den Updates an.
  * Der Workflow enthält ein Beispiel, das `Batch Images` als Eingabe verwendet. Wenn mehrere Bilder durch KI interpretiert werden müssen, können Sie sich am Schrittdiagramm orientieren und per Rechtsklick den Modus des entsprechenden Nodes auf `Always` setzen, um ihn zu aktivieren.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini)

[Claude](https://docs.comfy.org/de/tutorials/partner-nodes/anthropic/claude)[Chat](https://docs.comfy.org/de/tutorials/partner-nodes/openai/chat)
