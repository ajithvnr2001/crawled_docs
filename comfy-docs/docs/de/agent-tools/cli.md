---
url: https://docs.comfy.org/de/agent-tools/cli/
title: Comfy CLI: ComfyUI im Terminal ausf\u00fchren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:07.550408+00:00
---

# Comfy CLI: ComfyUI im Terminal ausführen - ComfyUI

> Source: https://docs.comfy.org/de/agent-tools/cli/

## Auf dieser Seite

Nach oben

  * Zusammenspiel mit MCP
  * Was die CLI macht
  * Installieren und einrichten
  * Voraussetzungen für comfy generate
  * Ihre erste Generierung
  * Verfügbare Modelle
  * Nutzungsbeispiele
    * Text zu Bild
    * Bildbearbeitung (Referenzbild)
    * Text zu Video
    * Skripting mit JSON
  * Über comfy generate hinaus
  * Agent-Skills
  * Verwandte Ressourcen
  * Feedback



# Comfy CLI: ComfyUI im Terminal ausführen

Seite kopierenSeite kopieren

ComfyUI im Terminal steuern: lokales ComfyUI, Generate-Aufrufe von Partnern und alle Workflows auf Comfy Cloud. Ergänzt MCP für Skripte, CI und Automatisierung.

Seite kopierenSeite kopieren

[comfy-cli](https://github.com/Comfy-Org/comfy-cli) ist das Kommandozeilenwerkzeug von Comfy. Neben [MCP-Servern](https://docs.comfy.org/de/agent-tools) bietet es Agenten und Entwicklern eine weitere Möglichkeit, Comfy außerhalb der UI zu steuern. Nutzen Sie es für den **Zugriff über Terminal oder Skripte** : Batch-Aufträge, CI-Pipelines, Workflow-Automatisierung und die Kombination mit Coding-Agenten über die mitgelieferten CLI-Skills.

**Kurzreferenz für Agenten.** Diese Seite ist eine gekürzte Übersicht: genug, um sich neben MCP zu orientieren und gängige `comfy generate`-Aufrufe auszuführen. Die **vollständige CLI-Dokumentation** (lokale Installation, `comfy setup`, `comfy run`, Vorlagen, Workflow-Bearbeitung, Erkennung von Nodes und Modellen und mehr) finden Sie unter [Erste Schritte mit Comfy CLI](https://docs.comfy.org/de/comfy-cli/getting-started).

**`comfy generate` befindet sich in der Beta-Phase.** Flag-Namen, Modell-Aliase und Ausgabeformate können sich ändern. Die zugrunde liegenden Partner-Endpunkte sind stabil. Reichen Sie Feedback im [comfy-cli GitHub-Repo](https://github.com/Comfy-Org/comfy-cli/issues) ein.

## Zusammenspiel mit MCP

| Comfy MCP (Cloud)| Comfy CLI  
---|---|---  
**Schnittstelle**|  Chat mit einem MCP-Client (Claude Code, Claude Desktop, …)| Terminalbefehle und Skripte  
**Ideal für**|  Interaktive Agent-Workflows im Chat| Automatisierung, Batch-Läufe, CI, Shell-Pipelines  
**Authentifizierung**|  OAuth in MCP-Clients oder API-Schlüssel (headless)| `comfy cloud login` (OAuth) oder API-Schlüssel (CI)  
**Ausgabe**|  Rückgabe in der Chat-Sitzung| Auf der Festplatte gespeichert (`--download`) oder als JSON (`--json`)  
  
Informationen zur MCP-Einrichtung, zur Installation, zu den Werkzeuglisten und zu den Authentifizierungsmethoden finden Sie unter [Comfy MCP](https://docs.comfy.org/de/agent-tools/mcp).

## Was die CLI macht

  1. **Lokales ComfyUI** : installieren, starten, aktualisieren und Custom Nodes verwalten
  2. **Partner-Generierung** : `comfy generate` für einmalige Bild-, Video-, Audio- und 3D-Aufrufe an die Partner-API
  3. **Cloud-Workflows** : `comfy run`, Vorlagen, Slot-Bearbeitung und Überwachen von Aufgaben auf Comfy Cloud



**Zwei Oberflächen, eine CLI.** Jeder Befehl erkennt automatisch, wo er ausgeführt werden soll. Wenn Sie bei Comfy Cloud angemeldet sind, werden Befehle an die **Cloud** geleitet; andernfalls werden sie auf Ihrem **lokalen** Server ausgeführt. Sie können dies pro Aufruf mit `--where local|cloud`, der Umgebungsvariable `COMFY_WHERE` überschreiben oder mit `comfy set-default --where cloud` dauerhaft festlegen.

## Installieren und einrichten

pip

homebrew
    
    
    pip install comfy-cli
    
    
    
    brew tap Comfy-Org/comfy-cli
    brew install comfy-org/comfy-cli/comfy-cli
    

So erhalten Sie Hinweise zur Shell-Vervollständigung:
    
    
    comfy --install-completion
    
    
    
    comfy setup
    

Verwenden Sie `-y` für nicht-interaktive Installationen in CI oder Skripten. Die vollständige Tabelle der Flags von `comfy setup` finden Sie unter [Comfy CLI – Erste Schritte](https://docs.comfy.org/de/comfy-cli/getting-started#schnelleinrichtung-empfohlen). Melden Sie sich bei Comfy Cloud an:
    
    
    comfy cloud login
    comfy cloud whoami
    

## Voraussetzungen für `comfy generate`

  * Eine aktive Comfy Cloud-Sitzung über `comfy cloud login` (Browser-OAuth), **oder** ein [Comfy API-Schlüssel](https://docs.comfy.org/de/development/api-development/getting-an-api-key) (`--api-key` / `COMFY_API_KEY`) für Headless- oder CI-Nutzung
  * [Credits](https://docs.comfy.org/de/interface/credits) auf Ihrem Konto
  * _Optional:_ [Partner-Nodes und Preise pro Aufruf durchsuchen](https://docs.comfy.org/de/tutorials/partner-nodes/pricing)



## Ihre erste Generierung
    
    
    comfy generate flux-pro \
        --prompt "a cat on the moon, cinematic lighting" \
        --width 1024 --height 1024 \
        --download cat.png
    

Die CLI lädt lokale Dateien hoch, reicht die Aufgabe ein, fragt den Status bis zum Abschluss ab und speichert die Ergebnisse.

## Verfügbare Modelle

`comfy generate` umfasst Partnermodelle für Bild und Video. Finden Sie heraus, welche Modelle in Ihrer CLI-Version verfügbar sind:
    
    
    comfy generate list                            # alle Modelle
    comfy generate list --category text-to-video   # nach Kategorie filtern
    comfy generate list --partner kling            # nach Partner filtern
    comfy generate schema flux-kontext             # Parameter für ein Modell
    

Gängige Aliase sind:

Kategorie| Beispiele  
---|---  
**Bild**| `flux-pro`, `flux-ultra`, `flux-2`, `flux-kontext`, `flux-kontext-max`, `nano-banana`, `grok`, `grok-edit`, `ideogram`, `ideogram-edit`, `dalle`, `dalle-edit`, `recraft`, `runway`  
**Video**| `seedance`, `kling`, `kling-i2v`, `kling-lipsync`, `hailuo`, `pika`, `pika-i2v`, `vidu`, `vidu-i2v`, `vidu-extend`, `grok-video`, `runway-i2v`  
  
Führen Sie `comfy generate list` aus, um die vollständige Liste in Ihrer Umgebung zu erhalten. Version 1.30.0 hat `luma`, `luma-i2v` und `kling-extend` entfernt, weil die Anbieter diese Modelle eingestellt haben. `comfy generate` lehnt sie jetzt mit dem Fehler für unbekannte Modelle ab. Für `comfy generate resume` bleiben sie auflösbar, sodass ein vor der Abschaltung gestarteter Job weiterhin abgeholt werden kann. `moonvalley-t2v` und `moonvalley-i2v` sind ebenfalls eingestellt: Moonvalley hat seine API am 2026-11-30 abgeschaltet, und jeder Aufruf dieser Prompt-Routen wird abgelehnt, obwohl `comfy generate` den Alias noch akzeptiert. Verwenden Sie ein anderes Videomodell.

## Nutzungsbeispiele

### Text zu Bild
    
    
    comfy generate nano-banana \
        --prompt "a watercolor of a sleeping fox" \
        --download fox.png
    

### Bildbearbeitung (Referenzbild)

Übergeben Sie lokale Dateipfade. Die CLI lädt über Comfys Storage-Endpunkt hoch oder kodiert die Datei bei Bedarf als Base64:
    
    
    comfy generate nano-banana \
        --prompt "add a top hat" \
        --image ./cat.png \
        --download edited.png
    
    comfy generate flux-kontext \
        --prompt "add a top hat and a monocle" \
        --input_image ./photo.jpg \
        --download out.png
    
    comfy generate ideogram-edit \
        --image cat.png --mask mask.png \
        --prompt "add sunglasses" \
        --rendering_speed TURBO \
        --download edited.png
    

Einmal hochladen und über mehrere Aufrufe hinweg wiederverwenden:
    
    
    comfy generate upload ./photo.jpg     # gibt eine signierte URL aus
    

Hochgeladene Referenz-Assets werden nach **24 Stunden** automatisch gelöscht. Sie werden in von Comfy verwaltetem GCS mit signierten URLs gespeichert. Bei lang laufenden Pipelines laden Sie sie vor jeder Aufgabe erneut hoch. Details finden Sie in der [Referenz](https://docs.comfy.org/de/comfy-cli/reference).

### Text zu Video

Video-Jobs laufen asynchron. Die CLI blockiert und fragt standardmäßig ab:
    
    
    comfy generate seedance \
        --prompt "a hummingbird hovering over a flower" \
        --resolution 1080p --duration 5 \
        --download hummingbird.mp4
    
    comfy generate kling \
        --prompt "a paper boat drifting on a river at dusk" \
        --duration 5 \
        --download boat.mp4
    

Mit `--async` kehren Sie sofort zurück und setzen den Job später fort:
    
    
    comfy generate luma --prompt "neon koi swimming through clouds" --aspect_ratio 16:9 --async
    # gibt eine Job-ID aus; fortsetzen mit:
    comfy generate resume luma <job_id> --download out.mp4
    

### Skripting mit JSON
    
    
    comfy generate dalle --prompt "a watercolor whale" --json | jq '.data[0].url'
    

## Über `comfy generate` hinaus

Alles oben ist die auf Agenten ausgerichtete Zusammenfassung. Der vollständige Leitfaden führt durch jeden Befehl im Detail:

  * `comfy run`, `comfy jobs` und `comfy workflow validate` für vollständige Workflows
  * `comfy templates` und `comfy workflow` zum Bearbeiten von Slots
  * `comfy nodes` / `comfy model` zum Entdecken
  * `--json`-Envelopes und `comfy --json discover` für Agenten

`comfy validate` und `comfy models` sind veraltete Aliase von `comfy workflow validate` und `comfy model`. → [Comfy CLI Erste Schritte](https://docs.comfy.org/de/comfy-cli/getting-started) (vollständige Dokumentation)

## Agent-Skills

Installieren Sie die mitgelieferten Comfy-Agent-Skills in Claude Code, Cursor und jedes Tool, das AGENTS.md unterstützt, damit Ihr Coding-Agent die CLI direkt steuern kann:
    
    
    comfy skills install
    comfy skills list      # comfy, comfy-fragments, comfy-debug, comfy-relay, comfy-director
    comfy skills status    # was wo installiert ist
    

Dabei handelt es sich um **mitgelieferte CLI-Skills** , die durch `comfy skills install` installiert werden. Sie sind getrennt vom [Comfy Skills](https://github.com/Comfy-Org/comfy-skills/)-Repository, das das **comfy-cloud** -Plugin für Claude Code für [Comfy Cloud MCP](https://docs.comfy.org/de/agent-tools/mcp) beherbergt.

## Verwandte Ressourcen

Ressource| Wofür sie gedacht ist  
---|---  
[Erste Schritte mit der Comfy CLI](https://docs.comfy.org/de/comfy-cli/getting-started)| **Vollständiger** Installationsleitfaden und Durchlauf aller Befehle  
[Comfy CLI-Referenz](https://docs.comfy.org/de/comfy-cli/reference)| Befehle, Flags und Modell-Aliase  
[Comfy MCP](https://docs.comfy.org/de/agent-tools/mcp)| Agents über MCP für chatgesteuerte Generierung verbinden  
[comfy-cli auf GitHub](https://github.com/Comfy-Org/comfy-cli)| Quell-Repository, Probleme und aktuelles Verhalten  
  
## Feedback

  * **GitHub** : [Probleme mit comfy-cli](https://github.com/Comfy-Org/comfy-cli/issues)
  * **Discord** : [#comfy-mcp-and-cli](https://discord.gg/xWJn6nhE3R)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/agent-tools/cli.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/agent-tools/cli)

[Comfy MCP](https://docs.comfy.org/de/agent-tools/mcp)[Übersicht](https://docs.comfy.org/de/agent-tools/in-app-agent)
