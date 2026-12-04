---
url: https://docs.comfy.org/de/tutorials/partner-nodes/anthropic/claude/
title: Anthropic Claude in ComfyUI: Chat- und Bildanalyse-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.915864+00:00
---

# Anthropic Claude in ComfyUI: Chat- und Bildanalyse-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/anthropic/claude/

## Auf dieser Seite

Nach oben

  * Wofür Anthropic Claude geeignet ist
  * Unterstützte Modelle
  * Anthropic Claude Chat-Workflow
    * Weitere Hinweise
  * Claude Fable 5.1 Workflow



Anthropic

# Anthropic Claude in ComfyUI: Chat- und Bildanalyse-Workflows

Seite kopierenSeite kopieren

Nutzen Sie den Anthropic-Claude-Partner-Node in ComfyUI für Chat und Bildanalyse mit den Modellfamilien Opus, Sonnet, Haiku und Fable.

Seite kopierenSeite kopieren

Anthropic Claude ist eine Familie leistungsstarker KI-Modelle, die für starkes Reasoning, Sicherheit und Fähigkeiten mit langem Kontext bekannt sind. ComfyUI hat die Anthropic Claude API über Partner-Nodes integriert, sodass Sie Claude direkt in Ihren Workflows für Konversations- und Bildanalyse-Aufgaben verwenden können.

## Wofür Anthropic Claude geeignet ist

  * **Starkes Reasoning** : Eine Modellfamilie, die für starkes Reasoning, Sicherheit und Langkontextfähigkeiten bekannt ist
  * **Konversations- und Bildanalyseaufgaben** : Verwenden Sie Claude direkt in Ihren ComfyUI-Workflows über Partner-Nodes
  * **Multimodale Eingabe** : Jedes unterstützte Modell akzeptiert reine Text- und Text+Bild-Eingaben, mit bis zu 20 Bildern pro Anfrage
  * **Ein Modell für jede Arbeitslast** : Von der Opus-Flaggschiffreihe bis zum schnellen, kosteneffizienten Haiku für Anwendungsfälle mit hohem Durchsatz



## Unterstützte Modelle

Modell| Stärken  
---|---  
**Opus 5.5**|  Anthropics neuestes Flaggschiff und der Nachfolger von Opus 5. Entwickelt für anspruchsvolles Reasoning, Coding und langfristige agentische Arbeit, und günstiger bepreist als Opus 5. Thinking ist immer aktiviert, und `temperature` ist nicht verfügbar.  
**Opus 5**|  Anthropics vorheriges Flaggschiff, veröffentlicht am 24. Juli 2026. Zum halben Preis von Claude Fable 5.1, mit vergleichbarer Leistung bei Coding- und Wissensarbeits-Aufgaben.  
**Fable 5.2**|  Anthropics neuestes Fable-Modell, veröffentlicht am 9. November 2026. Verbessert Fable 5.1 bei Coding, Reasoning und Vision, erzeugt Ausgaben bis zu 30 % schneller und kostet weniger pro Token. Thinking ist immer aktiviert, und `temperature` ist nicht verfügbar.  
**Fable 5.1**|  Anthropics erweitertes Reasoning-Modell, veröffentlicht am 1. September 2026. Ein Update für Fable 5 mit geringeren Kosten für agentische Workloads und weniger False Positives. Thinking ist immer aktiviert, und `temperature` ist nicht verfügbar.  
**Fable 5**|  Frühere Fable-Version, zum gleichen Preis wie Fable 5.1 abgerechnet. Thinking ist immer aktiviert, und `temperature` ist nicht verfügbar.  
**Sonnet 5.5**|  Anthropics neuestes Modell der Mittelklasse und die zweite Veröffentlichung der Claude 5.5-Familie. Ein Upgrade gegenüber Sonnet 5 zum gleichen Preis, mit einem 1M-Kontextfenster. Thinking ist adaptiv, und `temperature` ist nicht verfügbar.  
**Sonnet 5**|  Anthropics Modell der Mittelklasse, veröffentlicht am 30. Juni 2026. Entwickelt für autonome, agentische Aufgaben zu einem niedrigeren Preis als die Opus-Reihe. `temperature` ist nicht verfügbar.  
**Opus 4.8**|  Flaggschiff der vorherigen Generation mit starker Allround-Leistung.  
**Opus 4.7**|  Anthropics leistungsfähigstes Modell. Sprunghafte Verbesserung bei agentischem Coding, komplexem Reasoning und nuancierter Analyse. 1M-Kontextfenster. Wissensstand: Jan. 2026.  
**Opus 4.6**|  Flaggschiff der vorherigen Generation mit starker Allround-Leistung. 1M-Kontextfenster.  
**Sonnet 4.6**|  Beste Balance aus Geschwindigkeit und Intelligenz für die meisten Workloads. 1M-Kontextfenster. Niedrige Latenz.  
**Haiku 4.5**|  Schnellste und kosteneffizienteste Option für einfache Anfragen und Anwendungsfälle mit hohem Durchsatz. 200k-Kontextfenster.  
  
Alle Modelle unterstützen sowohl reine Text- als auch multimodale Eingänge (Text + Bild) mit bis zu 20 Bildern pro Anfrage.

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

## Anthropic Claude Chat-Workflow

![Vorschau des Anthropic Claude Chat-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_anthropic_claude-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Anthropic Claude“ suchen

In der entsprechenden Vorlage ist ein Prompt zum Analysieren und Erzeugen von Rollen-Prompts enthalten, mit dem Ihre Bilder in entsprechende Zeichen-Prompts interpretiert werden.

Folgen Sie den nummerierten Schritten im Workflow-Bild, um die grundlegende Ausführung des Workflows abzuschließen:

  1. Laden Sie im Node `Load Image` das Bild, das die KI interpretieren soll (optional: bei reinen Textanfragen überspringen)
  2. Ändern Sie im Node `Anthropic Claude` den `prompt`, um Ihren Konversations-Prompt festzulegen, oder ändern Sie `model`, um ein anderes Claude-Modell auszuwählen
  3. (Optional) Legen Sie den `system_prompt` fest, um die Verhaltensanweisungen des Modells zu definieren
  4. Klicken Sie auf `Run` oder drücken Sie `Ctrl(cmd) + Enter`, um die Konversation auszuführen
  5. Nachdem die API Ergebnisse zurückgegeben hat, sehen Sie die Antwort der KI im Node `Preview Any`



### Weitere Hinweise

  * Passen Sie `max_tokens` (bis zu 32768) und `temperature` (0.0 bis 1.0) in den erweiterten Optionen des Nodes an. `temperature` ist nicht verfügbar, wenn Thinking aktiviert ist, oder bei `Opus 4.7`
  * Der Parameter `seed` steuert, ob der Node erneut ausgeführt wird: Die Ergebnisse sind unabhängig vom Seed-Wert nicht deterministisch



## Claude Fable 5.1 Workflow

Führen Sie Claude Fable 5.1, das fortschrittliche Reasoning-Modell von Anthropic, direkt in Ihrem Workflow aus, um lang laufende, mehrstufige Probleme zu bearbeiten. Fable 5.1 läuft immer mit aktiviertem Thinking und bietet keine `temperature`-Steuerung. ![Vorschau des Workflows Claude Fable 5.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_anthropic_claude_fable5_1-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Claude: Fable 5.1“ suchen

## Eingabebild: blue_poppies_field.png

Bild für den Workflow, oder verwenden Sie Ihr eigenes Bild.

Beachten Sie die nummerierten Schritte in der Workflow-Abbildung:

  1. Laden Sie im Node `Load Image` das Bild, das die KI interpretieren soll (optional: überspringen Sie diesen Schritt bei reinen Textanfragen)
  2. Ändern Sie im Node `Anthropic Claude` den `prompt`, um Ihren Konversations-Prompt festzulegen. Das Modell ist auf `Fable 5.1` mit einem `max_tokens`-Limit von 32768 voreingestellt
  3. Klicken Sie auf `Run` oder drücken Sie `Ctrl(cmd) + Enter`, um die Konversation auszuführen
  4. Nachdem die API Ergebnisse zurückgegeben hat, sehen Sie die Antwort der KI im Node `Preview Any` an



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/anthropic/claude.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/anthropic/claude)

[Übersicht](https://docs.comfy.org/de/tutorials/partner-nodes/language/overview)[Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini)
