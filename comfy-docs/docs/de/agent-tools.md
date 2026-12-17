---
url: https://docs.comfy.org/de/agent-tools/
title: ComfyUI-Agent-Tools: MCP, CLI und In-App-Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:08.053897+00:00
---

# ComfyUI-Agent-Tools: MCP, CLI und In-App-Agent - ComfyUI

> Source: https://docs.comfy.org/de/agent-tools/

## Auf dieser Seite

Nach oben

  * Welche Option sollten Sie verwenden?
  * Was ist MCP?



# ComfyUI-Agent-Tools: MCP, CLI und In-App-Agent

Seite kopierenSeite kopieren

Nutzen Sie ComfyUI mit KI-Agenten über Comfy MCP, Comfy CLI und Comfy Agent.

Seite kopierenSeite kopieren

## Comfy MCP

Verbinden Sie jeden KI-Agenten mit ComfyUI, auf Comfy Cloud oder auf Ihrem eigenen Rechner. **Hier starten.**

## Comfy Agent

Integrierter ComfyUI-Assistent zum Erstellen, Bearbeiten und Ausführen von Workflows. **Verfügbar in Comfy Cloud und in Comfy Desktop** unter Windows und auf Apple-Silicon-Macs.

## Comfy CLI

ComfyUI im Terminal. Installieren und aktualisieren Sie ComfyUI, verwalten Sie Modelle und Nodes und generieren Sie aus Skripten, CI oder Batch-Aufträgen.

* * *

## Welche Option sollten Sie verwenden?

| Comfy MCP  
Cloud-Verbindung| Comfy MCP  
Lokale Verbindung| Comfy Agent  
---|---|---|---  
**Was ist es**|  Comfy-Cloud-Workflows mit Ihrem eigenen Agenten ausführen.| Ihr eigenes lokales ComfyUI mit Ihrem eigenen Agenten steuern.| Im Chat mit einem Agenten in ComfyUI einen ausgewählten Workflow verstehen, erstellen, bearbeiten und ausführen.  
**Am besten geeignet für**|  Einsteiger, die ComfyUI nicht lokal einrichten möchten.  
Personen, die Workflows teilen möchten.| Personen, die ComfyUI lokal betreiben.  
Personen, die private Custom Nodes haben.  
Personen, die mit dem lokalen Dateisystem interagieren müssen.| Workflows erstellen und bearbeiten, während Sie den Canvas im Blick haben.  
**Voraussetzungen**|  Einen eigenen Agenten.  
Ein aktives Comfy-Cloud-Abonnement.| Einen eigenen Agenten.  
Eine lokale ComfyUI-Installation.| Ein Comfy-Konto. Keine Warteliste bei Cloud. Auch verfügbar in Comfy Desktop unter Windows und auf Apple-Silicon-Macs. Beides erfordert ein positives Guthaben an Comfy Credits ([Was es kostet](https://docs.comfy.org/de/agent-tools/in-app-agent#was-es-kostet)).  
**GPU**|  Cloud-GPUs (keine Hardware-Anforderungen)| Ihre lokale GPU| Cloud-GPUs oder Ihre lokale GPU in Comfy Desktop.  
**Modelle**|  Modelle von Comfy Cloud.  
Sie können eigene Modelle importieren.| Lokal auf Ihren Rechner heruntergeladene Modelle.| Comfy-Cloud-Modelle oder Ihre lokalen Modelle in Comfy Desktop.  
**Custom Nodes**|  Die auf Comfy Cloud unterstützten Custom Nodes.| Sie können beliebige Custom Nodes installieren.| Von Cloud unterstützte Nodes oder jeder lokale Node in Comfy Desktop.  
  
Beide MCP-Spalten beschreiben **dasselbe Produkt und dieselbe Seite**. Unter [Comfy MCP](https://docs.comfy.org/de/agent-tools/mcp) erfahren Sie, wie Sie sich entscheiden. Sie können beide gleichzeitig verbinden. Wo die drei Einstiegspunkte liegen: ![Wo die drei Comfy-Einstiegspunkte liegen: 1 die Agent-Schaltfläche in ComfyUI, 2 der Comfy-MCP-Server in der MCP-Konfiguration eines Clients, 3 comfy generate list in einem Terminal](https://mintcdn.com/dripart/PhnRjO6sjGdGlLA6/images/agent_tools/agent_entrypoints.png?fit=max&auto=format&n=PhnRjO6sjGdGlLA6&q=85&s=2304a7e572076dc0655339a988b47df8)

  1. **Comfy Agent** : Die `Agent`-Schaltfläche oben rechts in ComfyUI öffnet den Chat-Bereich neben der Arbeitsfläche. Siehe [Comfy Agent](https://docs.comfy.org/de/agent-tools/in-app-agent).
  2. **Comfy MCP** : Fügen Sie den Comfy-MCP-Server zur MCP-Konfiguration Ihres eigenen Agenten hinzu, zum Beispiel Claude Desktop, Claude Code, Cursor oder Codex. Siehe [Comfy MCP](https://docs.comfy.org/de/agent-tools/mcp).
  3. **Comfy CLI** : Führen Sie `comfy`-Befehle in einem Terminal, einem Skript oder in CI aus, etwa `comfy generate list --partner kling`. Siehe [Comfy CLI](https://docs.comfy.org/de/agent-tools/cli).



* * *

## Was ist MCP?

Das **Model Context Protocol (MCP)** ist ein offener Standard, über den KI-Assistenten mit externen Tools und Diensten über eine standardisierte Schnittstelle interagieren können. Statt dass ein KI-Agent die individuellen API-Formate jedes einzelnen Dienstes kennen muss, bietet MCP eine einheitliche Möglichkeit, Tools bereitzustellen. Wenn Sie einen MCP-Server mit Claude Desktop, Claude Code, Cursor oder Amp verbinden, kann der KI-Assistent:

  * **Bilder generieren** aus Textbeschreibungen
  * **Videos erstellen** aus Text oder Bildern
  * **3D-Modelle generieren** aus Text oder Bildern
  * **Audio und Musik generieren** mit KI-Modellen
  * **Modelle und Vorlagen durchsuchen** , um die richtigen Tools für Ihre Aufgabe zu finden

…und das alles in natürlicher Sprache, ohne API-Aufrufe manuell zu schreiben.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/agent-tools/index.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/agent-tools)

[Comfy MCP](https://docs.comfy.org/de/agent-tools/mcp)
