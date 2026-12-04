---
url: https://docs.comfy.org/de/comfy-cli/reference/
title: Referenz f\u00fcr Comfy CLI-Befehle - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:52.238923+00:00
---

# Referenz für Comfy CLI-Befehle - ComfyUI

> Source: https://docs.comfy.org/de/comfy-cli/reference/

## Auf dieser Seite

Nach oben

  * CLI
  * Generieren (Partner-Nodes) - Beta
    * list
    * schema
    * refresh
    * upload
    * resume
    * Modell-Aliase (Auswahl)
  * Nodes
    * deps-in-workflow
    * disable
    * enable
    * fix
    * install
    * install-deps
    * reinstall
    * restore-dependencies
    * restore-snapshot
    * save-snapshot
    * show
    * simple-show
    * uninstall
    * update
  * Modelle
    * download
    * list
    * remove



Comfy CLI

# Referenz für Comfy CLI-Befehle

Seite kopierenSeite kopieren

Vollständige Referenz zur Comfy CLI: Installationsbefehle, Node-Verwaltung und Modell-Downloads für die Arbeit mit ComfyUI im Terminal.

Seite kopierenSeite kopieren

# CLI

## Generieren (Partner-Nodes) - Beta

**`comfy generate` ist in der Beta-Phase.** Flag-Namen, Modell-Aliase und Ausgabeformate können sich ändern. Die zugrunde liegenden Partner-Endpunkte sind stabil, die CLI-Oberfläche entwickelt sich jedoch noch weiter. Geben Sie Feedback im [comfy-cli GitHub-Repository](https://github.com/Comfy-Org/comfy-cli/issues).

**Nutzung** :
    
    
    $ comfy generate [OPTIONS] <MODEL_OR_ACTION> [--<param> value]...
    

`<MODEL_OR_ACTION>` ist entweder:

  * Ein **Modell-Alias** (z. B. `flux-pro`, `ideogram-edit`, `kling`, `dalle`): ruft dieses Partnermodell direkt auf.
  * Eine **reservierte Aktion** : `list`, `schema`, `refresh`, `upload`, `resume`.

Alles, was nicht zu den reservierten Aktionen gehört, wird als Modell-Alias behandelt, und die Anfrage wird an den entsprechenden Partner-Endpunkt gesendet. **Authentifizierung** : Legen Sie die Umgebungsvariable `COMFY_API_KEY` fest, oder übergeben Sie bei jedem Aufruf `--api-key <KEY>`. Einen Schlüssel erhalten Sie unter [platform.comfy.org](https://platform.comfy.org). **Flags auf Ausführungsebene** (funktionieren mit jedem Modell):

  * `--download PATH`: Speichert das Ergebnisbild bzw. -video unter `PATH`.
  * `--async`: Sendet den Job ab und gibt sofort eine Job-ID zurück, statt bis zum Abschluss zu pollen. Später fortsetzen mit `comfy generate resume <model> <job_id>`.
  * `--json`: Gibt die rohe API-Antwort als JSON aus (nützlich für Skripte).
  * `--timeout SECONDS`: Überschreibt das standardmäßige Polling-Timeout von 300s.
  * `--api-key KEY`: Inline-API-Schlüssel (überschreibt `COMFY_API_KEY`).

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
`flux-fill`, `flux-expand`, `flux-canny`, `flux-depth`| BFL| inpaint / outpaint / controlnet  
`ideogram`, `ideogram-edit`, `ideogram-remix`, `ideogram-reframe`, `ideogram-bg`| Ideogram| Text zu Bild / Bildbearbeitung  
`dalle`, `dalle-edit`| OpenAI| Text zu Bild / Bildbearbeitung  
`stability-ultra`, `stability-sd3`, `stability-upscale`, `stability-upscale-creative`, `stability-upscale-fast`| Stability| Text zu Bild / upscale  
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
    

**Optionen** :

  * `--install-completion`: Installiert die Vervollständigung für die aktuelle Shell.
  * `--show-completion`: Zeigt die Vervollständigung für die aktuelle Shell an, damit Sie sie kopieren oder die Installation anpassen können.
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.

**Befehle** :

  * `deps-in-workflow`
  * `disable`
  * `enable`
  * `fix`
  * `install`
  * `install-deps`
  * `reinstall`
  * `restore-dependencies`
  * `restore-snapshot`
  * `save-snapshot`: Speichert einen Snapshot der aktuellen ComfyUI-Umgebung…
  * `show`
  * `simple-show`
  * `uninstall`
  * `update`



### `deps-in-workflow`

**Nutzung** :
    
    
    $ deps-in-workflow [OPTIONS]
    

**Optionen** :

  * `--workflow TEXT`: Workflow-Datei (.json/.png) [erforderlich]
  * `--output TEXT`: Workflow-Datei (.json/.png) [erforderlich]
  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `disable`

**Nutzung** :
    
    
    $ disable [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Custom Nodes deaktivieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `enable`

**Nutzung** :
    
    
    $ enable [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Custom Nodes aktivieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `fix`

**Nutzung** :
    
    
    $ fix [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Abhängigkeiten für die angegebenen Custom Nodes reparieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `install`

**Nutzung** :
    
    
    $ install [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Custom Nodes installieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `install-deps`

**Nutzung** :
    
    
    $ install-deps [OPTIONS]
    

**Optionen** :

  * `--deps TEXT`: Datei mit Abhängigkeitsspezifikation (.json)
  * `--workflow TEXT`: Workflow-Datei (.json/.png)
  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `reinstall`

**Nutzung** :
    
    
    $ reinstall [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Custom Nodes neu installieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `restore-dependencies`

**Nutzung** :
    
    
    $ restore-dependencies [OPTIONS]
    

**Optionen** :

  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `restore-snapshot`

**Nutzung** :
    
    
    $ restore-snapshot [OPTIONS] PATH
    

**Argumente** :

  * `PATH`: [erforderlich]

**Optionen** :

  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `save-snapshot`

Speichert einen Snapshot der aktuellen ComfyUI-Umgebung **Nutzung** :
    
    
    $ save-snapshot [OPTIONS]
    

**Optionen** :

  * `--output TEXT`: Pfad der Ausgabedatei angeben. (.json/.yaml)
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `show`

**Nutzung** :
    
    
    $ show [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: [installed|enabled|not-installed|disabled|all|snapshot|snapshot-list] [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `simple-show`

**Nutzung** :
    
    
    $ simple-show [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: [installed|enabled|not-installed|disabled|all|snapshot|snapshot-list] [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `uninstall`

**Nutzung** :
    
    
    $ uninstall [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Custom Nodes deinstallieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



### `update`

**Nutzung** :
    
    
    $ update [OPTIONS] ARGS...
    

**Argumente** :

  * `ARGS...`: Custom Nodes aktualisieren [erforderlich]

**Optionen** :

  * `--channel TEXT`: Betriebsmodus angeben
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Zeigt diese Meldung und beendet den Vorgang.



## Modelle

**Nutzung** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

**Optionen** :

  * `--install-completion`: Installiert die Vervollständigung für die aktuelle Shell.
  * `--show-completion`: Zeigt die Vervollständigung für die aktuelle Shell an, um sie zu kopieren oder die Installation anzupassen.
  * `--help`: Zeigt diese Meldung an und beendet das Programm.

**Befehle** :

  * `download`: Lädt ein Modell in einen angegebenen relativen…
  * `list`: Zeigt eine Liste aller derzeit heruntergeladenen Modelle…
  * `remove`: Entfernt ein oder mehrere heruntergeladene Modelle,…



### `download`

Lädt ein Modell in einen angegebenen relativen Pfad herunter, sofern es nicht bereits heruntergeladen wurde. **Nutzung** :
    
    
    $ download [OPTIONS]
    

**Optionen** :

  * `--url TEXT`: Die URL, von der das Modell heruntergeladen wird [erforderlich]
  * `--relative-path TEXT`: Der relative Pfad vom aktuellen Workspace, in dem das Modell installiert wird. [Standard: models/checkpoints]
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `list`

Zeigt eine Liste aller derzeit heruntergeladenen Modelle in Tabellenform an. **Nutzung** :
    
    
    $ list [OPTIONS]
    

**Optionen** :

  * `--relative-path TEXT`: Der relative Pfad vom aktuellen Workspace, in dem die Modelle gespeichert sind. [Standard: models/checkpoints]
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



### `remove`

Entfernt ein oder mehrere heruntergeladene Modelle, entweder durch direkte Angabe oder über eine interaktive Auswahl. **Nutzung** :
    
    
    $ remove [OPTIONS]
    

**Optionen** :

  * `--relative-path TEXT`: Der relative Pfad vom aktuellen Workspace, in dem die Modelle gespeichert sind. [Standard: models/checkpoints]
  * `--model-names TEXT`: Liste der zu löschenden Modell-Dateinamen, durch Leerzeichen getrennt
  * `--help`: Zeigt diese Meldung an und beendet das Programm.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/comfy-cli/reference.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/comfy-cli/reference)

[Loslegen](https://docs.comfy.org/de/comfy-cli/getting-started)[Fehlerbehebung](https://docs.comfy.org/de/comfy-cli/troubleshooting)
