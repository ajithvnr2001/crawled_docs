---
url: https://docs.comfy.org/de/comfy-cli/getting-started/
title: Erste Schritte mit der Comfy CLI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:52.336861+00:00
---

# Erste Schritte mit der Comfy CLI - ComfyUI

> Source: https://docs.comfy.org/de/comfy-cli/getting-started/

## Auf dieser Seite

Nach oben

  * Überblick
  * CLI installieren
  * Schnelleinrichtung (empfohlen)
  * ComfyUI installieren (lokal)
  * ComfyUI lokal ausführen
  * Comfy Cloud
  * Mit Partner-Nodes generieren
    * Voraussetzungen
    * Erste Generierung
    * Gängige Modelle
    * Modelle entdecken
    * Bildbearbeitung mit Referenzen
    * Videogenerierung (asynchrone Aufträge)
    * JSON-Ausgabe für Skripte
  * Workflows ausführen
  * Mit einer Vorlage starten
  * Workflows direkt bearbeiten
  * Nodes und Modelle entdecken
  * Dateien hochladen und herunterladen
  * Custom Nodes verwalten
  * Modelle verwalten (lokal)
  * JSON-Ausgabe für Skripte und Agenten
  * Agent Skills
  * Mitwirken
  * Analytics



Comfy CLI

# Erste Schritte mit der Comfy CLI

Seite kopierenSeite kopieren

Installieren Sie comfy-cli, richten Sie lokales oder Cloud-Routing ein, generieren Sie mit Partner-Nodes und führen Sie Workflows im Terminal aus.

Seite kopierenSeite kopieren

## Überblick

`comfy-cli` ist ein [Kommandozeilen-Werkzeug](https://github.com/Comfy-Org/comfy-cli), das die Installation und Verwaltung von Comfy vereinfacht und Ihnen skriptbasierten Zugriff mit einem einzigen Befehl auf das gesamte ComfyUI-Ökosystem ermöglicht, lokal oder in der Cloud. Es erfüllt drei Hauptfunktionen:

  1. **Eine lokale ComfyUI-Installation verwalten** : ComfyUI und Custom Nodes installieren, starten, aktualisieren, als Snapshot sichern und bisecten.
  2. **Auf gehostete Partner-Nodes zugreifen** : Bilder, Video, Audio und 3D von Anbietern wie Seedance, Nano Banana (Gemini), Grok, Flux, Ideogram, DALL·E, Recraft, Stability, Kling, Luma, Runway, Pika, Vidu, Hailuo, Moonvalley und anderen mit einzelnen Befehlen generieren.
  3. **Vollständige Workflows auf Comfy Cloud ausführen** : Workflow-Graphen absenden, die kuratierte Vorlagen-Galerie durchsuchen, Workflows per Slot bearbeiten und Aufträge bis zum Abschluss beobachten, ohne lokale GPU.



**Zwei Oberflächen, eine CLI.** Jeder Befehl erkennt automatisch, wo er ausgeführt werden soll. Wenn Sie bei Comfy Cloud angemeldet sind, werden Befehle an die **Cloud** geleitet; andernfalls werden sie auf Ihrem **lokalen** Server ausgeführt. Sie können dies pro Aufruf mit `--where local|cloud`, der Umgebungsvariable `COMFY_WHERE` überschreiben oder mit `comfy set-default --where cloud` dauerhaft festlegen.

## CLI installieren

pip

homebrew
    
    
    pip install comfy-cli
    
    
    
    brew tap Comfy-Org/comfy-cli
    brew install comfy-org/comfy-cli/comfy-cli
    

So erhalten Sie Hinweise zur Shell-Vervollständigung:
    
    
    comfy --install-completion
    

## Schnelleinrichtung (empfohlen)

Neu in den letzten Versionen: ein einziger interaktiver Assistent, der Routing, Authentifizierung und Agent Skills in einem Schritt übernimmt.
    
    
    comfy setup
    

Er führt Sie durch die Auswahl eines Routing-Ziels (lokal oder Cloud), **die Anmeldung über Ihren Browser (OAuth)** , die Wahl eines Projektverzeichnisses und optional die Installation der Agent Skills. Dies ist der empfohlene Weg. Er öffnet die Browser-Anmeldung für Sie, ganz ohne Schlüssel zum Kopieren.
    
    
    comfy setup --where cloud
    

**Nicht interaktiv (nur CI).** Browser-OAuth benötigt eine interaktive Sitzung. Für CI, Devcontainer und skriptgesteuerte Installationen, bei denen kein Browser verfügbar ist, übergeben Sie stattdessen einen API-Schlüssel:
    
    
    comfy setup --where cloud --api-key comfyui-... --non-interactive
    

Flag| Zweck  
---|---  
`--where local|cloud`| Routing-Ziel; überspringt die Abfrage  
`--project-dir`| Verzeichnis für Workflows, Eingänge und Ausgänge  
`--api-key`|  _(Optional)_ Comfy Cloud API-Schlüssel für Headless/CI; impliziert `--where cloud`  
`-y, --non-interactive`| Keine Abfragen. Alles über Flags steuern  
`--skip-skills`| Agent Skills nicht installieren  
`--skip-verify`| Überspringt die Konnektivitätsprüfung  
  
## ComfyUI installieren (lokal)

Erstellen Sie eine virtuelle Umgebung mit Python 3.10 oder neuer.

conda

venv
    
    
    conda create -n comfy-env python=3.11
    conda activate comfy-env
    
    
    
    python3 -m venv comfy-env
    source comfy-env/bin/activate
    

ComfyUI installieren
    
    
    comfy install
    

`comfy install` fragt, welche GPU Sie haben, und installiert den passenden PyTorch-Build. Beantworten Sie den Prompt, oder übergeben Sie für unbeaufsichtigte Installationen ein GPU-Flag:

Plattform| Was `comfy install` installiert| Was Sie noch benötigen  
---|---|---  
NVIDIA| PyTorch mit CUDA-Runtime (pip-Wheel)| Aktueller GPU-Treiber (nicht das vollständige CUDA Toolkit)  
AMD Linux| ROCm-PyTorch-Wheels| ROCm-fähiger AMD-GPU-Treiber/Stack für diese Wheels  
AMD Windows| `torch-directml`| ComfyUI unterstützt DirectML nicht mehr. Installieren Sie stattdessen den ROCm-PyTorch-Build; er erfordert eine AMD GPU der RDNA-2-Generation oder neuer (siehe [Systemanforderungen](https://docs.comfy.org/de/installation/system_requirements))  
Apple Silicon| PyTorch-Nightly-Wheels (CPU-Index; Metal/MPS)| macOS auf Apple Silicon  
Intel Arc| PyTorch-XPU-Wheels| Kompatible Intel Arc GPU / XPU-Stack  
CPU| CPU-PyTorch-Wheels| Keine diskrete GPU erforderlich  
  
## ComfyUI lokal ausführen
    
    
    comfy launch
    

Im Hintergrund ausführen und später stoppen:
    
    
    comfy launch --background
    comfy stop
    

Prüfen Sie, welcher Workspace ausgewählt ist und was installiert ist:
    
    
    comfy which
    comfy env
    

## Comfy Cloud

Führen Sie Workflows und Partner-Nodes auf Comfys gehosteten GPUs aus. Keine lokale Installation erforderlich.
    
    
    comfy cloud login          # Browser-OAuth + PKCE
    comfy cloud whoami         # Anmeldestatus, Authentifizierungsmethode, Basis-URL anzeigen
    comfy cloud logout         # lokale Sitzung leeren
    

Nach der Anmeldung werden Befehle automatisch an die Cloud weitergeleitet. **Browser-OAuth ist der empfohlene Weg.** Keine Schlüssel zu verwalten, und die CLI übernimmt die Token-Aktualisierung für Sie. Um vor der Anmeldung auf eine benutzerdefinierte Umgebung (zum Beispiel eine PR-Vorschau) zu verweisen:
    
    
    comfy cloud set-base-url https://my-preview.comfy.org
    

**Der API-Schlüssel ist optional.** Sie benötigen einen API-Schlüssel nur für Headless- oder CI-Nutzung, bei der eine Browser-Anmeldung nicht möglich ist. Er ist ein Fallback, nicht der Standard:
    
    
    export COMFY_API_KEY=comfyui-...   # oder pro Aufruf --api-key übergeben
    

**Lebensdauer der Sitzung.** Cloud-Sitzungstoken sind kurzlebig (~1h). Die CLI aktualisiert sie bei Bedarf automatisch. Wenn ein Befehl `cloud_unauthorized` meldet, führen Sie `comfy cloud login` erneut aus.

## Mit Partner-Nodes generieren

**`comfy generate` befindet sich in der Beta-Phase.** Flag-Namen, Modell-Aliase und Ausgabeformate können sich ändern. Die zugrunde liegenden Partner-Endpunkte sind stabil. Reichen Sie Feedback im [comfy-cli GitHub-Repo](https://github.com/Comfy-Org/comfy-cli/issues) ein.

Der schnellste Weg, die [Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/overview) von Comfy über ein Terminal oder ein Skript aufzurufen. Es werden dieselben gehosteten Endpunkte wie bei ComfyUI-Workflows angesprochen, jedoch als einzelne CLI-Aufrufe. Ideal für Batch-Aufträge, schnelle Experimente und Automatisierung, bei der ein vollständiger ComfyUI-Node-Graph nicht erforderlich ist.

### Voraussetzungen

  * Eine aktive Comfy Cloud-Sitzung über `comfy cloud login` (Browser-OAuth), **oder** ein [Comfy API-Schlüssel](https://docs.comfy.org/de/development/api-development/getting-an-api-key) (`--api-key` / `COMFY_API_KEY`) für Headless- oder CI-Nutzung
  * [Credits](https://docs.comfy.org/de/interface/credits) auf Ihrem Konto
  * _Optional:_ [Partner-Nodes und Preise pro Aufruf durchsuchen](https://docs.comfy.org/de/tutorials/partner-nodes/pricing)



### Erste Generierung
    
    
    comfy generate flux-pro \
        --prompt "a cat on the moon, cinematic lighting" \
        --width 1024 --height 1024 \
        --download cat.png
    

Die CLI lädt lokale Dateien hoch, reicht die Aufgabe ein, fragt den Status bis zum Abschluss ab und speichert die Ergebnisse.

Ermitteln Sie zuerst die tatsächlichen Parameter eines Modells. Die Flag-Namen unterscheiden sich je nach Modell (zum Beispiel verwendet `flux-ultra` `--width`/`--height`; `seedance` verwendet `--ratio`/`--resolution`/`--duration`). Prüfen Sie dies immer, bevor Sie ein Skript schreiben:
    
    
    comfy generate schema flux-ultra
    

### Gängige Modelle

**Nano Banana (Google Gemini): Text zu Bild und Bearbeitung:**
    
    
    comfy generate nano-banana \
        --prompt "a watercolor of a sleeping fox" \
        --download fox.png
    
    # Bildbearbeitung:
    comfy generate nano-banana \
        --prompt "add a top hat" \
        --image ./cat.png \
        --download edited.png
    
    # Modellvariante angeben:
    comfy generate nano-banana \
        --prompt "neon city skyline" \
        --model gemini-3-pro-image-preview \
        --download city.png
    

**FLUX 1.1 Pro Ultra: hochauflösendes Text zu Bild:**
    
    
    comfy generate flux-ultra \
        --prompt "a purple Victorian house in San Francisco, golden hour" \
        --width 896 --height 1152 --seed 11 \
        --download house.png
    

**Seedance (ByteDance): Text zu Video und Bild zu Video, bis zu 1080p / 12 s:**
    
    
    # Text zu Video:
    comfy generate seedance \
        --prompt "a hummingbird hovering over a flower" \
        --resolution 1080p --duration 5 \
        --download hummingbird.mp4
    
    # Bild zu Video (ein lokales Bild animieren, automatisch hochgeladen):
    comfy generate seedance \
        --model seedance-1-0-pro-250528 \
        --image ./painting.png \
        --ratio 3:4 --resolution 1080p --duration 5 \
        --prompt "the painting gently comes alive, a soft breeze stirs the trees" \
        --download animated.mp4
    

**Grok (xAI): Bilder und Video:**
    
    
    comfy generate grok --prompt "a cyberpunk street market at night" --download street.png
    comfy generate grok-edit --prompt "swap the umbrella for a parasol" --image ./photo.jpg --download out.png
    comfy generate grok-video --prompt "a paper plane gliding through a cathedral" --download flight.mp4
    

### Modelle entdecken
    
    
    comfy generate list                            # Alle Modelle
    comfy generate list --category text-to-video   # Nach Kategorie filtern
    comfy generate list --partner kling            # Nach Partner filtern
    comfy generate schema flux-kontext             # Parameter eines Modells anzeigen
    

### Bildbearbeitung mit Referenzen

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

### Videogenerierung (asynchrone Aufträge)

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
    

### JSON-Ausgabe für Skripte

Geben Sie unverarbeitete API-Antworten für die Pipeline-Integration aus:
    
    
    comfy generate dalle --prompt "a watercolor whale" --json | jq '.data[0].url'
    

Eine vollständige Liste der Befehle, Flags und Modell-Aliase finden Sie in der [Referenz](https://docs.comfy.org/de/comfy-cli/reference).

## Workflows ausführen

Über einzelne Partner-Aufrufe hinaus sendet `comfy run` einen vollständigen ComfyUI-Workflow-Graphen ab. Der Befehl akzeptiert sowohl JSON im API-Format als auch exportiertes JSON im UI-Format (UI-Workflows werden clientseitig in das API-Format umgewandelt) und leitet wie jeder andere Befehl an lokal oder Cloud weiter. Er ist **standardmäßig asynchron**. Er gibt in Millisekunden eine `prompt_id` zurück, während ein Hintergrund-Watcher den Fortschritt verfolgt. Mit `--wait` blockiert der Befehl stattdessen.
    
    
    # Absenden; kehrt sofort mit einer prompt_id zurück
    RES=$(comfy --json run --workflow my_workflow.json)
    PROMPT_ID=$(echo "$RES" | jq -r .data.prompt_id)
    
    # Bis zum Endzustand beobachten, dann Ausgänge einsammeln
    comfy --json jobs watch "$PROMPT_ID" | comfy download
    

Sie bevorzugen einen einzelnen blockierenden Aufruf? Verwenden Sie `--wait`:
    
    
    comfy run --workflow my_workflow.json --wait | comfy download
    

Aufgaben verfolgen und verwalten:
    
    
    comfy jobs ls                 # lokale asynchrone Absendungen + Warteschlange/Verlauf des Servers
    comfy jobs status <prompt_id> # eine Aufgabe
    comfy jobs wait <id1> <id2>   # blockieren, bis ALLE einen Endzustand erreichen
    comfy jobs cancel <prompt_id> # idempotent
    

Validieren Sie, bevor Sie absenden. So erkennen Sie unbekannte Nodes, fehlende Modelle und fehlerhafte Verbindungen, bevor Sie Cloud-Compute verbrauchen:
    
    
    comfy validate --workflow my_workflow.json
    

## Mit einer Vorlage starten

Die kuratierte Galerie `Comfy-Org/workflow_templates` ist der schnellste Weg, um einen bewährten Workflow für eine bestimmte Aufgabe zu erhalten. Sie müssen nicht von Grund auf neu beginnen.
    
    
    comfy templates ls --type image --tag "Text to Image"   # Durchsuchen
    comfy templates show <name>                              # Vollständige Metadaten
    comfy templates fetch <name> --out my.json               # Workflow-JSON abrufen
    

Das heruntergeladene JSON liegt im Frontend-Format vor. `comfy run --where cloud` konvertiert es beim Absenden automatisch in das API-Format.

## Workflows direkt bearbeiten

`comfy workflow` legt die agentenanpassbaren Slots in jedem Workflow im Frontend-Format offen und ermöglicht es Ihnen, sie zu überschreiben. Kein manuelles Bearbeiten der JSON-Datei.
    
    
    comfy workflow slots my.json                 # adressierbare Slots auflisten
    comfy workflow set-slot my.json 6.text="a fox in the snow"
    comfy workflow vary my.json \
        --slot positive.text='["a cat","a dog","a fox"]' \
        --out-dir ./variants                     # N Varianten erzeugen
    

Gespeicherte Workflows auf Comfy Cloud:
    
    
    comfy workflow list                          # Ihre gespeicherten Workflows
    comfy workflow get <id> --out my.json
    comfy workflow save my.json --name "My Flow"
    comfy workflow delete <id>
    

Für komplexe mehrstufige Pipelines können Sie kleine, wiederverwendbare Fragmente zu einem Graphen zusammensetzen:
    
    
    comfy workflow compose blueprints/my_pipeline.yaml -o workflows/my_pipeline.json
    comfy workflow decompose my.json             # umgekehrt: einen Workflow in ein Fragment projizieren
    

## Nodes und Modelle entdecken

Untersuchen Sie alles, was auf dem aufgelösten Backend verfügbar ist. **Nodes:**
    
    
    comfy nodes search "checkpoint"              # unscharfe Suche
    comfy nodes show KSampler                    # vollständiges Schema: Eingänge, Ausgänge, Standardwerte
    comfy nodes ls --produces IMAGE --limit 10   # nach Ausgabetyp filtern
    comfy nodes ls --api-only                    # nur Partner-API-Nodes
    

**Modelle:**
    
    
    comfy models list-folders                    # alle Modellordner
    comfy models search --text "wan2.2" --type lora
    comfy models show wan2.2_vae.safetensors     # vollständige Metadaten
    

## Dateien hochladen und herunterladen
    
    
    comfy upload photo.png video.mp4             # → Eingabeverzeichnis des Servers
    comfy download <prompt_id>                   # → ./outputs/
    

**Die idiomatische Pipe:**
    
    
     comfy run --workflow flux.json --wait | comfy download
    

`comfy download` liest die prompt_id und die Ausgabe-URLs automatisch aus der per Pipe übergebenen Standardeingabe. Kein manuelles Extrahieren von Schlüsseln, kein `jq`.

## Custom Nodes verwalten
    
    
    comfy node install <NODE_NAME>
    

Das Werkzeug verwendet `cm-cli` für die Installation von Custom Nodes. Weitere Informationen finden Sie in der [Dokumentation zu ComfyUI Manager cm-cli](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/cm-cli.md).

## Modelle verwalten (lokal)

Modelle ganz einfach herunterladen:
    
    
    comfy model download --url <url> --relative-path models/checkpoints
    

## JSON-Ausgabe für Skripte und Agenten

Jeder Befehl akzeptiert `--json` und gibt dieselbe Hüllstruktur aus, wodurch die CLI vollständig skriptbar und agentenfreundlich ist:
    
    
    {
      "ok": true,
      "command": "...",
      "version": "1.11.1",
      "where": "local | cloud | null",
      "data": { },
      "error": null
    }
    

Wenn `error` vorhanden ist, lesen Sie `hint` und reagieren Sie entsprechend:
    
    
    comfy --json run --workflow my.json | jq '.error.hint'
    

Die für Agenten ausgelegte Oberfläche ist vollständig selbsterklärend. Geben Sie den gesamten Befehlsbaum, die Ausgabeschemata und die Fehlercodes aus:
    
    
    comfy --json discover
    

## Agent Skills

Installieren Sie die mitgelieferten Comfy-Agent-Skills in Claude Code, Cursor und jedes Tool, das AGENTS.md unterstützt, damit Ihr Coding-Agent die CLI direkt steuern kann:
    
    
    comfy skills install
    comfy skills list      # comfy, comfy-fragments, comfy-debug, comfy-relay, comfy-director
    comfy skills status    # was wo installiert ist
    

Dabei handelt es sich um **mitgelieferte CLI-Skills** , die durch `comfy skills install` installiert werden. Sie sind getrennt vom [Comfy Skills](https://github.com/Comfy-Org/comfy-skills/)-Repository, das das **comfy-cloud** -Plugin für Claude Code für [Comfy Cloud MCP](https://docs.comfy.org/de/agent-tools/mcp) beherbergt.

## Mitwirken

Beiträge sind willkommen. Öffnen Sie Probleme oder senden Sie Pull Requests im [comfy-cli GitHub-Repository](https://github.com/Comfy-Org/comfy-cli/issues) ab. Weitere Details finden Sie im [Dev Guide](https://github.com/Comfy-Org/comfy-cli/blob/main/CONTRIBUTING.md).

## Analytics

Die Nutzungsverfolgung hilft, die CLI zu verbessern. Sie können sie deaktivieren mit:
    
    
    comfy tracking disable
    

Nutzungsverfolgung wieder aktivieren:
    
    
    comfy tracking enable
    

Sie können die Nutzungsverfolgung auch dauerhaft über die Umgebungsvariablen `DO_NOT_TRACK` oder `COMFY_NO_TELEMETRY` abwählen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/comfy-cli/getting-started.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/comfy-cli/getting-started)

[Get workspace usage over time](https://docs.comfy.org/de/api-reference/cloud/billing/get-workspace-usage-over-time)[Befehlsreferenz](https://docs.comfy.org/de/comfy-cli/reference)
