---
url: https://docs.comfy.org/de/custom-nodes/js/context-menu-migration/
title: ComfyUI-Kontextmen\u00fc-API migrieren: Canvas- und Node-Men\u00fcs - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:53.506453+00:00
---

# ComfyUI-Kontextmenü-API migrieren: Canvas- und Node-Menüs - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/context-menu-migration/

## Auf dieser Seite

Nach oben

  * Canvas-Menüs migrieren
    * Alter Ansatz (veraltet)
    * Neuer Ansatz (empfohlen)
    * Wichtige Unterschiede
  * Node-Menüs migrieren
    * Alter Ansatz (veraltet)
    * Neuer Ansatz (empfohlen)
    * Wichtige Unterschiede
  * Häufige Muster
    * Bedingte Menüeinträge
    * Trennlinien hinzufügen
    * Untermenüs erstellen
    * Auf Zustand zugreifen
  * Fehlerbehebung
    * Alte API-Nutzung erkennen
    * Warnungen vor veralteten APIs verstehen
    * Erfolg der Migration überprüfen
    * Vollständiges Migrationsbeispiel
  * Weitere Ressourcen



Migrationsanleitungen

# ComfyUI-Kontextmenü-API migrieren: Canvas- und Node-Menüs

Seite kopierenSeite kopieren

Erweiterungen von veraltetem Monkey-Patching auf die Kontextmenü-API umstellen: Canvas- und Node-Menüs, bedingte Einträge, Untermenüs und Debugging-Tipps.

Seite kopierenSeite kopieren

Dieser Leitfaden hilft Ihnen beim Migrieren vom veralteten Monkey-Patching-Ansatz zur neuen Kontextmenü-Erweiterungs-API. Der alte Ansatz des Monkey-Patchings von `LGraphCanvas.prototype.getCanvasMenuOptions` und `nodeType.prototype.getExtraMenuOptions` ist veraltet:

Wenn in der Konsole Ihres Browsers Warnungen zu veralteten Funktionen erscheinen, verwendet Ihre Erweiterung die alte API und sollte migriert werden.

## Canvas-Menüs migrieren

### Alter Ansatz (veraltet)

Der alte Ansatz veränderte den Prototyp während der Einrichtung der Erweiterung:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      async setup() {
        // ❌ ALT: Monkey-Patching des Prototyps
        const original = LGraphCanvas.prototype.getCanvasMenuOptions
        LGraphCanvas.prototype.getCanvasMenuOptions = function() {
          const options = original.apply(this, arguments)
    
          options.push(null) // Trennlinie
          options.push({
            content: "My Custom Action",
            callback: () => {
              console.log("Action triggered")
            }
          })
    
          return options
        }
      }
    })
    

### Neuer Ansatz (empfohlen)

Der neue Ansatz verwendet einen eigenen Erweiterungs-Hook:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      // ✅ NEU: Den Hook getCanvasMenuItems verwenden
      getCanvasMenuItems(canvas) {
        return [
          null, // Trennlinie
          {
            content: "My Custom Action",
            callback: () => {
              console.log("Action triggered")
            }
          }
        ]
      }
    })
    

### Wichtige Unterschiede

Alter Ansatz| Neuer Ansatz  
---|---  
Wird in `setup()` geändert| Verwendet den Hook `getCanvasMenuItems()`  
Umhüllt die vorhandene Funktion| Gibt Menüeinträge direkt zurück  
Ändert das Array `options`| Gibt ein neues Array zurück  
Zugriff auf Canvas über `this`| Canvas wird als Parameter übergeben  
  
## Node-Menüs migrieren

### Alter Ansatz (veraltet)

Der alte Ansatz veränderte den Prototyp des Node-Typs:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      async beforeRegisterNodeDef(nodeType, nodeData, app) {
        if (nodeType.comfyClass === "KSampler") {
          // ❌ ALT: Monkey-Patching des Node-Prototyps
          const original = nodeType.prototype.getExtraMenuOptions
          nodeType.prototype.getExtraMenuOptions = function(canvas, options) {
            original?.apply(this, arguments)
    
            options.push({
              content: "Randomize Seed",
              callback: () => {
                const seedWidget = this.widgets.find(w => w.name === "seed")
                if (seedWidget) {
                  seedWidget.value = Math.floor(Math.random() * 1000000)
                }
              }
            })
          }
        }
      }
    })
    

### Neuer Ansatz (empfohlen)

Der neue Ansatz verwendet einen dedizierten Hook für Erweiterungen:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      // ✅ NEU: Verwenden Sie den Hook getNodeMenuItems
      getNodeMenuItems(node) {
        const items = []
    
        // Elemente nur für bestimmte Node-Typen hinzufügen
        if (node.comfyClass === "KSampler") {
          items.push({
            content: "Randomize Seed",
            callback: () => {
              const seedWidget = node.widgets.find(w => w.name === "seed")
              if (seedWidget) {
                seedWidget.value = Math.floor(Math.random() * 1000000)
              }
            }
          })
        }
    
        return items
      }
    })
    

### Wichtige Unterschiede

Alter Ansatz| Neuer Ansatz  
---|---  
Wird in `beforeRegisterNodeDef()` geändert| Verwendet den Hook `getNodeMenuItems()`  
Typspezifisch über eine `if`-Prüfung| Typspezifisch über eine `if`-Prüfung im Hook  
Ändert das `options`-Array| Gibt ein neues Array zurück  
Zugriff auf den Node über `this`| Node wird als Parameter übergeben  
  
## Häufige Muster

### Bedingte Menüeinträge

Beide Ansätze unterstützen bedingte Einträge, aber die neue API ist übersichtlicher:
    
    
    // ✅ NEU: Saubere bedingte Logik
    getCanvasMenuItems(canvas) {
      const items = []
    
      if (canvas.selectedItems.size > 0) {
        items.push({
          content: `Process ${canvas.selectedItems.size} Selected Nodes`,
          callback: () => {
            // Nodes verarbeiten
          }
        })
      }
    
      return items
    }
    

### Trennlinien hinzufügen

Trennlinien werden in beiden Ansätzen auf die gleiche Weise hinzugefügt:
    
    
    getCanvasMenuItems(canvas) {
      return [
        null, // Trennlinie (horizontale Linie)
        {
          content: "My Action",
          callback: () => {}
        }
      ]
    }
    

### Untermenüs erstellen

Zum Erstellen von Untermenüs wird die deklarative Eigenschaft `submenu` empfohlen:
    
    
    getNodeMenuItems(node) {
      return [
        {
          content: "Advanced Options",
          submenu: {
            options: [
              { content: "Option 1", callback: () => {} },
              { content: "Option 2", callback: () => {} }
            ]
          }
        }
      ]
    }
    

Dieser deklarative Ansatz ist übersichtlicher und entspricht den Mustern, die in der gesamten ComfyUI-Codebasis verwendet werden.

Ein callbackbasierter Ansatz mit `has_submenu: true` und `new LiteGraph.ContextMenu()` wird zwar ebenfalls unterstützt, die deklarative Eigenschaft `submenu` ist jedoch wegen der besseren Wartbarkeit vorzuziehen.

### Auf Zustand zugreifen
    
    
    // ✅ NEU: Der Zugriff auf den Zustand ist klarer
    getCanvasMenuItems(canvas) {
      // Auf Canvas-Eigenschaften zugreifen
      const selectedCount = canvas.selectedItems.size
      const graphMousePos = canvas.graph_mouse
    
      return [/* menu items */]
    }
    
    getNodeMenuItems(node) {
      // Auf Node-Eigenschaften zugreifen
      const nodeType = node.comfyClass
      const isDisabled = node.mode === 2
      const widgets = node.widgets
    
      return [/* menu items */]
    }
    

## Fehlerbehebung

### Alte API-Nutzung erkennen

Achten Sie in Ihrem Code auf diese Muster:
    
    
    // ❌ Anzeichen für die alte API:
    LGraphCanvas.prototype.getCanvasMenuOptions = function() { /* ... */ }
    nodeType.prototype.getExtraMenuOptions = function() { /* ... */ }
    

### Warnungen vor veralteten APIs verstehen

Wenn Sie diese Warnung in der Konsole sehen:
    
    
    [DEPRECATED] Monkey-patching getCanvasMenuOptions is deprecated. (Extension: "MyExtension")
    Please use the new context menu API instead.
    See: https://docs.comfy.org/custom-nodes/js/context-menu-migration
    

verwendet Ihre Erweiterung den alten Ansatz und sollte migriert werden.

### Erfolg der Migration überprüfen

Nach der Migration:

  1. Alle Prototyp-Änderungen aus `setup()` und `beforeRegisterNodeDef()` entfernen
  2. Die Hooks `getCanvasMenuItems()` und/oder `getNodeMenuItems()` hinzufügen
  3. Testen, ob Ihre Menüeinträge weiterhin korrekt angezeigt werden
  4. Sicherstellen, dass in der Konsole keine Warnungen vor veralteten APIs erscheinen



### Vollständiges Migrationsbeispiel

**VOR:**
    
    
    app.registerExtension({
      name: "MyExtension",
      async setup() {
        const original = LGraphCanvas.prototype.getCanvasMenuOptions
        LGraphCanvas.prototype.getCanvasMenuOptions = function() {
          const options = original.apply(this, arguments)
          options.push({ content: "Action", callback: () => {} })
          return options
        }
      },
      async beforeRegisterNodeDef(nodeType) {
        if (nodeType.comfyClass === "KSampler") {
          const original = nodeType.prototype.getExtraMenuOptions
          nodeType.prototype.getExtraMenuOptions = function(_, options) {
            original?.apply(this, arguments)
            options.push({ content: "Node Action", callback: () => {} })
          }
        }
      }
    })
    

**NACH:**
    
    
    app.registerExtension({
      name: "MyExtension",
      getCanvasMenuItems(canvas) {
        return [
          { content: "Action", callback: () => {} }
        ]
      },
      getNodeMenuItems(node) {
        if (node.comfyClass === "KSampler") {
          return [
            { content: "Node Action", callback: () => {} }
          ]
        }
        return []
      }
    })
    

## Weitere Ressourcen

  * [Kommentierte Beispiele](https://docs.comfy.org/de/custom-nodes/js/javascript_examples): Weitere Beispiele zur Verwendung der neuen API
  * [Erweiterungs-Hooks](https://docs.comfy.org/de/custom-nodes/js/javascript_hooks): Vollständige Liste der verfügbaren Erweiterungs-Hooks
  * [Befehle und Tastenkürzel](https://docs.comfy.org/de/custom-nodes/js/javascript_commands_keybindings): Fügen Sie Ihren Menüaktionen Tastenkürzel hinzu



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/context-menu-migration.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/context-menu-migration)

[V3-Migration](https://docs.comfy.org/de/custom-nodes/v3_migration)[Node-ID-Migration](https://docs.comfy.org/de/custom-nodes/js/node-id-migration)
