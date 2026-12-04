---
url: https://docs.comfy.org/de/manager/configuration/
title: ComfyUI-Manager-Konfiguration - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:32.293839+00:00
---

# ComfyUI-Manager-Konfiguration - ComfyUI

> Source: https://docs.comfy.org/de/manager/configuration/

## Auf dieser Seite

Nach oben

  * Konfigurationspfade
    * Konfigurationsdateien
  * Optionen in config.ini
    * Netzwerkmodi
    * Sicherheitsstufen
    * Risikostufen für Funktionen
  * Umgebungsvariablen
    * Beispiele
  * Erweiterte Konfiguration
    * Downgrade bestimmter Pakete verhindern
    * Benutzerdefiniertes pip-Mapping
    * Installation bestimmter pip-Pakete verhindern
    * pip-Installation automatisch wiederherstellen
    * aria2 als Downloader verwenden
  * Konfiguration von extra_model_paths.yaml
  * CLI-Werkzeuge



ComfyUI-Manager

# ComfyUI-Manager-Konfiguration

Seite kopierenSeite kopieren

ComfyUI-Manager-Konfiguration: config.ini-Pfade und -Optionen, Sicherheitsstufen und der geschützte Systempfad ab V3.38.

Seite kopierenSeite kopieren

## Konfigurationspfade

Ab V3.38 verwendet der Manager für erhöhte Sicherheit einen geschützten Systempfad.

ComfyUI-Version| Manager-Pfad  
---|---  
v0.3.76+ (mit System User API)| `<USER_DIRECTORY>/__manager/`  
Ältere Versionen| `<USER_DIRECTORY>/default/ComfyUI-Manager/`  
  
Wenn Sie den Manager ohne Optionen ausführen, ist der Pfad `<USER_DIRECTORY>` standardmäßig `ComfyUI/user`. Er lässt sich mit `--user-directory <USER_DIRECTORY>` festlegen.

### Konfigurationsdateien

Datei| Beschreibung  
---|---  
`config.ini`| Grundlegende Konfiguration  
`channels.list`| Konfigurierbare Kanallisten  
`pip_overrides.json`| Benutzerdefinierte pip-Paketzuordnungen  
`pip_blacklist.list`| Pakete, deren Installation verhindert wird  
`pip_auto_fix.list`| Pakete, die automatisch wiederhergestellt werden  
`snapshots/`| Gespeicherte Snapshot-Dateien  
`startup-scripts/`| Startskript-Dateien  
`components/`| Komponentendateien  
  
## Optionen in config.ini

Ändern Sie die Datei `config.ini`, um Einstellungen anzuwenden. Der Pfad wird in den Protokollmeldungen beim Start angezeigt.
    
    
    [default]
    git_exe = <path to git executable>
    use_uv = <True/False - use uv instead of pip>
    default_cache_as_channel_url = <True/False - retrieve DB designated as channel_url at startup>
    bypass_ssl = <True/False - disable SSL if errors occur>
    file_logging = <True/False - create log file>
    windows_selector_event_loop_policy = <True/False - fix event loop errors on Windows>
    model_download_by_agent = <True/False - use agent for model downloads>
    downgrade_blacklist = <comma-separated list of packages to prevent downgrades>
    security_level = <strong|normal|normal-|weak>
    always_lazy_install = <True/False - perform dependency installation on restart>
    network_mode = <public|private|offline>
    

### Netzwerkmodi

Modus| Beschreibung  
---|---  
`public`| Standardmäßige öffentliche Netzwerkumgebung  
`private`| Geschlossenes Netzwerk mit privater Node-DB, konfiguriert über `channel_url` (nutzt den Cache, falls verfügbar)  
`offline`| Keine externen Verbindungen (nutzt den Cache, falls verfügbar)  
  
### Sicherheitsstufen

Stufe| Beschreibung  
---|---  
`strong`| Erlaubt keine risikoreichen Funktionen der hohen und mittleren Stufe  
`normal`| Erlaubt keine risikoreichen Funktionen der hohen Stufe; Funktionen der mittleren Stufe sind verfügbar  
`normal-`| Erlaubt keine risikoreichen Funktionen der hohen Stufe, wenn `--listen` angegeben ist und nicht mit `127.` beginnt; Funktionen der mittleren Stufe sind verfügbar  
`weak`| Alle Funktionen verfügbar  
  
#### Risikostufen für Funktionen

Risikostufe| Funktionen  
---|---  
**Hoch**|  Installation per Git-URL, pip install, Installation von Custom Nodes außerhalb des Standardkanals, Custom Nodes reparieren  
**Mittel**|  Deinstallieren/Aktualisieren, Installation von Custom Nodes im Standardkanal, Snapshot wiederherstellen/entfernen, Neustarten  
**Niedrig**|  ComfyUI aktualisieren  
  
## Umgebungsvariablen

Variable| Beschreibung  
---|---  
`COMFYUI_PATH`| Installationspfad von ComfyUI  
`GITHUB_ENDPOINT`| Reverse-Proxy für den GitHub-Zugriff  
`HF_ENDPOINT`| Reverse-Proxy für den Hugging-Face-Zugriff  
  
### Beispiele

GitHub-Anfragen über einen Proxy umleiten:
    
    
    GITHUB_ENDPOINT=https://mirror.ghproxy.com/https://github.com
    

Hugging-Face-Endpunkt ändern:
    
    
    HF_ENDPOINT=https://some-hf-mirror.com
    

## Erweiterte Konfiguration

### Downgrade bestimmter Pakete verhindern

Listen Sie die Paketnamen im Abschnitt `downgrade_blacklist` der Datei `config.ini` auf, getrennt durch Kommas:
    
    
    downgrade_blacklist = diffusers, kornia
    

### Benutzerdefiniertes pip-Mapping

Erstellen Sie eine Datei `pip_overrides.json`, um die Installation bestimmter pip-Pakete auf benutzerdefinierte Installationen umzuleiten. Das Format entnehmen Sie der Datei `pip_overrides.json.template`.

### Installation bestimmter pip-Pakete verhindern

Listen Sie die Paketnamen jeweils in einer eigenen Zeile in der Datei `pip_blacklist.list` auf.

### pip-Installation automatisch wiederherstellen

Listen Sie die pip-Spezifikationen in `pip_auto_fix.list` auf (ähnlich wie `requirements.txt`). Die angegebenen Versionen werden automatisch wiederhergestellt, wenn ComfyUI gestartet wird oder wenn während der Installation von Custom Nodes Versionen nicht mehr übereinstimmen. `--index-url` kann verwendet werden.

### aria2 als Downloader verwenden

Für schnellere Downloads können Sie den ComfyUI-Manager so konfigurieren, dass aria2 verwendet wird. Siehe die [Anleitung zur aria2-Einrichtung](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/use_aria2.md).

## Konfiguration von extra_model_paths.yaml

Die folgenden Einstellungen werden auf Basis des Abschnitts angewendet, der als `is_default` markiert ist:

  * `custom_nodes`: Pfad für die Installation von Custom Nodes
  * `download_model_base`: Pfad zum Herunterladen von Modellen



## CLI-Werkzeuge

ComfyUI-Manager stellt mit `cm-cli` ein Befehlszeilen-Werkzeug bereit, mit dem Sie die Funktionen des Managers nutzen können, ohne ComfyUI auszuführen. Das ist nützlich, um die Installation von Custom Nodes zu automatisieren und Installationen in Headless-Umgebungen zu verwalten. Eine ausführliche Dokumentation zu cm-cli finden Sie im [offiziellen cm-cli-Leitfaden](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/cm-cli.md). Für eine umfassendere CLI-Erfahrung können Sie [comfy-cli](https://docs.comfy.org/de/comfy-cli/getting-started) verwenden.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/manager/configuration.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/manager/configuration)

[legacy UI](https://docs.comfy.org/de/manager/legacy-ui)[Fehlerbehebung](https://docs.comfy.org/de/manager/troubleshooting)
