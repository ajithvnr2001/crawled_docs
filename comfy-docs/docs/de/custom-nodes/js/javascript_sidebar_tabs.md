---
url: https://docs.comfy.org/de/custom-nodes/js/javascript_sidebar_tabs/
title: Tabs in der Seitenleiste - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.244692+00:00
---

# Tabs in der Seitenleiste - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/javascript_sidebar_tabs/

## Auf dieser Seite

Nach oben

  * Grundlegende Nutzung
  * Tab-Konfiguration
  * Symboloptionen
  * Beispiel für einen zustandsbehafteten Tab
  * React-Komponenten verwenden
  * Dynamische Aktualisierung von Inhalten



JavaScript (UI)

# Tabs in der Seitenleiste

Seite kopierenSeite kopieren

Erstellen Sie mit der Comfy Extension API eigene JavaScript-Tabs für die Seitenleiste. Mit Codebeispielen für React-Komponenten und dynamische Inhalte.

Seite kopierenSeite kopieren

Die Sidebar Tabs API ermöglicht es Erweiterungen, benutzerdefinierte Tabs zur Seitenleiste der ComfyUI-Oberfläche hinzuzufügen. Dies ist nützlich für Funktionen, die dauerhafte Sichtbarkeit und schnellen Zugriff erfordern.

## Grundlegende Nutzung
    
    
    app.extensionManager.registerSidebarTab({
      id: "customSidebar",
      icon: "icon-[lucide--compass]",
      title: "Custom Tab",
      tooltip: "My Custom Sidebar Tab",
      type: "custom",
      render: (el) => {
        el.innerHTML = '<div>This is my custom sidebar content</div>';
      }
    });
    

## Tab-Konfiguration

Jeder Tab erfordert mehrere Eigenschaften:
    
    
    {
      id: string,              // Eindeutige Kennung für den Tab
      icon: string,            // Symbol-Klasse für die Tab-Schaltfläche
      title: string,           // Titeltext für den Tab
      tooltip?: string,        // Tooltip-Text beim Hovern (optional)
      type: string,            // Tab-Typ (meist "custom")
      render: (element) => void // Funktion, die den Inhalt des Tabs füllt
    }
    

Die Funktion `render` erhält ein DOM-Element, in das Sie den Inhalt Ihres Tabs einfügen.

## Symboloptionen

Symbole für Tabs in der Seitenleiste verwenden Lucide-Symbolklassen in der Form `icon-[lucide--<icon-name>]` (z. B. `icon-[lucide--compass]`). Das Frontend erzeugt diese Klassen beim Build, daher sind nur die Lucide-Symbole verfügbar, die das Frontend selbst verwendet. Wenn ein Symbol nicht angezeigt wird, wählen Sie ein anderes Symbol oder definieren Sie Ihre eigene Symbolklasse in einem Stylesheet, das Ihre Erweiterung lädt. Klassen von PrimeIcons (`pi pi-*`) und Material Design Icons (`mdi mdi-*`) werden derzeit noch dargestellt, aber sie werden schrittweise entfernt. Verwenden Sie sie nicht in neuem Code. Siehe [Migration zur Entfernung von PrimeVue](https://docs.comfy.org/de/custom-nodes/js/primevue-removal-migration).

## Beispiel für einen zustandsbehafteten Tab

Sie können Tabs erstellen, die ihren Zustand beibehalten:
    
    
    app.extensionManager.registerSidebarTab({
      id: "statefulTab",
      icon: "icon-[lucide--list]",
      title: "Notes",
      type: "custom",
      render: (el) => {
        // Elemente erstellen
        const container = document.createElement('div');
        container.style.padding = '10px';
        
        const notepad = document.createElement('textarea');
        notepad.style.width = '100%';
        notepad.style.height = '200px';
        notepad.style.marginBottom = '10px';
        
        // Gespeicherten Inhalt laden, falls verfügbar
        const savedContent = localStorage.getItem('comfyui-notes');
        if (savedContent) {
          notepad.value = savedContent;
        }
        
        // Inhalt automatisch speichern
        notepad.addEventListener('input', () => {
          localStorage.setItem('comfyui-notes', notepad.value);
        });
        
        // Oberfläche zusammenbauen
        container.appendChild(notepad);
        el.appendChild(container);
      }
    });
    

## React-Komponenten verwenden

Sie können React-Komponenten in Seitenleisten-Tabs einbinden:
    
    
    // React-Abhängigkeiten in Ihrer Erweiterung importieren
    import React from "react";
    import ReactDOM from "react-dom/client";
    
    // Seitenleisten-Tab mit React-Inhalt registrieren
    app.extensionManager.registerSidebarTab({
      id: "reactSidebar",
      icon: "icon-[lucide--blocks]",
      title: "React Tab",
      type: "custom",
      render: (el) => {
        const container = document.createElement("div");
        container.id = "react-sidebar-container";
        el.appendChild(container);
        
        // Eine einfache React-Komponente definieren
        function SidebarContent() {
          const [count, setCount] = React.useState(0);
          
          return (
            <div style={{ padding: "10px" }}>
              <h3>React Sidebar</h3>
              <p>Count: {count}</p>
              <button onClick={() => setCount(count + 1)}>
                Increment
              </button>
            </div>
          );
        }
        
        // React-Komponente einbinden
        ReactDOM.createRoot(container).render(
          <React.StrictMode>
            <SidebarContent />
          </React.StrictMode>
        );
      }
    });
    

Ein reales Beispiel einer React-Anwendung, die als Seitenleisten-Tab integriert ist, finden Sie im [ComfyUI-Copilot-Projekt auf GitHub](https://github.com/AIDC-AI/ComfyUI-Copilot).

## Dynamische Aktualisierung von Inhalten

Sie können den Inhalt der Seitenleiste als Reaktion auf Änderungen im Node-Graph aktualisieren:
    
    
    app.extensionManager.registerSidebarTab({
      id: "dynamicSidebar",
      icon: "icon-[lucide--activity]",
      title: "Stats",
      type: "custom",
      render: (el) => {
        const container = document.createElement('div');
        container.style.padding = '10px';
        el.appendChild(container);
        
        // Funktion zum Aktualisieren der Statistiken
        function updateStats() {
          const stats = {
            nodes: app.graph._nodes.length,
            connections: Object.keys(app.graph.links).length
          };
          
          container.innerHTML = `
            <h3>Workflow Stats</h3>
            <ul>
              <li>Nodes: ${stats.nodes}</li>
              <li>Connections: ${stats.connections}</li>
            </ul>
          `;
        }
        
        // Erste Aktualisierung
        updateStats();
        
        // Auf Änderungen im Node-Graph achten
        const api = app.api;
        api.addEventListener("graphChanged", updateStats);
        
        // Listener entfernen, wenn der Tab zerstört wird
        return () => {
          api.removeEventListener("graphChanged", updateStats);
        };
      }
    });
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/javascript_sidebar_tabs.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/javascript_sidebar_tabs)

[Tabs im unteren Panel](https://docs.comfy.org/de/custom-nodes/js/javascript_bottom_panel_tabs)[Selection-Toolbox](https://docs.comfy.org/de/custom-nodes/js/javascript_selection_toolbox)
