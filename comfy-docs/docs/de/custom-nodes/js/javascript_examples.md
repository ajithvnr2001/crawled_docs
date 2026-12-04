---
url: https://docs.comfy.org/de/custom-nodes/js/javascript_examples/
title: JavaScript-Beispiele f\u00fcr Custom Nodes: Men\u00fcs, Events und Hooks - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:53.790993+00:00
---

# JavaScript-Beispiele für Custom Nodes: Menüs, Events und Hooks - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/javascript_examples/

## Auf dieser Seite

Nach oben

  * Rechtsklick-Menüs
    * Hintergrundmenü
    * Node-Menü
    * Untermenüs
  * UI-Events erfassen
  * Erkennen, wann ein Workflow startet
  * Erkennen eines unterbrochenen Workflows
  * Klicks auf Ihren Node abfangen



JavaScript (UI)

# JavaScript-Beispiele für Custom Nodes: Menüs, Events und Hooks

Seite kopierenSeite kopieren

JavaScript-Beispiele für ComfyUI: Rechtsklickmenüs, Untermenüs, UI-Events, Hooks für Workflow-Start und Unterbrechen sowie Node-Klicks für Custom Nodes und UI.

Seite kopierenSeite kopieren

Eine wachsende Sammlung von Fragmenten mit Beispielcode…

## Rechtsklick-Menüs

### Hintergrundmenü

Das Haupt-Hintergrundmenü (Rechtsklick auf den Canvas) wird durch einen Aufruf von `LGraphCanvas.getCanvasMenuOptions` erzeugt. Der übliche Weg, es anzupassen, besteht darin, die Methode `getCanvasMenuItems` in Ihrer Erweiterung zu implementieren:
    
    
    app.registerExtension({
      name: "MyExtension",
      getCanvasMenuItems(canvas) {
        const items = []
        items.push(null) // fügt einen Trenner ein
        items.push({
          content: "The text for the menu",
          callback: async () => {
            // beliebige Aktion ausführen
          }
        })
        return items
      }
    });
    

### Node-Menü

Wenn Sie mit der rechten Maustaste auf einen Node klicken, wird das Menü auf ähnliche Weise durch `node.getExtraMenuOptions` erzeugt. Der übliche Weg ist, die Methode `getNodeMenuItems` in Ihrer Erweiterung zu implementieren:
    
    
    app.registerExtension({
      name: "MyExtension",
      getNodeMenuItems(node) {
        const items = []
    
        // Bei Bedarf können Sie nach Node-Typ filtern
        if (node.comfyClass === "MyNodeClass") {
          items.push({
            content: "Do something fun",
            callback: async () => {
              // unterhaltsame Aktion
            }
          })
        }
    
        return items
      }
    });
    

### Untermenüs

Wenn Sie ein Untermenü benötigen, verwenden Sie die Eigenschaft `submenu` mit einem `options`-Array:
    
    
    app.registerExtension({
      name: "MyExtension",
      getCanvasMenuItems(canvas) {
        const items = []
        items.push({
          content: "Menu with options",
          submenu: {
            options: [
              {
                content: "option 1",
                callback: (v) => {
                  // etwas mit v anstellen
                }
              },
              {
                content: "option 2",
                callback: (v) => {
                  // etwas mit v anstellen
                }
              },
              {
                content: "option 3",
                callback: (v) => {
                  // etwas mit v anstellen
                }
              }
            ]
          }
        })
        return items
      }
    });
    

## UI-Events erfassen

Das funktioniert genau wie erwartet: Suchen Sie das UI-Element im DOM und fügen Sie einen eventListener hinzu. `setup()` ist ein guter Ort dafür, da die Seite zu diesem Zeitpunkt vollständig geladen ist. Um beispielsweise einen Klick auf die Schaltfläche „Queue“ zu erkennen:
    
    
    function queue_button_pressed() { console.log("Queue button was pressed!") }
    document.getElementById("queue-button").addEventListener("click", queue_button_pressed);
    

## Erkennen, wann ein Workflow startet

Dies ist eines von vielen `api`-Events:
    
    
    import { api } from "../../scripts/api.js";
    /* in setup() */
        function on_execution_start() { 
            /* beliebige Aktion ausführen */
        }
        api.addEventListener("execution_start", on_execution_start);
    

## Erkennen eines unterbrochenen Workflows

**Veraltet:** Das unten gezeigte Muster zum Abfangen der API ist veraltet und kann sich in naher Zukunft jederzeit ändern. Verwenden Sie nach Möglichkeit die offiziellen [Erweiterungs-Hooks](https://docs.comfy.org/de/custom-nodes/js/javascript_hooks) und API-Event-Listener.

Ein einfaches Beispiel für das Abfangen der API:
    
    
    import { api } from "../../scripts/api.js";
    /* in setup() */
        const original_api_interrupt = api.interrupt;
        api.interrupt = function () {
            /* Etwas tun, bevor die ursprüngliche Methode aufgerufen wird */
            original_api_interrupt.apply(this, arguments);
            /* Oder danach */
        }
    

## Klicks auf Ihren Node abfangen

**Veraltet:** Das unten gezeigte Muster zum Abfangen von Node-Methoden ist veraltet und kann sich in naher Zukunft jederzeit ändern. Verwenden Sie nach Möglichkeit die offiziellen [Erweiterungs-Hooks](https://docs.comfy.org/de/custom-nodes/js/javascript_hooks).

`node` verfügt über eine mouseDown-Methode, die Sie abfangen können. Diesmal achten wir darauf, jeden Rückgabewert weiterzugeben.
    
    
    async nodeCreated(node) {
        if (node?.comfyClass === "My Node Name") {
            const original_onMouseDown = node.onMouseDown;
            node.onMouseDown = function( e, pos, canvas ) {
                alert("ouch!");
                return original_onMouseDown?.apply(this, arguments);
            }        
        }
    }
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/javascript_examples.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/javascript_examples)

[Canvas-Zeiger-API](https://docs.comfy.org/de/custom-nodes/js/canvas-pointer-api)[i18n-Support](https://docs.comfy.org/de/custom-nodes/i18n)
