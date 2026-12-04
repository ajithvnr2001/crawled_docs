---
url: https://docs.comfy.org/de/custom-nodes/js/javascript_overview/
title: JavaScript-Erweiterungen f\u00fcr den ComfyUI-Webclient - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:53.835505+00:00
---

# JavaScript-Erweiterungen für den ComfyUI-Webclient - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/javascript_overview/

## Auf dieser Seite

Nach oben

  * Den Comfy-Client erweitern
    * WEB_DIRECTORY exportieren
    * .js-Dateien einbinden
    * Eine Erweiterung registrieren



JavaScript (UI)

# JavaScript-Erweiterungen für den ComfyUI-Webclient

Seite kopierenSeite kopieren

So erweitern Sie den ComfyUI-Webclient mit JavaScript: WEB_DIRECTORY exportieren, .js-Dateien hinzufügen und Hooks mit app.registerExtension registrieren.

Seite kopierenSeite kopieren

## Den Comfy-Client erweitern

Comfy kann über einen Erweiterungsmechanismus geändert werden. Um eine Erweiterung hinzuzufügen, müssen Sie:

  * `WEB_DIRECTORY` aus Ihrem Python-Modul exportieren,
  * eine oder mehrere `.js`-Dateien in dieses Verzeichnis legen,
  * `app.registerExtension` verwenden, um Ihre Erweiterung zu registrieren.

Diese drei Schritte sind unten beschrieben. Wenn Sie wissen, wie Sie eine Erweiterung hinzufügen, sehen Sie sich die verfügbaren [Hooks](https://docs.comfy.org/de/custom-nodes/js/javascript_hooks) an, mit denen Ihr Code aufgerufen wird, lesen Sie die Beschreibung der verschiedenen [Comfy-Objekte](https://docs.comfy.org/de/custom-nodes/js/javascript_objects_and_hijacking), die Sie möglicherweise benötigen, oder springen Sie direkt zu einigen [Beispielcode-Snippets](https://docs.comfy.org/de/custom-nodes/js/javascript_examples).

### `WEB_DIRECTORY` exportieren

Der Comfy-Webclient kann erweitert werden, indem Sie ein Unterverzeichnis in Ihrem Custom-Node-Verzeichnis erstellen, das üblicherweise `js` genannt wird, und `WEB_DIRECTORY` exportieren. Ihre `__init_.py` enthält dann etwa Folgendes:
    
    
    WEB_DIRECTORY = "./js"
    __all__ = ["NODE_CLASS_MAPPINGS", "NODE_DISPLAY_NAME_MAPPINGS", "WEB_DIRECTORY"]
    

### `.js`-Dateien einbinden

Alle JavaScript-`.js`-Dateien werden vom Browser geladen, während die Comfy-Webseite geladen wird. Sie müssen die Datei, in der sich Ihre Erweiterung befindet, nicht angeben.

_Nur_ `.js`-Dateien werden der Webseite hinzugefügt. Auf andere Ressourcen (etwa `.css`-Dateien) können Sie unter `extensions/custom_node_subfolder/the_file.css` zugreifen und sie programmgesteuert hinzufügen.

Dieser Pfad enthält _nicht_ den Namen des Unterordners. Der Wert von `WEB_DIRECTORY` wird vom Server eingefügt.

### Eine Erweiterung registrieren

Die grundlegende Struktur einer Erweiterung besteht darin, das Hauptobjekt `app` von Comfy zu importieren und `app.registerExtension` aufzurufen. Dabei übergeben Sie ein Objekt mit einem eindeutigen `name` und einer oder mehreren Funktionen, die von Hooks im Comfy-Code aufgerufen werden. Eine vollständige, triviale und nervige Erweiterung könnte so aussehen:
    
    
    import { app } from "../../scripts/app.js";
    app.registerExtension({ 
    	name: "a.unique.name.for.a.useless.extension",
    	async setup() { 
    		alert("Setup complete!")
    	},
    })
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/javascript_overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/javascript_overview)

[Ausführungsmodell](https://docs.comfy.org/de/development/comfyui-server/execution_model_inversion_guide)[Hooks](https://docs.comfy.org/de/custom-nodes/js/javascript_hooks)
