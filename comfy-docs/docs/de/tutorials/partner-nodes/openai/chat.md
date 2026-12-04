---
url: https://docs.comfy.org/de/tutorials/partner-nodes/openai/chat/
title: OpenAI Chat in ComfyUI: Unterhaltungen und Bildverst\u00e4ndnis - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.749242+00:00
---

# OpenAI Chat in ComfyUI: Unterhaltungen und Bildverständnis - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/openai/chat/

## Auf dieser Seite

Nach oben

  * Wofür OpenAI Chat geeignet ist
  * Modelle und Node-Versionen
  * OpenAI: ChatGPT
  * Workflow Schritt für Schritt ausführen
  * Zusätzliche Hinweise



OpenAI

# OpenAI Chat in ComfyUI: Unterhaltungen und Bildverständnis

Seite kopierenSeite kopieren

Nutzen Sie den OpenAI Chat Partner-Node in ComfyUI für Unterhaltungen, Bildinterpretation und Prompts aus Bildern mit auswählbaren Modellen.

Seite kopierenSeite kopieren

OpenAI ist ein Unternehmen mit Fokus auf generative KI und bietet leistungsstarke Konversationsfähigkeiten. ComfyUI bindet die OpenAI-API bereits ein, sodass Sie die zugehörigen Nodes direkt in ComfyUI verwenden können, um Konversationsfunktionen umzusetzen.

## Wofür OpenAI Chat geeignet ist

  * **Intelligente Unterhaltungen** : Interagieren Sie direkt in ComfyUI mit den fortschrittlichen Sprachmodellen von OpenAI.
  * **Bildverständnis** : Laden Sie ein Bild, damit die KI es interpretiert und darauf antwortet.
  * **Aufgabensteuerung** : Passen Sie `OpenAI Chat Advanced Options` an, damit die KI bestimmte Aufgaben ausführt, etwa ein Bild analysieren und einen Prompt generieren.
  * **Modellauswahl** : Wählen Sie im Node `OpenAI Chat` verschiedene OpenAI-Modelle aus.
  * **Eingabe mehrerer Bilder** : Fassen Sie mehrere Bilder zu einem Batch zusammen, wenn mehr als ein Bild von der KI interpretiert werden muss.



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

## Modelle und Node-Versionen

`gpt-6.2-sol` ist das Standardmodell. Das Dropdown-Menü `model` enthält außerdem `gpt-6.2-astra` sowie die Modelle GPT-6.x und GPT-5.5/5.6. Ältere Optionen wie `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-4.1` und `o3` bleiben nur im älteren Node verfügbar. Die Vorlage liefert weiterhin den früheren ChatGPT-Node zusammen mit einem separaten Node `OpenAI ChatGPT Advanced Options` aus. Dieses Paar ist veraltet: Gespeicherte Workflows laufen weiter, aber neue Workflows erhalten einen einzelnen **OpenAI ChatGPT** -Node, der `prompt`, bis zu 16 Bilder, optionale Text- oder PDF-Dateien, `reasoning_effort`, `max_output_tokens`, `seed` und `system_prompt` direkt am Node selbst entgegennimmt.

## OpenAI: ChatGPT

Nutzen Sie die fortschrittlichen Sprachmodelle von OpenAI für intelligente Unterhaltungen. ![Vorschau des Workflows OpenAI: ChatGPT](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_chat-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „OpenAI: ChatGPT“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## example.png

`LoadImage`-Node 5 · `example.png`

![example.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/example.png)

## Workflow Schritt für Schritt ausführen

![OpenAI Chat Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/openai/openai_chat_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=a101638c18cc6656457c72f47bf0307c)

In der entsprechenden Vorlage haben wir eine Rolleneinstellung zur Analyse der Prompt-Generierung eingerichtet.

Anhand der Nummern in der Abbildung können Sie die grundlegende Ausführung des Text-zu-Bild-Workflows abschließen:

  1. Laden Sie im Node `Load Image` das Bild, das die KI interpretieren soll.
  2. (Optional) Bei Bedarf können Sie die Einstellungen in `OpenAI Chat Advanced Options` ändern, damit die KI bestimmte Aufgaben ausführt.
  3. Im Node `OpenAI Chat` können Sie `Prompt` ändern, um den Konversations-Prompt festzulegen, oder `model` ändern, um ein anderes Modell auszuwählen.
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Konversation auszuführen.
  5. Nachdem die API die Ergebnisse zurückgegeben hat, können Sie den entsprechenden von der KI zurückgegebenen Inhalt im Node `Preview Any` ansehen.



## Zusätzliche Hinweise

  * Derzeit erfordert der Node `OpenAI Chat Input Files` für Dateieingaben, dass Dateien zuerst in das Verzeichnis `ComfyUI/input/` hochgeladen werden. Dieser Node wird derzeit verbessert, und wir werden die Vorlage nach den Aktualisierungen anpassen.
  * Der Workflow enthält ein Beispiel, das `Batch Images` für die Eingabe verwendet. Wenn Sie mehrere Bilder haben, die von der KI interpretiert werden müssen, können Sie sich an der Abbildung der Schritte orientieren und per Rechtsklick den Modus des entsprechenden Nodes auf `Always` setzen, um ihn zu aktivieren.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/openai/chat.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/openai/chat)

[Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini)[GPT-6 Astra](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-6-astra)
