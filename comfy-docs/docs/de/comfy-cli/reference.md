---
url: https://docs.comfy.org/de/comfy-cli/reference/
title: Referenz f\u00fcr Comfy CLI-Befehle - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:15.448119+00:00
---

# Referenz für Comfy CLI-Befehle - ComfyUI

> Source: https://docs.comfy.org/de/comfy-cli/reference/

## Auf dieser Seite

Nach oben

  * CLI
  * Befehle
    * help
    * install
    * update
    * outdated
    * run
    * upload
    * download
    * run-cli
    * system-stats
    * free
    * stop
    * launch
    * logs
    * setup
    * set-default
    * which
    * discover
    * env
    * feedback
    * standalone
    * generate
    * run-template
    * preview
    * model
    * node
    * nodes
    * extension
    * templates
    * knowledge
    * workflow
    * manager
    * pr-cache
    * code-search
    * code-search-context
    * tracking
    * cloud
    * auth
    * jobs
    * build
    * deploy
    * project
    * assets
    * agent
    * skills
  * Generieren (Partner-Nodes) - Beta
    * list
    * schema
    * refresh
    * upload
    * resume
    * consent
    * Modell-Aliase (Auswahl)
  * Nodes
    * save-snapshot
    * restore-snapshot
    * restore-dependencies
    * update-cache
    * show
    * simple-show
    * install
    * reinstall
    * uv-sync
    * uninstall
    * update
    * disable
    * enable
    * fix
    * install-deps
    * deps-in-workflow
    * deps
    * validate
    * publish
    * init
    * pack
    * scaffold
    * bisect
    * start
    * good
    * bad
    * reset
  * Modelle
    * download
    * download-status
    * downloads
    * download-cancel
    * remove
    * list
    * list-folders
    * list-folder
    * search
    * show
    * upload



Comfy CLI

# Referenz für Comfy CLI-Befehle

Seite kopierenSeite kopieren

Vollständige Befehlsreferenz zur Comfy CLI: alle Befehle der obersten Ebene, Partner-Modell-Generierung, Node-Verwaltung und Modell-Downloads im Terminal.

Seite kopierenSeite kopieren

# CLI

## Befehle

**Verwendung** :
    
    
    $ comfy [OPTIONS] COMMAND [ARGS]...
    

Befehle auf oberster Ebene. `comfy generate`, `comfy node` und `comfy model` haben eigene Abschnitte weiter unten. **Optionen** :

  * `--workspace TEXT`: Pfad zum ComfyUI-Workspace
  * `--recent` / `--no-recent`: Aus dem zuletzt verwendeten Pfad ausführen
  * `--here` / `--no-here`: Aus dem aktuellen Pfad ausführen
  * `--skip-prompt` / `--no-skip-prompt`: Benutzer nicht nach Eingaben fragen, Standardoptionen verwenden
  * `--version` / `-v`: Version ausgeben und beenden
  * `--json`: Gibt eine strukturierte JSON-Hülle auf stdout aus. Nebenmeldungen gehen an stderr.
  * `--json-stream`: Gibt ein NDJSON-Ereignis pro Zeile aus; die letzte Zeile ist die Hülle.
  * `--no-json`: Erzwingt eine lesbare Ausgabe, auch wenn die automatische Erkennung JSON wählen würde.
  * `--help-json`: Gibt maschinenlesbare Hilfe für die gesamte CLI aus und beendet.
  * `--where TEXT`: Routing-Modus für diesen Aufruf: ‘local’ oder ‘cloud’. Überschreibt COMFY_WHERE und den gespeicherten Standard (`comfy set-default --where`). Unterbefehle übernehmen dies: keine Notwendigkeit, es bei jedem einzelnen zu wiederholen.
  * `--install-completion`: Installiert die Vervollständigung für die aktuelle Shell.
  * `--show-completion`: Zeigt die Vervollständigung für die aktuelle Shell, zum Kopieren oder Anpassen der Installation.
  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `help`: Hilfe für Befehle anzeigen
  * `install`: ComfyUI und ComfyUI-Manager herunterladen und installieren
  * `update`: Die ComfyUI-Umgebung aktualisieren: `all`, `comfy` oder `cli`.
  * `outdated`: Meldet installierte vs. neueste Versionen für den ComfyUI-Kern und Custom-Node-Pakete (schreibgeschützt).
  * `run`: Einen API-Workflow ausführen.
  * `upload`: Dateien in das Eingabeverzeichnis des ComfyUI-Servers hochladen.
  * `download`: Ausgänge eines abgeschlossenen Jobs herunterladen.
  * `run-cli`: Die CLI-Oberfläche in Echtzeit mit einem winzigen Workflow ohne Modell durchgehen.
  * `system-stats`: ComfyUI-Systemstatistiken anzeigen: VRAM pro Gerät + System-RAM/Version (GET /system_stats).
  * `free`: ComfyUI bitten, Modelle zu entladen / den Executor-Cache freizugeben (POST /free).
  * `stop`: ComfyUI im Hintergrund stoppen.
  * `launch`: ComfyUI starten, optional im Hintergrund, mit durchgereichten zusätzlichen Argumenten.
  * `logs`: Ein aufgezeichnetes ComfyUI-Log anzeigen (von `comfy launch --background` oder aus dem eigenen Logfile von ComfyUI-Manager).
  * `setup`: Interaktiver Einrichtungsassistent: Routing, Authentifizierung und Agent-Skills in einem Schritt.
  * `set-default`: Standards speichern: ComfyUI-Workspace-Pfad und/oder `--where`-Modus.
  * `which`: Zeigt, welches ComfyUI ausgewählt ist.
  * `discover`: Gibt eine selbstbeschreibende Oberfläche (Befehle, Schemas, Fehlercodes) für Agents aus.
  * `env`: Aktuelle Umgebungsvariablen ausgeben.
  * `feedback`: Feedback zum Comfy-CLI-Tool geben.
  * `standalone`: Einen eigenständigen Python-Interpreter und Abhängigkeiten basierend auf einem vorhandenen ComfyUI-Workspace herunterladen.
  * `generate`: Bilder über ComfyUI-Partner-Nodes generieren (Flux, Ideogram, DALL·E, Recraft, Reve, …).
  * `run-template`: Eine Galerie-Vorlage abrufen, ihre parametrisierten Eingaben (—param KEY=VALUE) ausfüllen und sie auf dem lokalen ComfyUI bis zum Abschluss ausführen.
  * `preview`: Ein vorschaubares PNG aus einer Mediendatei rendern (Bild → Thumbnail, Video → Kontaktabzug, Audio → Wellenform).
  * `model`: Modelle verwalten: lokale Dateien auf der Festplatte plus Backend-/Cloud-Erkennung.
  * `node`: Custom Nodes verwalten.
  * `nodes`: ComfyUI-Node-Klassen untersuchen (Eingänge, Ausgänge, Kategorien).
  * `extension`: Den Frontend-Code eines Custom-Node-Pakets aus- oder einschalten (kein Neustart; Seite neu laden).
  * `templates`: Die Comfy-Galerie der Workflow-Vorlagen durchsuchen.
  * `knowledge`: Das kuratierte Modellwissen-Paket prüfen: Status, einen Alias auflösen, sortierte Empfehlungen pro Fähigkeit.
  * `workflow`: Slot-basiertes Bearbeiten von ComfyUI-Workflows im Frontend-Format.
  * `manager`: ComfyUI-Manager aktivieren/deaktivieren und konfigurieren (Lifecycle, nicht Updates).
  * `pr-cache`: PR-Cache verwalten.
  * `code-search`: Code in ComfyUI-Repositories durchsuchen.
  * `code-search-context`: Einen begrenzten Bereich aus einem angehefteten code-search-Ergebnis lesen.
  * `tracking`: Einstellungen für das Analytics-Tracking verwalten.
  * `cloud`: Comfy Cloud: anmelden, Befehle weiterleiten, Sitzung prüfen.
  * `auth`: API-Tokens für Modell-Hosts verwalten (Civitai, Hugging Face).
  * `jobs`: ComfyUI-Prompts auflisten, prüfen und live verfolgen.
  * `build`: Eine lokale ComfyUI-Umgebung in einen serverlosen Build verpacken.
  * `deploy`: Serverlose Deployments erstellen und verwalten.
  * `project`: Projektkonventionen: init und status.
  * `assets`: Projekt-Assets an das Ausführungsziel (lokal oder Cloud) übertragen und im Lock verfolgen.
  * `agent`: Der lokale comfy-Agent: worauf er zugreifen darf und wie Sie ihm mehr Zugriff geben.
  * `skills`: Die comfy-Agent-Skills in Claude Code, Cursor, Aider und jedes AGENTS.md-fähige Tool installieren.



### `help`

Hilfe für Befehle anzeigen **Verwendung** :
    
    
    $ comfy help [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `install`

ComfyUI und ComfyUI-Manager herunterladen und installieren **Verwendung** :
    
    
    $ comfy install [OPTIONS]
    

**Optionen** :

  * `--url TEXT`: URL oder lokaler Pfad zum ComfyUI-Core-Git-Repo, das installiert werden soll. Optional kann eine bestimmte Verzweigung mit einer setuptools-ähnlichen Syntax angegeben werden, z. B. <https://foo.git@bar>
  * `--version TEXT`: Geben Sie die zu installierende Version von ComfyUI an. Standard ist nightly, also der neueste Commit auf der master-Verzweigung. Weitere Optionen: latest, die neueste stabile Version. Oder eine konkrete Versionsnummer, z. B. 0.2.0
  * `--restore` / `--no-restore`: Abhängigkeiten für ein installiertes ComfyUI wiederherstellen, falls sie nicht installiert sind
  * `--skip-manager` / `--no-skip-manager`: Die Installation der Manager-Komponente überspringen
  * `--skip-torch-or-directml` / `--no-skip-torch-or-directml`: Die Installation von PyTorch oder DirectML überspringen
  * `--skip-requirement` / `--no-skip-requirement`: Die Installation von requirements.txt überspringen
  * `--nvidia` / `--no-nvidia`: Für Nvidia-GPU installieren
  * `--cuda-version CHOICE`: Einer der Werte `13.0`, `12.9`, `12.8`, `12.6`, `12.4`, `12.1`, `11.8`.
  * `--rocm-version CHOICE`: Einer der Werte `7.2`, `7.1`, `7.0`, `6.3`, `6.2`, `6.1`. [default: 7.2]
  * `--amd` / `--no-amd`: Für AMD-GPU installieren
  * `--m-series` / `--no-m-series`: Für Mac-M-Series-GPU installieren
  * `--cpu` / `--no-cpu`: Für CPU installieren
  * `--commit TEXT`: Commit-Hash für ComfyUI angeben
  * `--fast-deps`: uv statt pip für die Auflösung der Abhängigkeiten verwenden (integrierter Resolver von comfy-cli)
  * `--pr TEXT`: Aus einem bestimmten PR installieren. Unterstützte Formate: username:branch, #123 oder PR-URL
  * `--help`: Diese Meldung anzeigen und beenden.



### `update`

ComfyUI Environment [all|comfy|cli] aktualisieren. Um Custom Nodes zu aktualisieren, verwenden Sie `comfy node update`. **Verwendung** :
    
    
    $ comfy update [OPTIONS] [TARGET]
    

**Argumente** :

  * `TARGET`: [all|comfy|cli]

**Optionen** :

  * `--version TEXT`: Den vorhandenen ComfyUI-Workspace auf eine bestimmte Version umstellen, statt die aktuelle Verzweigung zu pullen. Akzeptiert ‘nightly’ (die Standard-Verzweigung), ‘latest’ (neueste stabile Version) oder eine Versionsnummer wie 0.3.0. Nur für das Ziel ‘comfy’ gültig. Nicht committete Änderungen werden zuerst gestasht und nie automatisch gepoppt; eine Versionsnummer checkt ein Tag aus und hinterlässt einen detached HEAD: mit —version nightly geht es wieder vorwärts. Abhängigkeiten werden aus requirements.txt neu installiert; torch bleibt unverändert.
  * `--no-stash`: Mit —version die Umstellung verweigern, wenn der ComfyUI-Workspace nicht committete Änderungen enthält, statt sie zu stashen.
  * `--exit-on-fail`: Bei Fehler beenden. Betrifft nur das Ziel ‘all’: ohne diese Option wird ein fehlgeschlagenes Custom-Node-Update ausgegeben, der Befehl endet aber trotzdem mit Exit-Code 0. Die Ziele ‘comfy’ und ‘cli’ enden bei Fehlern bereits mit einem von Null verschiedenen Exit-Code.
  * `--help`: Diese Meldung anzeigen und beenden.



### `outdated`

Meldet die installierten und die neuesten Versionen von ComfyUI-Core und Custom-Node-Paketen (schreibgeschützt). **Verwendung** :
    
    
    $ comfy outdated [OPTIONS]
    

**Optionen** :

  * `--refresh`: Den 1h-Cache für die neuesten Versionen umgehen und das Netzwerk erneut abfragen.
  * `--help`: Diese Meldung anzeigen und beenden.



### `run`

Einen API-Workflow ausführen. Sendet standardmäßig und kehrt sofort zurück; mit —wait wird blockiert. **Verwendung** :
    
    
    $ comfy run [OPTIONS]
    

**Optionen** :

  * `--workflow TEXT`: Pfad zur Workflow-JSON-Datei. Sowohl das ComfyUI-API-Format als auch das exportierte UI-Format werden akzeptiert; UI-Workflows werden clientseitig in das API-Format konvertiert. Optional: Lassen Sie die Option weg und übergeben Sie —prompt, um den mitgelieferten Standard-text2img-Workflow auszuführen.
  * `--prompt TEXT`: Positiver Text-Prompt für den mitgelieferten Standard-text2img-Workflow (wird verwendet, wenn —workflow weggelassen wird). Kann nicht mit —workflow kombiniert werden. Der mitgelieferte Graph bevorzugt einen SD1.5-Checkpoint (v1-5-pruned-emaonly-fp16.safetensors); wenn das Ziel diesen nicht hat, wird ein installierter Checkpoint eingesetzt und gemeldet. Legen Sie Ihren eigenen mit `--set checkpoint=<name>` fest.
  * `--set TEXT`: Ein Feld im mitgelieferten Standard-Workflow überschreiben, wiederholbar. Form: alias=VALUE (checkpoint/negative/seed/steps/cfg/width/height/…) oder NODE_ID.field=VALUE (z. B. 4.ckpt_name=model.safetensors). Kann nicht mit —workflow kombiniert werden.
  * `--wait`: Blockieren, bis der Workflow abgeschlossen ist (altes Standardverhalten). Ohne diese Option sendet der Befehl und beendet sich.
  * `--notify` / `--no-notify`: Eine Desktop-Benachrichtigung auslösen, wenn ein Hintergrund-Job abgeschlossen ist. Standard: an für Menschen, aus für Agenten.
  * `--verbose` / `--no-verbose`: Aktiviert die ausführliche Ausgabe des Ausführungsprozesses. [default: no-verbose]
  * `--host TEXT`: Die IP bzw. der Hostname, unter der die ComfyUI-Instanz läuft, z. B. 127.0.0.1 oder localhost.
  * `--port INTEGER`: Der Port, unter dem die ComfyUI-Instanz läuft, z. B. 8188.
  * `--timeout INTEGER`: Zeitlimit pro Ereignis in Sekunden: bricht ab, wenn der Server so lange keine Rückmeldung gibt (gemessen an der Wanduhr, greift also auch noch, nachdem der Rechner aus dem Ruhezustand aufgewacht ist). Begrenzt außerdem den HTTP-Connect, das POST an /prompt und den WebSocket-Handshake. KEIN Wanduhr-Zeitlimit für die Ausführung: Ein Workflow, der Fortschrittsereignisse schneller als das Zeitlimit streamt, kann unbegrenzt laufen. Verhindern Sie bei langen lokalen Batches den Ruhezustand mit `caffeinate` (macOS). [default: 120]
  * `--where TEXT`: Routing-Ziel: ‘local’ oder ‘cloud’.
  * `--api-key TEXT`: Comfy API-Schlüssel für API-Nodes (Partner-Nodes). Wird als extra_data.api_key_comfy_org in den Body der Anfrage an POST /prompt eingebettet. Für Skripte bevorzugen Sie die Umgebungsvariable COMFY_API_KEY, damit das Secret nicht in der Shell-Historie landet.
  * `--json`: NDJSON-Ereignisse nach stdout streamen statt menschenlesbarer Ausgabe: ein Objekt `{"schema": "event/1", "type": ...}` pro Zeile, mit einer abschließenden Zeile `type: "envelope"`, die ok/error trägt. Gleicher Dialekt wie das globale Flag —json-stream; siehe docs/json-output.md für die Ereignisreferenz und den Stabilitätsvertrag. In diesem Modus hat —verbose keine Wirkung und der Rich-Fortschritt wird unterdrückt. Als Workflow-Eingabe wird sowohl JSON im API- als auch im UI-Format akzeptiert (UI-Eingabe löst ein `converted`-Ereignis vor `queued` aus). Der konvertierte Workflow-Graph wird immer als `prompt_preview`-Ereignis vor `queued` ausgegeben, sodass Agenten eine vollständige Prüfspur dessen haben, was die CLI gesendet hat.
  * `--print-prompt`: Den Workflow-Graph im API-Format ausgeben, der an /prompt gesendet WÜRDE, und beenden. Es wird kein POST gesendet und nichts ausgeführt. Bei Eingabe im UI-Format wird der Workflow zuerst konvertiert (erfordert ein erreichbares ComfyUI für /object_info); API-Eingaben werden unverändert ausgegeben, ohne den Server zu kontaktieren. Im —json-Modus wird ein `prompt_preview`-Ereignis ausgegeben; andernfalls wird die Ausgabe formatiert nach stdout geschrieben.
  * `--workflow-id TEXT`: ID der Cloud-Workflow-Entität, mit der dieser Lauf verknüpft werden soll (aktiviert das automatische Speichern des Entwurfs beim Lauf).
  * `--no-watch`: Den abgekoppelten Hintergrund-Watcher-Subprozess für nicht blockierende Läufe unterdrücken (entspricht dem Setzen von COMFY_NO_WATCH=1). Agentische Aufrufer mit eigener Warteschleife für Jobs brauchen keinen zweiten Prozess, der im Hintergrund pollt; dieser hält nur Anmeldedaten fest, nachdem der Elternprozess beendet ist.
  * `--allow-spend`: Der Ausführung von Partner-API-Nodes (kostenpflichtig) zustimmen, die Comfy-Credits verbrauchen. Erforderlich für Workflows, die Partner-Nodes einbetten, wenn nicht interaktiv bestätigt wird.
  * `--output-node-ids TEXT`: Kommagetrennte IDs der auszuführenden Ausgabe-Nodes (z. B. 9,12; wiederholbar); nur sie und die Nodes, von denen sie abhängen, werden ausgeführt, der Rest des Graphen wird übersprungen. Die IDs sind die Node-IDs des Graphen im API-Format und müssen Ausgabe-Nodes sein. Wird als partial_execution_targets an /prompt gesendet. Weglassen, um den gesamten Graphen auszuführen.
  * `--client-id TEXT`: Nur lokal: als diese bereits verbundene WebSocket-clientId senden statt als eine neue. ComfyUI sendet die Ausführungsereignisse eines Prompts nur an den Socket, der ihn gesendet hat; daher bewirkt die Übergabe der clientId eines Browser-Tabs, dass dieser Tab Node-Hervorhebungen, Fortschritt und Ausgaben für einen Lauf anzeigt, den er nicht gestartet hat. Dieser Aufruf kann den Lauf dann nicht selbst überwachen und lässt sich daher nicht mit —wait kombinieren.
  * `--help`: Diese Meldung anzeigen und beenden.



### `upload`

Dateien in das Eingabeverzeichnis des ComfyUI-Servers hochladen. **Nutzung** :
    
    
    $ comfy upload [OPTIONS] FILES
    

**Argumente** :

  * `FILES`: Lokale Dateipfade zum Hochladen. [erforderlich]

**Optionen** :

  * `--where TEXT`: Routing-Ziel: ‘local’ oder ‘cloud’.
  * `--overwrite` / `--no-overwrite`: Vorhandene Dateien auf dem Server überschreiben. [Standard: overwrite]
  * `--host TEXT`: Server-Host (standardmäßig COMFY_LOCAL_URL oder 127.0.0.1). Nur für lokale Ziele.
  * `--port INTEGER`: Server-Port (standardmäßig COMFY_LOCAL_URL oder 8188). Nur für lokale Ziele.
  * `--help`: Diese Meldung anzeigen und beenden.



### `download`

Ausgaben einer abgeschlossenen Aufgabe herunterladen. Liest prompt_id aus dem Argument oder aus per Pipe übergebenem stdin. **Nutzung** :
    
    
    $ comfy download [OPTIONS] [PROMPT_ID]
    

**Argumente** :

  * `PROMPT_ID`: Prompt-ID, deren Ausgaben heruntergeladen werden sollen. Weglassen, um sie aus per Pipe übergebenem stdin zu lesen.

**Optionen** :

  * `--out-dir TEXT` / `-o`: Verzeichnis zum Speichern der Ausgaben. [Standard: ./outputs]
  * `--where TEXT`: Routing-Ziel: ‘local’ oder ‘cloud’.
  * `--url-only`: Ausgabe-URLs ausgeben, ohne Dateien herunterzuladen. Nützlich für Agenten, die URLs an andere Tools weitergeben.
  * `--help`: Diese Meldung anzeigen und beenden.



### `run-cli`

Die CLI-Oberfläche in Echtzeit mit einem winzigen Workflow ohne Modell durchgehen. **Nutzung** :
    
    
    $ comfy run-cli [OPTIONS]
    

**Optionen** :

  * `--pause-seconds FLOAT`: Sekunden Pause zwischen den Schritten für bessere Lesbarkeit. Verwenden Sie 0 für schnelle Läufe bzw. CI-Läufe. [Standard: 3.0]
  * `--no-pause`: Entspricht —pause-seconds 0.
  * `--show-agent` / `--no-show-agent`: Zusätzlich die —json-Hülle anzeigen, die ein Agent für jeden Befehl auswerten würde. Standardmäßig aktiviert. [Standard: show-agent]
  * `--no-cleanup`: Die temporäre Demo-Workflow-Datei nach dem Lauf behalten.
  * `--help`: Diese Meldung anzeigen und beenden.



### `system-stats`

ComfyUI-Systemstatistiken anzeigen: VRAM pro Gerät + System-RAM/Version (GET /system_stats). **Nutzung** :
    
    
    $ comfy system-stats [OPTIONS]
    

**Optionen** :

  * `--where TEXT`: Routing-Ziel: ‘local’ (Standard) oder ‘cloud’.
  * `--help`: Diese Meldung anzeigen und beenden.



### `free`

ComfyUI auffordern, Modelle zu entladen bzw. den Executor-Cache freizugeben (POST /free). Wird bei der nächsten Iteration des Workers wirksam: unterbricht niemals eine laufende Aufgabe. **Nutzung** :
    
    
    $ comfy free [OPTIONS]
    

**Optionen** :

  * `--unload-models` / `--no-unload-models`: Alle Modelle aus dem VRAM entladen. [Standard: unload-models]
  * `--free-memory`: Setzt zusätzlich den Executor-Cache zurück; impliziert serverseitig —unload-models.
  * `--where TEXT`: Routing-Ziel: ‘local’ (Standard) oder ‘cloud’.
  * `--help`: Diese Meldung anzeigen und beenden.



### `stop`

ComfyUI im Hintergrund stoppen. Verwenden Sie —port, um eine nicht verwaltete lokale ComfyUI-Instanz zu stoppen, die diese CLI nicht gestartet hat. **Nutzung** :
    
    
    $ comfy stop [OPTIONS]
    

**Optionen** :

  * `--port INT RANGE`: Stoppt jede lokale ComfyUI-Instanz, die auf diesem Port lauscht, auch wenn diese CLI sie nicht gestartet hat. Verweigert alles, was nicht eindeutig als ComfyUI identifiziert werden kann.
  * `--dry-run`: Meldet den Prozess, der gestoppt würde, und beendet mit 0, ohne ihn zu stoppen.
  * `--help`: Diese Meldung anzeigen und beenden.



### `launch`

ComfyUI starten, optional im Hintergrund, mit zusätzlichen Argumenten, die an ComfyUI weitergegeben werden. **Verwendung** :
    
    
    $ comfy launch [OPTIONS] [EXTRA]...
    

**Argumente** :

  * `EXTRA`

**Optionen** :

  * `--background` / `--no-background`: ComfyUI im Hintergrund starten [default: no-background]
  * `--frontend-pr TEXT`: Einen bestimmten Frontend-PR verwenden. Unterstützte Formate: username:branch, #123 oder PR-URL
  * `--help`: Diese Meldung anzeigen und beenden.



### `logs`

Ein aufgezeichnetes ComfyUI-Log anzeigen (aus `comfy launch --background` oder aus der eigenen Logdatei von ComfyUI-Manager). **Verwendung** :
    
    
    $ comfy logs [OPTIONS]
    

**Optionen** :

  * `--tail INTEGER`: Anzahl der anzuzeigenden letzten Logzeilen (bei JSON-Nutzlasten begrenzt). [default: 200]
  * `--where TEXT`: Routing-Ziel. Nur ‘local’ wird unterstützt.
  * `--port INTEGER`: Log für diesen Port anzeigen, anstatt automatisch aufzulösen (fällt auf user/comfyui.log zurück; dorthin schreibt ein Server, der ohne explizites —port gestartet wurde).
  * `--help`: Diese Meldung anzeigen und beenden.



### `setup`

Interaktiver Einrichtungsassistent: Routing, Authentifizierung und Agent-Skills in einem Schritt. **Verwendung** :
    
    
    $ comfy setup [OPTIONS]
    

**Optionen** :

  * `--where TEXT`: Routing-Ziel: ‘local’ oder ‘cloud’. Überspringt die interaktive Abfrage.
  * `--api-key TEXT`: Comfy Cloud API-Schlüssel. Impliziert —where cloud.
  * `--project-dir TEXT`: Projektverzeichnis für Workflows, Eingänge und Ausgänge.
  * `--non-interactive` / `-y`: Keine Abfragen: Alle Entscheidungen über Flags treffen. Für CI, Devcontainer und skriptgesteuerte Installationen.
  * `--skip-skills`: Installation von Agent-Skills überspringen.
  * `--skip-verify`: Konnektivitätsprüfung überspringen.
  * `--help`: Diese Meldung anzeigen und beenden.



### `set-default`

Standardwerte dauerhaft speichern: ComfyUI-Workspace-Pfad und/oder `--where`-Modus. **Verwendung** :
    
    
    $ comfy set-default [OPTIONS] [WORKSPACE_PATH]
    

**Argumente** :

  * `WORKSPACE_PATH`: Pfad zum ComfyUI-Workspace (optional: übergeben, um den Standard-Workspace festzulegen).

**Optionen** :

  * `--launch-extras TEXT`: Zusätzliche Optionen, die an `comfy launch` weitergegeben werden.
  * `--where TEXT`: Den standardmäßigen Routing-Modus dauerhaft speichern: ‘local’ oder ‘cloud’. Sobald festgelegt, berücksichtigt jeder Befehl ihn ohne ein Flag pro Aufruf.
  * `--clear-where`: Das gespeicherte —where löschen, damit Befehle auf Umgebungsvariablen bzw. den lokalen Standard zurückfallen.
  * `--help`: Diese Meldung anzeigen und beenden.



### `which`

Anzeigen, welches ComfyUI ausgewählt ist. **Verwendung** :
    
    
    $ comfy which [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `discover`

Eine selbstbeschreibende Oberfläche (Befehle, Schemas, Fehlercodes) für Agents ausgeben. **Verwendung** :
    
    
    $ comfy discover [OPTIONS]
    

**Optionen** :

  * `--schemas-only`: Nur das Schema-Bundle ausgeben und den Befehlsbaum weglassen.
  * `--help`: Diese Meldung anzeigen und beenden.



### `env`

Aktuelle Umgebungsvariablen ausgeben. **Verwendung** :
    
    
    $ comfy env [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `feedback`

Feedback zum Comfy CLI-Tool geben. Übergeben Sie es inline, um es in einem Schritt zu senden. **Verwendung** :
    
    
    $ comfy feedback [OPTIONS] [MESSAGE]
    

**Argumente** :

  * `MESSAGE`: Ihr Feedback, z. B. comfy feedback “run is great but jobs watch needs an ETA”. Auslassen (nur interaktiv), um einige kurze Fragen zu beantworten.

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `standalone`

Einen eigenständigen Python-Interpreter und Abhängigkeiten basierend auf einem vorhandenen ComfyUI-Workspace herunterladen. Dies bündelt einen Interpreter; ComfyUI oder Custom Nodes werden dabei nicht aktualisiert. **Verwendung** :
    
    
    $ comfy standalone [OPTIONS]
    

**Optionen** :

  * `--cli-spec TEXT`: Requirement-Spezifikation im setuptools-Stil, die auf eine Instanz von comfy-cli verweist
  * `--pack-wheels` / `--no-pack-wheels`: Requirement-Wheels beim Erstellen des Standalone-Bundles in das Archiv packen
  * `--platform CHOICE`: Standalone-Python für die angegebene Plattform erstellen
  * `--proc CHOICE`: Standalone-Python für den angegebenen Prozessor erstellen
  * `--rehydrate` / `--no-rehydrate`: Standalone-Python für CPU erstellen
  * `--help`: Diese Meldung anzeigen und beenden.



### `generate`

Bilder über ComfyUI-Partner-Nodes generieren (Flux, Ideogram, DALL·E, Recraft, Reve, …). **Verwendung** :
    
    
    $ comfy generate [OPTIONS] TARGET
    

**Argumente** :

  * `TARGET`: Ein Modell-Alias (z. B. flux-pro, ideogram-edit, dalle) oder eines von: list, schema, refresh, upload, resume, consent.

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `run-template`

Eine Vorlage aus der Galerie abrufen, ihre parametrisierten Eingänge befüllen (—param KEY=VALUE) und sie auf dem lokalen ComfyUI bis zum Abschluss ausführen. Kostenpflichtige Partner-API-Vorlagen erfordern —allow-spend. **Verwendung** :
    
    
    $ comfy run-template [OPTIONS] NAME
    

**Argumente** :

  * `NAME`: Name der Vorlage (entspricht den Zeilen von `comfy templates ls`). [required]

**Optionen** :

  * `--param TEXT` / `-p`: Einen parametrisierten Eingang vor der Ausführung befüllen (wiederholbar). KEY ist eine Slot-Adresse (`6.text`) oder ein eindeutiger Slot-Name (`prompt`); VALUE wird als JSON mit String-Fallback interpretiert. Slots mit `comfy templates fetch <name> -o wf.json && comfy workflow slots wf.json` auflisten.
  * `--allow-spend`: Zustimmung zum Ausführen von Partner-API-Nodes (kostenpflichtig), die Comfy-Credits verbrauchen. Erforderlich für API-Vorlagen, wenn nicht interaktiv bestätigt wird.
  * `--async`: Absenden und sofort zurückkehren, statt auf den Abschluss zu warten.
  * `--host TEXT`: ComfyUI-Host (Standard: 127.0.0.1).
  * `--port INTEGER`: ComfyUI-Port (Standard: 8188).
  * `--timeout INTEGER`: Zeitlimit pro Ereignis in Sekunden (gleiche Semantik wie `comfy run --timeout`). [default: 120]
  * `--verbose` / `--no-verbose`: Ausführliche Ausführungsausgabe. [default: no-verbose]
  * `--api-key TEXT`: Comfy API-Schlüssel für Partner-API-Nodes (bevorzugen Sie die Umgebungsvariable COMFY_API_KEY).
  * `--gallery TEXT`: Pfad zu einer lokalen index.json (überspringt Cache und Abruf).
  * `--refresh`: Galerie-Index vor dem Auflösen erneut von GitHub abrufen.
  * `--json`: NDJSON-Ereignisse der Ausführung nach stdout streamen (gleicher Dialekt wie `comfy run --json`).
  * `--help`: Diese Meldung anzeigen und beenden.



### `preview`

Rendert ein vorschaubares PNG aus einer Mediendatei (Bild → Thumbnail, Video → Kontaktbogen, Audio → Wellenform). **Verwendung** :
    
    
    $ comfy preview [OPTIONS] FILE
    

**Argumente** :

  * `FILE`: Bild-, Video- oder Audiodatei für die Vorschau. [required]

**Optionen** :

  * `--out PATH` / `-o`: Ausgabe-PNG. Standardwert ist `<file>`.preview.png
  * `--grid TEXT`: Kontaktbogen-Raster für Video, COLSxROWS. [default: 4x3]
  * `--width INTEGER`: Vorschaubreite in Pixeln. [default: 480]
  * `--help`: Diese Meldung anzeigen und beenden.



### `model`

Modelle verwalten: lokale Dateien auf dem Datenträger plus Erkennung über Backend/Cloud. **Verwendung** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

Siehe den Abschnitt Models unten.

### `node`

Custom Nodes verwalten. **Verwendung** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

Siehe den Abschnitt Nodes unten.

### `nodes`

ComfyUI-Node-Klassen untersuchen (Eingänge, Ausgänge, Kategorien). **Verwendung** :
    
    
    $ comfy nodes [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `ls`: Node-Klassen auflisten.
  * `show`: Das vollständige Schema für eine Node-Klasse anzeigen: Eingänge, Ausgänge, Standardwerte, Einschränkungen.
  * `search`: Node-Klassen nach Name, Anzeigename, Kategorie oder Beschreibung durchsuchen (Groß-/Kleinschreibung egal, unabhängig von der Wortreihenfolge; greift ersatzweise auf ähnliche Namen zurück).
  * `upstream`: Nodes auflisten, deren Ausgänge in die Verbindungseingänge von `<name>` fließen können.
  * `downstream`: Nodes auflisten, die einen der Ausgabetypen von `<name>` akzeptieren.
  * `path`: Geroutete Pfade von einem Typ zu einem anderen (z. B. MODEL -> IMAGE).
  * `types`: Alle Verbindungstypen in der geladenen Umgebung auflisten, sortiert nach Konnektivität.
  * `categories`: Den Kategoriebaum durchsuchen.
  * `widget-catalog`: Den Widget-Katalog ausgeben: Widget-Reihenfolge pro Klasse (plus autogrow-/inputcount-Familien) mit einer inhaltsbasierten catalog_version.
  * `refresh`: Node-Annotationsdaten (pack/labels/cloud_disabled) erneut von Comfy-Org/comfy-complete abrufen.



### `extension`

Den Frontend-Code eines Custom-Node-Pakets deaktivieren oder aktivieren (kein Neustart; laden Sie die Seite neu). **Verwendung** :
    
    
    $ comfy extension [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `list`: Ordner von Custom Nodes auflisten, die Frontend-Code bereitstellen, und ob dieser jeweils aktiv ist.
  * `disable`: Verhindern, dass der Frontend-Code eines Custom-Node-Ordners geladen wird (zum Anwenden die Seite neu laden).
  * `enable`: Den Frontend-Code eines Custom-Node-Ordners wieder laden lassen (zum Anwenden die Seite neu laden).



### `templates`

Die Galerie der Comfy-Workflow-Vorlagen durchsuchen. **Verwendung** :
    
    
    $ comfy templates [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `ls`: Vorlagen der Galerie auflisten.
  * `show`: Alle Details zu einer einzelnen Vorlage nach Namen anzeigen.
  * `refresh`: templates/index.json erneut in den lokalen Cache herunterladen.
  * `fetch`: Das Workflow-JSON einer Vorlage aus der kuratierten Galerie abrufen.
  * `get`: GENAU EINE Vorlage über die Filter von `templates ls` auflösen und ihren Workflow im selben Aufruf abrufen.
  * `check`: Berichten, ob eine Vorlage aus der Galerie auf DIESER Installation ausführbar ist: welche ihrer Modelle lokal vorhanden bzw. fehlend sind, ob sie Partner-API-Zugriff benötigt und welche Custom Nodes sie deklariert.



### `knowledge`

Das kuratierte Paket des Modellwissens untersuchen: Status, einen Alias auflösen, sortierte Empfehlungen pro Fähigkeit. **Verwendung** :
    
    
    $ comfy knowledge [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `status`: Berichten, welches Wissenspaket geladen ist, woher es stammt und wie groß es ist.
  * `authoring`: Einen begrenzten Wissensausschnitt zum Erstellen von Custom Nodes laden.
  * `resolve`: Einen Modell-Alias oder eine ID (z. B. ‘Kling 3.0’, minimax-h3) auf die zugehörige Knowledge-Zeile auflösen.
  * `pick`: Sortierte Modell-Empfehlungen oder unsortierte Entdeckungswege; weglassen, um alle Fähigkeiten aufzulisten.



### `workflow`

Slot-basiertes Bearbeiten von ComfyUI-Workflows im Frontend-Format. **Verwendung** :
    
    
    $ comfy workflow [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `slots`: Die Slots auflisten, die ein Workflow für Agenten zur Anpassung bereitstellt.
  * `set-slot`: Eine oder mehrere Slot-Überschreibungen direkt auf einen Workflow anwenden (oder —stdout).
  * `vary`: N Workflow-Varianten aus einer Werteliste pro Slot erzeugen.
  * `notes`: Die Dokumentationsnotizen (Note/MarkdownNote-Nodes) auflisten, die ein Workflow enthält.
  * `print`: Einen Workflow als eine Zeile pythonähnlichen Quelltext pro Node ausgeben, mit einer Zuordnung Bindung -> Node-ID.
  * `list`: Gespeicherte Workflows auflisten (Cloud-Speicher oder lokales ComfyUI /userdata mit —where local).
  * `get`: Den Inhalt eines gespeicherten Workflows abrufen (Cloud oder lokal mit —where local); schreibt JSON nach —out oder stdout.
  * `save`: Ein Workflow-JSON im Speicher für gespeicherte Workflows ablegen (Cloud oder lokales ComfyUI /userdata mit —where local).
  * `delete`: Einen gespeicherten Workflow löschen (Cloud oder lokales ComfyUI /userdata mit —where local).
  * `validate`: Einen Workflow im API-Format validieren, ohne ihn zu übermitteln.
  * `compose`: Eine YAML-Blaupause aus Fragmenten zu einem einzelnen Workflow im API-Format zusammenstellen.
  * `decompose`: Einen Workflow (Vorlage oder API-JSON) auf ein wiederverwendbares Fragment abbilden: die Umkehrung von compose.
  * `insert-workflow`: Einen vollständigen Workflow einfügen; gibt eine Operation insert_workflow aus.
  * `add-node`: Einen Node zum Graphen hinzufügen; gibt eine Operation add_node aus.
  * `connect`: Einen Ausgangs-Slot mit einem Eingangs-Slot verbinden; gibt eine Operation connect aus.
  * `disconnect`: Die Verbindung von einem Eingangs-Slot entfernen; gibt eine Operation disconnect aus.
  * `set-widget`: Ein Widget nach Namen setzen (`<id>.<widget>`); gibt eine Operation set_widget aus.
  * `set-node-field`: Ein dauerhaftes Node-Feld setzen oder leeren (title/mode/flags.collapsed/flags.pinned); gibt eine Operation set_node_field aus (PROPOSED, op-vocabulary-v1 §1.8).
  * `delete-node`: Einen Node und seine Verbindungen löschen; gibt eine Operation delete_node aus.
  * `delete-nodes`: N Nodes in einem atomaren Schreibvorgang löschen; gibt pro ID eine Operation delete_node aus (alles oder nichts).
  * `clear`: Alle Nodes, Verbindungen und Gruppen entfernen; gibt eine Operation clear aus.
  * `reset-doc`: Das Dokument auf den leeren Ausgangszustand zurücksetzen: Nodes, IDs UND die Wiedergabehistorie.
  * `ls-nodes`: Nodes (ID/Typ/Titel) in einer Workflow-Datei auflisten.
  * `apply`: Ein Rezept bzw. einen Stapel von Änderungen in einem Durchgang anwenden; unterstützt Node-Aliase + —param.
  * `capture`: Einen Workflow in ein wiederverwendbares Rezept aufnehmen (der Operations-Stapel, der ihn neu aufbaut).
  * `foreach`: Ein Rezept über N Parametersätze instanziieren → N Workflows (Massengenerierung).
  * `check`: Prüfen, ob Comfy Cloud einen Workflow unverändert ausführt, mit Modell-Neuzuordnungen oder nur mit einem Build.
  * `fragment`: Workflow-Fragmente untersuchen und validieren.



### `manager`

ComfyUI-Manager aktivieren/deaktivieren und konfigurieren (Lebenszyklus, keine Updates). **Verwendung** :
    
    
    $ comfy manager [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `disable`: ComfyUI-Manager vollständig deaktivieren
  * `enable-gui`: ComfyUI-Manager mit neuer GUI aktivieren
  * `disable-gui`: Die GUI des ComfyUI-Manager deaktivieren (Manager bleibt aktiviert, headless)
  * `enable-legacy-gui`: ComfyUI-Manager mit Legacy-GUI aktivieren
  * `migrate-legacy`: Per Git geklonten Legacy-ComfyUI-Manager nach .disabled migrieren
  * `uv-compile-default`: Festlegen, ob —uv-compile standardmäßig für Custom-Node-Operationen verwendet wird
  * `clear`: Die reservierte Startaktion in ComfyUI-Manager zurücksetzen



### `pr-cache`

PR-Cache verwalten. **Verwendung** :
    
    
    $ comfy pr-cache [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `list`: Zwischengespeicherte PR-Builds auflisten
  * `clean`: PR-Cache bereinigen



### `code-search`

Code in ComfyUI-Repositories durchsuchen. **Verwendung** :
    
    
    $ comfy code-search [OPTIONS] QUERY
    

**Argumente** :

  * `QUERY`: Suchabfrage (unterstützt die Sourcegraph-Syntax). Standardmäßig wird auf Dateien abgeglichen; übergeben Sie einen eigenen `type:`-Filter (z. B. `type:commit`), um dies zu überschreiben. Leerraum ist kein verlässliches AND: Ob `seedWidget serializeValue` beide Begriffe oder eine einzige wörtliche Phrase trifft, hängt vom Standard-Patterntyp des Dienstes ab, den dieser Befehl nicht festlegt. Verknüpfen Sie mehrere Konzepte stattdessen mit einem expliziten `AND` (`seedWidget AND serializeValue`), um unabhängig von diesem Standard dasselbe Ergebnis zu erhalten. [required]

**Optionen** :

  * `--repo TEXT` / `-r`: Nach Repository filtern (z. B. ComfyUI, Comfy-Org/ComfyUI)
  * `--count INT RANGE` / `-n`: Maximale Anzahl der Ergebnisse [default: 20]
  * `--json` / `-j`: Ergebnisse als JSON ausgeben
  * `--agent`: Eine von einem Agenten erstellte Abfrage mit einem Best-Effort-Diensthinweis markieren, damit sie vom Query-Tracking und Trending ausgeschlossen wird
  * `--help`: Diese Meldung anzeigen und beenden.



### `code-search-context`

Einen begrenzten Bereich aus einem gepinnten Code-Search-Ergebnis lesen. **Verwendung** :
    
    
    $ comfy code-search-context [OPTIONS]
    

**Optionen** :

  * `--repo TEXT`: Gepinntes GitHub-Repository im Format owner/name [required]
  * `--commit TEXT`: Vollständiger Commit-SHA mit 40 Zeichen [required]
  * `--file TEXT`: Dateipfad relativ zum Repository [required]
  * `--start-line INT RANGE` [required]
  * `--end-line INT RANGE` [required]
  * `--json` / `-j`
  * `--help`: Diese Meldung anzeigen und beenden.



### `tracking`

Einstellungen für das Analyse-Tracking verwalten. **Verwendung** :
    
    
    $ comfy tracking [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `enable`: Der anonymen Nutzungsanalyse zustimmen.
  * `disable`: Der anonymen Nutzungsanalyse widersprechen.



### `cloud`

Comfy Cloud: anmelden, Befehle weiterleiten, Sitzung prüfen. **Verwendung** :
    
    
    $ comfy cloud [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `login`: Über Ihren Browser bei Comfy Cloud anmelden (OAuth + PKCE).
  * `logout`: Von Comfy Cloud abmelden: löscht die lokale OAuth-Sitzung und widerruft jede Partner-Node-Sitzung dieser Anmeldung, was auch die Token-Erneuerung für damit eingereichte Cloud-Jobs beendet.
  * `whoami`: Den aktuellen Anmeldestatus bei Comfy Cloud anzeigen.
  * `status`: Den aktuellen Comfy Cloud Workspace, das Guthaben, die Abonnementstufe, das Nebenläufigkeitslimit und einen Upgrade-Vorschlag anzeigen.
  * `set-base-url`: Eine benutzerdefinierte Comfy Cloud-Basis-URL dauerhaft speichern (z. B. eine PR-Vorschau-Umgebung).
  * `set-key`: Einen Comfy Cloud API-Schlüssel dauerhaft speichern (Testpfad; die kanonische Anmeldung ist `comfy cloud login`).



### `auth`

API-Tokens für Modell-Hosts verwalten (Civitai, Hugging Face). **Verwendung** :
    
    
    $ comfy auth [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `list`: Drittanbieter-Anbieter von API-Schlüsseln auflisten (civitai, huggingface).
  * `set`: Das API-Token für einen Drittanbieter-Modell-Host setzen oder ersetzen.
  * `remove`: Ein gespeichertes Drittanbieter-API-Token entfernen.



### `jobs`

ComfyUI-Prompts auflisten, prüfen und live mitverfolgen. **Verwendung** :
    
    
    $ comfy jobs [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `ls`: Jobs auflisten: lokal verfolgte asynchrone Übermittlungen + Server-Warteschlange/Verlauf, begrenzt auf das aufgelöste —where-Ziel (verwenden Sie —all für alle Ziele).
  * `status`: Den Status einer einzelnen prompt_id anzeigen (lokal oder —where cloud).
  * `wait`: Blockieren, bis ALLE angegebenen prompt_ids einen Endzustand erreichen; eine Zusammenfassung ausgeben.
  * `cancel`: Einen Job abbrechen.
  * `watch`: Live-Ausführungsereignisse für eine prompt_id mitverfolgen (WS lokal / Polling Cloud).



### `build`

Eine lokale ComfyUI-Umgebung in einen serverlosen Build verpacken. **Verwendung** :
    
    
    $ comfy build [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `init`: Eine lokale ComfyUI-Installation scannen und eine comfy-build-Spezifikation schreiben.
  * `update`: Die lokale Installation erneut scannen und die Definition der Build-Spezifikation neu schreiben.
  * `push`: Die lokale comfy-build-Spezifikation an den Builder übertragen.
  * `pull`: Die lokale Spezifikation durch einen abgerufenen Build ersetzen und dabei die lokalen Asset-Identitäten beibehalten.
  * `status`: Berichten, wie weit die lokale Spezifikation vom Remote-Build und von der Installation entfernt ist.
  * `ls`: Die sichtbaren Builds auflisten: Ihre eigenen oder in Enterprise die aller Mitglieder.
  * `quota`: Die Releases und aktiven Deployments des Workspace im Verhältnis zu seinen Limits anzeigen.
  * `show`: Einen Build und seine vollständige Definition anzeigen.
  * `validate`: Die lokale comfy-build-Spezifikation validieren, ohne den Builder zu kontaktieren.
  * `delete`: Einen Build löschen (Soft-Delete).
  * `release`: Build-Releases prüfen und erstellen.
  * `refs`: Die Referenzkataloge des Builders prüfen.



### `deploy`

Serverlose Deployments erstellen und verwalten. **Verwendung** :
    
    
    $ comfy deploy [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `run`: Einen Workflow im API-Format an ein bereites Deployment übermitteln.
  * `scale`: Die Worker-Grenzen oder die Konfiguration für gestoppte Rechenleistung eines Deployments bearbeiten.
  * `stop`: Ein Deployment pausieren und dabei seinen Endpoint und die bereitgestellten Modelle beibehalten.
  * `start`: Ein gestopptes oder fehlgeschlagenes Deployment fortsetzen.
  * `delete`: Den Abbau einreihen und einen Deployment-Datensatz per Soft-Delete löschen.
  * `ls`: Deployments für diesen Build oder den gesamten Workspace auflisten.
  * `show`: Den rohen Control-Plane-Datensatz eines Deployments anzeigen.
  * `logs`: Den erfassten ComfyUI-Log-Snapshot eines Deployments anzeigen.
  * `events`: Die Statusereignisse eines Deployments in Serverreihenfolge anzeigen.
  * `status`: Den Zustand des Deployments, die Aktualität des Releases und die Serving-Aktivität für diesen Build berichten.
  * `up`: Ein Deployment für das ausgewählte Build-Release erstellen oder abgleichen.
  * `promote`: TARGET auf das Release verschieben, das SOURCE ausliefert, wobei ID und URL von TARGET erhalten bleiben.
  * `rollback`: Ein Deployment auf ein früheres Release zurücksetzen, wobei ID und URL erhalten bleiben.
  * `cancel`: Das Update beenden, auf das ein Deployment wartet; es liefert weiterhin das Release aus, das es aktuell ausliefert.
  * `rename`: Einem Deployment einen neuen Namen geben, wobei ID und URL erhalten bleiben.
  * `history`: Die Releases auflisten, die ein Deployment ausgeführt hat, neueste zuerst, samt dem, was es jeweils bewegt hat.
  * `refs`: Deployment-Referenzkataloge prüfen.
  * `models`: Modelldateien direkt zu einem Deployment hinzufügen, auflisten und entfernen.



### `project`

Projektkonventionen: init und status. **Verwendung** :
    
    
    $ comfy project [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `init`: Die Konvention project/1 hier initialisieren: comfy.yaml-Marker + konventionelle Verzeichnisse.
  * `status`: Das maßgebliche Projekt anzeigen: Vorgaben, Vorlagen, Assets vs. Lock, letzte Läufe.



### `assets`

Projekt-Assets an das Ausführungsziel (lokal oder Cloud) übertragen und im Lock nachverfolgen. **Verwendung** :
    
    
    $ comfy assets [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `push`: Geänderte Dateien unter assets/ an das Ausführungsziel hochladen; sie im Lock erfassen.
  * `library`: Ihre Comfy Cloud Asset-Bibliothek durchsuchen (auflisten, ausleihen, hochladen).



### `agent`

Der lokale comfy-Agent: worauf er zugreifen darf und wie Sie ihm mehr Zugriff geben. **Verwendung** :
    
    
    $ comfy agent [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `permissions`: Die auf Genehmigung wartenden Anfragen des Agents, die genehmigten Ordner und Hosts sowie die Sandbox eines laufenden Agents anzeigen.
  * `allow`: Eine der ausstehenden Anfragen des Agents genehmigen (—approve `<id>`) oder ihm Zugriff auf einen Ordner (—path) oder Host (—host) gewähren.
  * `deny`: Eine der ausstehenden Anfragen des Agents ablehnen; nichts wird genehmigt und die Anfrage wird verworfen.



### `skills`

Die comfy-Agent-Skills in Claude Code, Cursor, Aider und jedes AGENTS.md-fähige Tool installieren. **Verwendung** :
    
    
    $ comfy skills [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `install`: Die comfy-Skills in Claude Code, Cursor und AGENTS.md schreiben.
  * `uninstall`: Die comfy-Skills aus Claude Code, Cursor und AGENTS.md entfernen.
  * `list`: Die Skills auflisten, die `comfy skills install` schreibt (comfy, comfy-debug, comfy-relay, comfy-director, comfy-build, comfy-deploy, comfy-custom-nodes, comfy-run-on-cloud), sowie die Referenz-Skills, die `comfy skills show` bei Bedarf liest.
  * `show`: Eine gebündelte oder Referenz-SKILL.md nach stdout ausgeben (Standard: comfy).
  * `status`: Anzeigen, welche Skills in Claude Code / Cursor / AGENTS.md installiert sind.
  * `validate`: Ein Skill-Verzeichnis oder eine SKILL.md gegen den Formatvertrag validieren.



## Generieren (Partner-Nodes) - Beta

**`comfy generate` ist in der Beta-Phase.** Flag-Namen, Modell-Aliase und Ausgabeformate können sich ändern. Die zugrunde liegenden Partner-Endpunkte sind stabil, die CLI-Oberfläche entwickelt sich jedoch noch weiter. Geben Sie Feedback im [comfy-cli GitHub-Repository](https://github.com/Comfy-Org/comfy-cli/issues).

**Nutzung** :
    
    
    $ comfy generate [OPTIONS] <MODEL_OR_ACTION> [--<param> value]...
    

`<MODEL_OR_ACTION>` ist entweder:

  * Ein **Modell-Alias** (z. B. `flux-pro`, `ideogram-edit`, `kling`, `dalle`): ruft dieses Partnermodell direkt auf.
  * Eine **reservierte Aktion** : `list`, `schema`, `refresh`, `upload`, `resume`, `consent`.

Alles, was nicht zu den reservierten Aktionen gehört, wird als Modell-Alias behandelt, und die Anfrage wird an den entsprechenden Partner-Endpunkt gesendet. **Authentifizierung** : Führen Sie `comfy cloud login` aus, legen Sie die Umgebungsvariable `COMFY_API_KEY` fest (sie hat Vorrang vor der Sitzung), oder übergeben Sie bei jedem Aufruf `--api-key <KEY>`. Einen Schlüssel erhalten Sie unter [platform.comfy.org](https://platform.comfy.org). **Flags auf Ausführungsebene** (funktionieren mit jedem Modell):

  * `--download PATH`: Speichert das Ergebnisbild bzw. -video unter `PATH`.
  * `--async`: Sendet den Job ab und gibt sofort eine Job-ID zurück, statt bis zum Abschluss zu pollen. Später fortsetzen mit `comfy generate resume <model> <job_id>`.
  * `--json`: Gibt die rohe API-Antwort als JSON aus (nützlich für Skripte).
  * `--timeout SECONDS`: Überschreibt das standardmäßige Polling-Timeout von 300s.
  * `--api-key KEY`: Inline-API-Schlüssel (überschreibt `COMFY_API_KEY`).
  * `--yes`: Überspringt die Bestätigung des Credit-Verbrauchs. Für `--json` und Läufe ohne TTY ist es nötig, sofern die Zustimmung nicht bereits mit `comfy generate consent always` gespeichert wurde.
  * `--emit-workflow PATH`: Schreibt einen lauffähigen Workflow im Frontend-Format nach `PATH`, statt den Partner-Proxy aufzurufen. Nur Modelle mit `emit_supported` gleich true werden unterstützt; `comfy --json generate list` meldet das je Modell.
  * `--emit-ops`: Schreibt zusammen mit `--emit-workflow` zusätzlich einen Operationsstapel in den JSON-Umschlag. Mit `--actor ID` und `--base-version N` lässt sich der Stapel kennzeichnen.

**Beispiele** :
    
    
    comfy generate flux-pro --prompt "a cat on the moon" --width 1024 --height 1024 --download cat.png
    comfy generate ideogram-edit --image cat.png --mask m.png --prompt "add sunglasses" --rendering_speed TURBO
    comfy generate kling --prompt "a paper boat drifting at dusk" --duration 5 --download boat.mp4
    

### `list`

Listet die verfügbaren Partnermodelle mit ihren kurzen Aliasen auf. **Nutzung** :
    
    
    $ comfy generate list [OPTIONS]
    

**Optionen** :

  * `--partner TEXT` / `-p TEXT`: Nach Partner filtern (z. B. `bfl`, `kling`, `ideogram`, `openai`).
  * `--category TEXT` / `--style TEXT` / `-c TEXT`: Nach Kategorie filtern (z. B. `text-to-image`, `image-edit`, `inpaint`, `upscale`, `text-to-video`, `image-to-video`).
  * `--query TEXT` / `-q TEXT`: Teilzeichenfolgen-Übereinstimmung mit Modell-ID/Zusammenfassung.



### `schema`

Zeigt die Parameter für ein bestimmtes Modell an, einschließlich erforderlicher bzw. optionaler Flags, Typen, Standardwerte und eines Beispielaufrufs. **Nutzung** :
    
    
    $ comfy generate schema <MODEL>
    

**Beispiel** :
    
    
    comfy generate schema flux-pro
    comfy generate schema kling-i2v
    

### `refresh`

Aktualisiert den lokal zwischengespeicherten Modellkatalog aus der Cloud-OpenAPI-Spezifikation. Nützlich, wenn neue Partnermodelle hinzugefügt werden. **Nutzung** :
    
    
    $ comfy generate refresh
    

### `upload`

Lädt eine lokale Datei hoch (oder hostet eine entfernte URL erneut) in den Speicher von Comfy und gibt die signierte URL aus. Die meisten Modelle akzeptieren lokale Dateipfade direkt. Dies ist für Fälle gedacht, in denen Sie die URL ausdrücklich benötigen (z. B. um dasselbe Asset über mehrere Aufrufe hinweg wiederzuverwenden). **Nutzung** :
    
    
    $ comfy generate upload <FILE_OR_URL> [--json]
    

**Beispiel** :
    
    
    comfy generate upload ./photo.jpg
    comfy generate upload ./photo.jpg --json
    

**Referenz-Assets werden nach 24 Stunden automatisch gelöscht.** Hochgeladene Dateien (ob über `comfy generate upload` oder implizit, wenn Sie einen lokalen Dateipfad an ein Modell übergeben) werden in einem von Comfy verwalteten GCS-Bucket (`api-nodes-prod`) gespeichert und sind nur über eine signierte URL erreichbar. Objekte werden durch eine Lifecycle-Regel des Buckets automatisch **1 Tag nach dem Upload** gelöscht. Wenn ein Asset über lang laufende asynchrone Jobs hinweg erhalten bleiben soll, laden Sie es vor jedem Job erneut hoch, oder hosten Sie es selbst und übergeben Sie die URL direkt.

### `resume`

Setzt einen zuvor abgesendeten asynchronen Job fort (typischerweise einen Video-Job, der mit `--async` abgesendet wurde). Pollt, bis das Ergebnis bereit ist, und lädt es optional herunter. **Nutzung** :
    
    
    $ comfy generate resume <MODEL> <JOB_ID> [--download PATH] [--json]
    

**Beispiel** :
    
    
    comfy generate resume luma 7c3f9e2a --download out.mp4
    

### `consent`

Zeigt die Bestätigungseinstellung für den Credit-Verbrauch an oder speichert sie. Ohne Argument wird die aktuelle Einstellung angezeigt. `comfy generate consent always` speichert die automatische Bestätigung, `comfy generate consent ask` stellt die Rückfrage wieder her. **Nutzung** :
    
    
    $ comfy generate consent [show|always|ask]
    

### Modell-Aliase (Auswahl)

Die folgenden kurzen Aliase werden als `<MODEL>` akzeptiert. Führen Sie `comfy generate list` aus, um den vollständigen, aktuellen Katalog zu erhalten. **Beliebt** :

Alias| Partner| Kategorie  
---|---|---  
`nano-banana`| Google (Gemini Flash Image)| Text zu Bild / Bildbearbeitung  
`seedance`| ByteDance| Text zu Video / Bild zu Video (asynchron)  
`grok`, `grok-edit`| xAI| Text zu Bild / Bildbearbeitung  
`grok-video`| xAI| Text zu Video (asynchron)  
  
**Alle übrigen** :

Alias| Partner| Kategorie  
---|---|---  
`flux-pro`, `flux-ultra`, `flux-2`| BFL| Text zu Bild (asynchron)  
`flux-kontext`, `flux-kontext-max`| BFL| Bildbearbeitung (asynchron)  
`flux-fill`, `flux-expand`| BFL| inpaint / outpaint  
`ideogram`, `ideogram-edit`, `ideogram-remix`, `ideogram-reframe`, `ideogram-bg`| Ideogram| Text zu Bild / Bildbearbeitung  
`dalle`, `dalle-edit`| OpenAI| Text zu Bild / Bildbearbeitung  
`recraft`, `recraft-vectorize`, `recraft-rmbg`, `recraft-replace-bg`, `recraft-i2i`, `recraft-inpaint`, `recraft-upscale`, `recraft-upscale-creative`| Recraft| Text zu Bild / Bildbearbeitung  
`reve`, `reve-edit`| Reve| Text zu Bild / Bildbearbeitung  
`runway`| Runway| Text zu Bild  
`kling`, `kling-i2v`, `kling-extend`, `kling-lipsync`| Kling| Text zu Video / Bild zu Video / Video verlängern / Lipsync (asynchron)  
`luma`, `luma-i2v`| Luma| Text zu Video / Bild zu Video (asynchron)  
`hailuo`| MiniMax| Text zu Video (asynchron)  
`runway-i2v`| Runway| Bild zu Video (asynchron)  
`moonvalley-t2v`, `moonvalley-i2v`| Moonvalley| Text zu Video / Bild zu Video (asynchron)  
`pika`, `pika-i2v`| Pika| Text zu Video / Bild zu Video (asynchron)  
`vidu`, `vidu-i2v`, `vidu-extend`| Vidu| Text zu Video / Bild zu Video / Video verlängern (asynchron)  
  
## Nodes

**Nutzung** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

Custom Nodes verwalten. **Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `save-snapshot`: Einen Snapshot der aktuellen ComfyUI-Umgebung speichern.
  * `restore-snapshot`: Einen Snapshot aus einer Snapshot-Datei wiederherstellen.
  * `restore-dependencies`: Abhängigkeiten aus den installierten Custom Nodes wiederherstellen.
  * `update-cache`: Remote-Daten erzwungen abrufen und den lokalen Manager-Cache befüllen (blockierend).
  * `show`: Die Node-Liste anzeigen.
  * `simple-show`: Die Node-Liste im einfachen Modus anzeigen.
  * `install`: Custom Nodes installieren.
  * `reinstall`: Custom Nodes neu installieren.
  * `uv-sync`: Alle Abhängigkeiten der Custom Nodes gebündelt per uv auflösen und installieren (erfordert ComfyUI-Manager v4.1+).
  * `uninstall`: Custom Nodes deinstallieren.
  * `update`: Custom Nodes aktualisieren.
  * `disable`: Custom Nodes deaktivieren.
  * `enable`: Custom Nodes aktivieren.
  * `fix`: Die Abhängigkeiten der Custom Nodes reparieren.
  * `install-deps`: Abhängigkeiten aus einer Abhängigkeitsdatei (`.json`) oder einem Workflow (`.png` / `.json`) installieren.
  * `deps-in-workflow`: Eine Abhängigkeitsdatei aus einem Workflow (`.json` / `.png`) generieren.
  * `deps`: Die deklarierten Python-Anforderungen jedes Pakets den im Workspace-venv installierten Versionen gegenüberstellen (schreibgeschützt).
  * `validate`: Dieses Custom Node für die Veröffentlichung im Registry validieren.
  * `publish`: Den Node im Registry veröffentlichen.
  * `init`: Das Gerüst für ein Custom Node initialisieren.
  * `pack`: Den aktuellen Node in eine Zip-Datei packen, dabei die von git verfolgten Dateien verwenden und `.comfyignore`-Muster beachten.
  * `scaffold`: Ein neues ComfyUI Custom-Node-Projekt mit cookiecutter erstellen.
  * `bisect`: Custom Nodes per Bisect eingrenzen, um den verursachenden Node zu finden.



### `save-snapshot`

Einen Snapshot der aktuellen ComfyUI-Umgebung speichern. **Nutzung** :
    
    
    $ comfy node save-snapshot [OPTIONS]
    

**Optionen** :

  * `--output TEXT`: Pfad der Ausgabedatei angeben. (.json/.yaml)
  * `--help`: Diese Meldung anzeigen und beenden.



### `restore-snapshot`

Einen Snapshot aus einer Snapshot-Datei wiederherstellen. **Nutzung** :
    
    
    $ comfy node restore-snapshot [OPTIONS] PATH
    

**Argumente** :

  * `PATH`: Wiederherzustellende Snapshot-Datei. [erforderlich]

**Optionen** :

  * `--pip-non-url` / `--no-pip-non-url`: Bei PyPI registrierte pip-Pakete wiederherstellen.
  * `--pip-non-local-url` / `--no-pip-non-local-url`: Bei Web-URLs registrierte pip-Pakete wiederherstellen.
  * `--pip-local-url` / `--no-pip-local-url`: Über lokale Pfade angegebene pip-Pakete wiederherstellen.
  * `--fast-deps`: Den schnellen (uv) Abhängigkeitsinstaller verwenden, passend zu `comfy install --fast-deps`. Bei der Snapshot-Wiederherstellung wird der schnelle uv-compile-Pfad ausgeführt (erfordert ComfyUI-Manager v4.1+).
  * `--uv-compile` / `--no-uv-compile`: Nach dem Wiederherstellen alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--help`: Diese Meldung anzeigen und beenden.



### `restore-dependencies`

Abhängigkeiten aus den installierten Custom Nodes wiederherstellen. **Nutzung** :
    
    
    $ comfy node restore-dependencies [OPTIONS]
    

**Optionen** :

  * `--uv-compile` / `--no-uv-compile`: Nach dem Wiederherstellen alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--help`: Diese Meldung anzeigen und beenden.



### `update-cache`

Remote-Daten erzwungen abrufen und den lokalen Manager-Cache befüllen (blockierend). **Nutzung** :
    
    
    $ comfy node update-cache [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `show`

Die Node-Liste anzeigen. **Nutzung** :
    
    
    $ comfy node show [OPTIONS] TARGET
    

**Argumente** :

  * `TARGET`: Anzuzeigendes Ziel: `installed`, `enabled`, `not-installed`, `disabled`, `all`, `snapshot`, `snapshot-list` oder `agent-created`. [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `simple-show`

Die Node-Liste im einfachen Modus anzeigen. **Nutzung** :
    
    
    $ comfy node simple-show [OPTIONS] TARGET
    

**Argumente** :

  * `TARGET`: Anzuzeigendes Ziel: `installed`, `enabled`, `not-installed`, `disabled`, `all`, `snapshot`, `snapshot-list` oder `agent-created`. [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `install`

Custom Nodes installieren. **Nutzung** :
    
    
    $ comfy node install [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: Liste der zu installierenden Custom Nodes [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--fast-deps`: Den neuen schnellen Abhängigkeitsinstaller verwenden
  * `--no-deps`: Installation der Abhängigkeiten überspringen
  * `--uv-compile` / `--no-uv-compile`: Nach der Installation alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--exit-on-fail`: Bei Fehler beenden
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `reinstall`

Custom Nodes neu installieren. **Nutzung** :
    
    
    $ comfy node reinstall [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: Liste der neu zu installierenden Custom Nodes [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--fast-deps`: Den neuen schnellen Abhängigkeitsinstaller verwenden
  * `--uv-compile` / `--no-uv-compile`: Nach der Neuinstallation alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `uv-sync`

Alle Abhängigkeiten der Custom Nodes gebündelt per uv auflösen und installieren (erfordert ComfyUI-Manager v4.1+). **Nutzung** :
    
    
    $ comfy node uv-sync [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `uninstall`

Custom Nodes deinstallieren. **Nutzung** :
    
    
    $ comfy node uninstall [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: Liste der zu deinstallierenden Custom Nodes [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `update`

Custom Nodes aktualisieren. Um ComfyUI selbst oder die CLI zu aktualisieren, verwenden Sie `comfy update`. **Nutzung** :
    
    
    $ comfy node update [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: `all` oder die Liste der zu aktualisierenden Custom Nodes. `all` aktualisiert außerdem zuerst ComfyUI selbst. [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--uv-compile` / `--no-uv-compile`: Nach dem Aktualisieren alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `disable`

Custom Nodes deaktivieren. **Nutzung** :
    
    
    $ comfy node disable [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: `all` oder die Liste der zu deaktivierenden Custom Nodes [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `enable`

Custom Nodes aktivieren. **Nutzung** :
    
    
    $ comfy node enable [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: `all` oder die Liste der zu aktivierenden Custom Nodes [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `fix`

Die Abhängigkeiten der Custom Nodes reparieren. **Nutzung** :
    
    
    $ comfy node fix [OPTIONS] NODES...
    

**Argumente** :

  * `NODES...`: `all` oder die Liste der zu reparierenden Custom Nodes [erforderlich]

**Optionen** :

  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--uv-compile` / `--no-uv-compile`: Nach dem Reparieren alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `install-deps`

Abhängigkeiten aus einer Abhängigkeitsdatei (`.json`) oder einem Workflow (`.png` / `.json`) installieren. **Nutzung** :
    
    
    $ comfy node install-deps [OPTIONS]
    

**Optionen** :

  * `--deps TEXT`: Datei mit Abhängigkeitsspezifikation (.json)
  * `--workflow TEXT`: Workflow-Datei (.json/.png)
  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--uv-compile` / `--no-uv-compile`: Nach der Installation alle Abhängigkeiten gebündelt per uv pip compile auflösen (erfordert ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `deps-in-workflow`

Eine Abhängigkeitsdatei aus einem Workflow (`.json` / `.png`) generieren. **Nutzung** :
    
    
    $ comfy node deps-in-workflow [OPTIONS]
    

**Optionen** :

  * `--workflow TEXT`: Workflow-Datei (.json/.png) [erforderlich]
  * `--output TEXT`: Ausgabedatei (.json) [erforderlich]
  * `--channel TEXT`: Den Betriebsmodus angeben
  * `--mode TEXT`: `remote`, `local` oder `cache`.
  * `--help`: Diese Meldung anzeigen und beenden.



### `deps`

Die deklarierten Python-Anforderungen jedes Pakets den im Workspace-venv installierten Versionen gegenüberstellen (schreibgeschützt). **Nutzung** :
    
    
    $ comfy node deps [OPTIONS] [PACK_NAMES]...
    

**Argumente** :

  * `PACK_NAMES...`: Verzeichnisnamen der Pakete, über die berichtet werden soll (Groß-/Kleinschreibung wird nicht unterschieden). Weglassen, um über alle installierten Pakete zu berichten.

**Optionen** :

  * `--registry TEXT`: Registry-Node-ID eines noch nicht installierten Pakets, das einbezogen werden soll, damit seine deklarierten Abhängigkeiten vor der Installation auf Konflikte geprüft werden können. Wiederholbar und zusätzlich zu den oben genannten Paketnamen. Es wird immer die neueste veröffentlichte Version des Pakets gemeldet: Das Registry bietet keinen schreibgeschützten Endpunkt für die Abhängigkeiten einer fest angehefteten Version. Es wird nichts installiert.
  * `--refresh`: Den 1h-Cache der Registry-Abfragen umgehen (wirkt sich nur auf `--registry` aus).
  * `--help`: Diese Meldung anzeigen und beenden.



### `validate`

Dieses Custom Node für die Veröffentlichung im Registry validieren. **Nutzung** :
    
    
    $ comfy node validate [OPTIONS]
    

**Optionen** :

  * `--agent-pack`: Zusätzlich die beratende Agent-Pack-Hygieneprüfung ausführen. Sie läuft von selbst, wenn das Paket den Installationsdatensatz des lokalen Agenten oder einen Erweiterungsnamen mit `agent.` trägt.
  * `--help`: Diese Meldung anzeigen und beenden.



### `publish`

Den Node im Registry veröffentlichen. **Nutzung** :
    
    
    $ comfy node publish [OPTIONS]
    

**Optionen** :

  * `--token TEXT`: Persönliches Zugriffstoken für die Veröffentlichung
  * `--changelog TEXT`: Changelog-Text für diese Version, angezeigt im Abschnitt „Updates“ des Registry (Umgebungsvariable: `COMFY_NODE_CHANGELOG`).
  * `--changelog-file TEXT`: Den Changelog für diese Version aus einer Datei lesen; verwenden Sie `-`, um aus stdin zu lesen. Schließt sich gegenseitig mit `--changelog` aus.
  * `--help`: Diese Meldung anzeigen und beenden.



### `init`

Das Gerüst für ein Custom Node initialisieren. **Nutzung** :
    
    
    $ comfy node init [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `pack`

Den aktuellen Node in eine Zip-Datei packen, dabei die von git verfolgten Dateien verwenden und `.comfyignore`-Muster beachten. **Nutzung** :
    
    
    $ comfy node pack [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `scaffold`

Ein neues ComfyUI Custom-Node-Projekt mit cookiecutter erstellen. **Nutzung** :
    
    
    $ comfy node scaffold [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



### `bisect`

Custom Nodes per Bisect eingrenzen, um den verursachenden Node zu finden. **Nutzung** :
    
    
    $ comfy node bisect [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.

**Befehle** :

  * `start`: Eine neue Bisect-Sitzung mit optional angehefteten Nodes, die immer aktiviert sind, und optionalen ComfyUI-Startargumenten beginnen.
  * `good`: Die aktuell aktive Gruppe als gut markieren, was bedeutet, dass das Problem außerhalb der Testgruppe liegt.
  * `bad`: Die aktuell aktive Gruppe als schlecht markieren, was bedeutet, dass das Problem innerhalb der Testgruppe liegt.
  * `reset`: Die aktuelle Bisect-Sitzung zurücksetzen.



#### `start`

Eine neue Bisect-Sitzung mit optional angehefteten Nodes, die immer aktiviert sind, und optionalen ComfyUI-Startargumenten beginnen. **Nutzung** :
    
    
    $ comfy node bisect start [OPTIONS] [EXTRA_ARGS]...
    

**Argumente** :

  * `EXTRA_ARGS...`: Zusätzliche Argumente, die an den ComfyUI-Start durchgereicht werden.

**Optionen** :

  * `--pinned-nodes TEXT`: Angeheftete Nodes werden während des Bisect immer aktiviert
  * `--help`: Diese Meldung anzeigen und beenden.



#### `good`

Die aktuell aktive Gruppe als gut markieren, was bedeutet, dass das Problem außerhalb der Testgruppe liegt. **Nutzung** :
    
    
    $ comfy node bisect good [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



#### `bad`

Die aktuell aktive Gruppe als schlecht markieren, was bedeutet, dass das Problem innerhalb der Testgruppe liegt. **Nutzung** :
    
    
    $ comfy node bisect bad [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



#### `reset`

Die aktuelle Bisect-Sitzung zurücksetzen. **Nutzung** :
    
    
    $ comfy node bisect reset [OPTIONS]
    

**Optionen** :

  * `--help`: Diese Meldung anzeigen und beenden.



## Modelle

**Nutzung** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

Modelle verwalten: lokale Dateien auf der Festplatte sowie Backend- und Cloud-Erkennung. **Optionen** :

  * `--help`: Zeigt diese Meldung an und beendet das Programm.

**Befehle** :

  * `download`: Modelldatei von einer URL herunterladen
  * `download-status`: Zeigt den Fortschritt eines Downloads an, im Hintergrund oder im Vordergrund.
  * `downloads`: Listet alle Downloads dieses Workspace auf, den neuesten zuerst.
  * `download-cancel`: Beendet den Worker eines Hintergrund-Downloads und entfernt die unvollständige Datei.
  * `remove`: Entfernt ein oder mehrere heruntergeladene Modelle nach Namen oder über eine interaktive Auswahl.
  * `list`: Listet lokale Modelle auf der Festplatte auf.
  * `list-folders`: Listet Modellordner im Backend bzw. in der Cloud auf.
  * `list-folder`: Listet Modelldateien in einem bestimmten Ordner im Backend bzw. in der Cloud auf.
  * `search`: Sucht Modelle in der Cloud oder auf einem lokalen Ziel.
  * `show`: Zeigt ein Modell nach exaktem Namen an.
  * `upload`: Lädt eine Modelldatei in die Modellbibliothek von Comfy Cloud hoch.



### `download`

Lädt eine Modelldatei von einer URL herunter. Ohne `--relative-path` wird ein CivitAI- oder Hugging-Face-Link unter `models/<Typ>/<Basismodell>` abgelegt, oder in dem Ordner, den ein laufendes lokales ComfyUI für diesen Modelltyp meldet. Was die CLI nicht selbst ermitteln kann, fragt sie ab, bei einem Hugging-Face-Link also Typ und Basismodell. Jede andere URL wird unter `models` gespeichert. **Nutzung** :
    
    
    $ comfy model download [OPTIONS]
    

**Optionen** :

  * `--url TEXT`: Die URL, von der das Modell heruntergeladen wird. [erforderlich]
  * `--relative-path TEXT`: Der relative Pfad vom aktuellen Workspace, in dem das Modell installiert wird.
  * `--filename TEXT`: Der Dateiname, unter dem das Modell gespeichert wird.
  * `--set-civitai-api-token TEXT`: Setzt das CivitAI-API-Token für den Modelldownload.
  * `--set-hf-api-token TEXT`: Setzt das Hugging-Face-API-Token für den Modelldownload.
  * `--downloader TEXT`: Download-Backend: `httpx` (Standard) oder `aria2` (erfordert einen aria2-RPC-Server).
  * `--background`: Übergibt die Datenübertragung an einen Hintergrund-Worker und gibt sofort eine Download-ID zurück. Der Fortschritt lässt sich mit `comfy model download-status <id>` abfragen.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `download-status`

Zeigt den Fortschritt eines Downloads an, im Hintergrund oder im Vordergrund. **Nutzung** :
    
    
    $ comfy model download-status [OPTIONS] DOWNLOAD_ID
    

**Argumente** :

  * `DOWNLOAD_ID`: Die Download-ID. `download --background` gibt sie beim Start aus, und `comfy model downloads` listet sie für beide Arten. [erforderlich]

**Optionen** :

  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `downloads`

Listet alle Downloads dieses Workspace auf, den neuesten zuerst. Beide Arten erscheinen hier: Ein normales `comfy model download` beansprucht sein Ziel genauso wie eines mit `--background`, weshalb ein zweiter Lauf abgelehnt wird, statt in dieselbe Datei zu schreiben. Die ausgegebene Tabelle zeigt ID, Status, Prozent, Bytes, verstrichene Zeit und Ziel, daher ergänzen Sie `--json` (`comfy --json model downloads`), wenn Sie das Feld `kind` benötigen, das als Einziges die beiden Arten unterscheidet. Die erste Spalte ist die `ID`, die `download-status` und `download-cancel` erwarten; ein Vordergrund-Download, der keine ausgibt, ist hier trotzdem auffindbar. **Nutzung** :
    
    
    $ comfy model downloads [OPTIONS]
    

**Optionen** :

  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `download-cancel`

Beendet den Worker eines Hintergrund-Downloads und entfernt die unvollständige Datei. Nur für Hintergrund-Downloads: Ein laufender Vordergrund-Download wird mit `model_download_foreground_cancel` und dem Hinweis abgelehnt, im eigenen Terminal Strg-C zu drücken. Ein bereits beendeter Vordergrund-Eintrag wird hier weiterhin aufgeräumt. **Nutzung** :
    
    
    $ comfy model download-cancel [OPTIONS] DOWNLOAD_ID
    

**Argumente** :

  * `DOWNLOAD_ID`: Die Download-ID. `download --background` gibt sie beim Start aus, und `comfy model downloads` listet sie für beide Arten. [erforderlich]

**Optionen** :

  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `remove`

Entfernt ein oder mehrere heruntergeladene Modelle nach Namen oder über eine interaktive Auswahl. **Nutzung** :
    
    
    $ comfy model remove [OPTIONS]
    

**Optionen** :

  * `--relative-path TEXT`: Der relative Pfad vom aktuellen Workspace, in dem die Modelle gespeichert sind. [Standard: models]
  * `--model-names TEXT`: Liste der zu löschenden Modelldateinamen, durch Leerzeichen getrennt
  * `--confirm` / `--no-confirm`: Löschung bestätigen und die Rückfrage überspringen
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `list`

Listet lokale Modelle auf der Festplatte auf (Dateien, die bereits in den aktuellen Workspace heruntergeladen wurden). Für die Backend- und Cloud-Erkennung `comfy model list-folders` oder `list-folder` verwenden. **Nutzung** :
    
    
    $ comfy model list [OPTIONS]
    

**Optionen** :

  * `--relative-path TEXT`: Der relative Pfad vom aktuellen Workspace, in dem die Modelle gespeichert sind. [Standard: models]
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `list-folders`

Listet Modellordner im Backend bzw. in der Cloud auf, und zwar auf dem aufgelösten Server (Cloud: `/api/experiment/models`, lokaler Server: `/models`). Für Dateien, die bereits im Workspace liegen, `comfy model list` verwenden. **Nutzung** :
    
    
    $ comfy model list-folders [OPTIONS]
    

**Optionen** :

  * `--where TEXT`: Überschreibt den aufgelösten Routing-Modus.
  * `--host TEXT`: Server-Host (Standard: `COMFY_LOCAL_URL` oder `127.0.0.1`). Nur für lokale Ziele.
  * `--port INTEGER`: Server-Port (Standard: `COMFY_LOCAL_URL` oder `8188`). Nur für lokale Ziele.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `list-folder`

Listet Modelldateien in einem bestimmten Ordner im Backend bzw. in der Cloud auf, und zwar auf dem aufgelösten Server. Liefert je Eintrag name und pathIndex, ohne weitere Anreicherung. Für Dateien, die bereits im Workspace liegen, `comfy model list` verwenden. **Nutzung** :
    
    
    $ comfy model list-folder [OPTIONS] FOLDER
    

**Argumente** :

  * `FOLDER`: Ordnername (z. B. `loras`, `checkpoints`). [erforderlich]

**Optionen** :

  * `--where TEXT`: Überschreibt den aufgelösten Routing-Modus.
  * `--limit INTEGER`: Begrenzt die Ausgabe auf N Zeilen.
  * `--host TEXT`: Server-Host (Standard: `COMFY_LOCAL_URL` oder `127.0.0.1`). Nur für lokale Ziele.
  * `--port INTEGER`: Server-Port (Standard: `COMFY_LOCAL_URL` oder `8188`). Nur für lokale Ziele.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `search`

Sucht Modelle. Cloud: angereichert über `/api/assets`. Lokal: Dateinamenabgleich in allen `/models`-Ordnern, wobei `--type` auf einen davon eingrenzt. **Nutzung** :
    
    
    $ comfy model search [OPTIONS]
    

**Optionen** :

  * `--text TEXT` / `-t`: Vergleicht mit dem Modellnamen (Groß- und Kleinschreibung wird ignoriert). Jedes Wort muss vorkommen, in beliebiger Reihenfolge, wobei die Trennzeichen `-`, `_` und `.` ignoriert werden, sodass `wan 2.2` auch `wan2.2_t2v_model.safetensors` findet. Die Cloud schränkt zuerst mit dem längsten Fragment der Suchanfrage ein und greift nur dann auf die Suche zurück, die Trennzeichen ignoriert, wenn der erste Durchlauf nichts findet. Daher kann eine Datei, die erst nach Ignorieren der Trennzeichen passt, übersehen werden, wenn eine andere Datei direkt passt.
  * `--type TEXT`: Modelltyp: `lora`, `checkpoint`, `vae`, `controlnet` und weitere.
  * `--limit INTEGER`: Begrenzt die Anzahl der Ergebnisse. [Standard: 20]
  * `--include-public` / `--mine-only`: Nur Cloud: öffentliche bzw. geteilte Assets einschließen. Bei einem lokalen Ziel wird dieses Flag ignoriert. [Standard: include-public]
  * `--where TEXT`: Überschreibt den aufgelösten Routing-Modus.
  * `--host TEXT`: Server-Host (Standard: `COMFY_LOCAL_URL` oder `127.0.0.1`). Nur für lokale Ziele.
  * `--port INTEGER`: Server-Port (Standard: `COMFY_LOCAL_URL` oder `8188`). Nur für lokale Ziele.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `show`

Zeigt ein Modell nach exaktem Namen an. Gibt neben der aufbereiteten Zeile beide Metadaten-Blöcke unverändert aus. **Nutzung** :
    
    
    $ comfy model show [OPTIONS] NAME
    

**Argumente** :

  * `NAME`: Exakter Modelldateiname (z. B. `wan2.2_vae.safetensors`). [erforderlich]

**Optionen** :

  * `--where TEXT`: Überschreibt den aufgelösten Routing-Modus.
  * `--host TEXT`: Server-Host, zur Angleichung an die übrigen `models`-Verben. `show` benötigt den Cloud-Asset-Katalog, daher wird ein lokales Ziel (auch ein hier genanntes) als nicht unterstützt gemeldet.
  * `--port INTEGER`: Server-Port, zur Angleichung an die übrigen `models`-Verben. `show` benötigt den Cloud-Asset-Katalog, daher wird ein lokales Ziel (auch ein hier genanntes) als nicht unterstützt gemeldet.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `upload`

Lädt eine benannte `.safetensors`-Modelldatei (bis 25 GB) in die Modellbibliothek von Comfy Cloud hoch, damit ein auf Comfy Cloud ausgeführter Workflow sie laden kann. Es wird nur die benannte Datei hochgeladen, und der Upload gelingt erst, wenn der von Comfy Cloud berechnete Hash der gespeicherten Datei mit dem dieser Datei übereinstimmt. Ein abgebrochener Upload wird bei erneutem Lauf nur fortgesetzt, wenn der Server fortsetzbare Uploads anbietet und die gespeicherte Sitzung noch zu diesem Konto und Workspace passt; andernfalls beginnt die Übertragung von vorn. Zuerst `--dry-run` ausführen, um die sha256 der Datei zu sehen und zu prüfen, ob Comfy Cloud sie bereits hat. Die Obergrenze von 25 GB setzt fortsetzbare Uploads voraus; kann der Server nicht fortsetzen, fällt der Transfer auf einen einzelnen PUT zurück, der bis 2 GiB annimmt. **Nutzung** :
    
    
    $ comfy model upload [OPTIONS] FILE
    

**Argumente** :

  * `FILE`: Die `.safetensors`-Datei, die hochgeladen wird. [erforderlich]

**Optionen** :

  * `--type TEXT`: Modellordner, in dem die Datei abgelegt wird (z. B. `loras`, `checkpoints`, `vae`). `comfy model list-folders --where cloud` listet sie auf. [erforderlich]
  * `--workspace TEXT`: Die Comfy-Cloud-Workspace-ID, für die der Upload genehmigt wurde (`comfy cloud status`). Lädt diese Anmeldung in einen anderen Workspace hoch, wird nichts hochgeladen.
  * `--expected-sha256 TEXT`: Der sha256, den ein `--dry-run` gemeldet hat. Haben die Bytes der Datei ihn nicht mehr, wird nichts hochgeladen.
  * `--dry-run`: Prüft Datei, Ordner, Workspace und Bibliothek und meldet die sha256 der Datei sowie, ob Comfy Cloud sie bereits hat; es wird nichts hochgeladen.
  * `--yes` / `-y`: Ohne Rückfrage hochladen.
  * `--where TEXT`: Überschreibt den aufgelösten Routing-Modus.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/comfy-cli/reference.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/comfy-cli/reference)

[Loslegen](https://docs.comfy.org/de/comfy-cli/getting-started)[Fehlerbehebung](https://docs.comfy.org/de/comfy-cli/troubleshooting)
