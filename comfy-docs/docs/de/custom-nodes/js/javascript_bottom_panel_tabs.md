---
url: https://docs.comfy.org/de/custom-nodes/js/javascript_bottom_panel_tabs/
title: API f\u00fcr Tabs im unteren Panel von ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:53.611313+00:00
---

# API für Tabs im unteren Panel von ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/javascript_bottom_panel_tabs/

## Auf dieser Seite

Nach oben

  * Grundlegende Nutzung
  * Tab-Konfiguration
  * Interaktive Elemente
  * React-Komponenten verwenden
  * Standalone-Registrierung



JavaScript (UI)

# API für Tabs im unteren Panel von ComfyUI

Seite kopierenSeite kopieren

Fügen Sie mit der Bottom Panel Tabs API eigene Tabs zum unteren Panel von ComfyUI hinzu, inklusive interaktiver Elemente und React-Komponenten.

Seite kopierenSeite kopieren

Die Bottom Panel Tabs API ermöglicht es Erweiterungen, benutzerdefinierte Tabs zum unteren Panel der ComfyUI-Oberfläche hinzuzufügen. Das ist nützlich für Funktionen wie Protokolle, Debugging-Werkzeuge oder benutzerdefinierte Panels.

## Grundlegende Nutzung
    
    
    app.registerExtension({
      name: "MyExtension",
      bottomPanelTabs: [
        {
          id: "customTab",
          title: "Custom Tab",
          type: "custom",
          render: (el) => {
            el.innerHTML = '<div>This is my custom tab content</div>';
          }
        }
      ]
    });
    

## Tab-Konfiguration

Jeder Tab benötigt eine `id`, einen `title` und einen `type` sowie eine Render-Funktion:
    
    
    {
      id: string,              // Eindeutige Kennung für den Tab
      title: string,           // Angezeigter Titel des Tabs
      type: string,            // Tab-Typ (normalerweise "custom")
      icon?: string,           // Symbol-Klasse (optional)
      render: (element) => void // Funktion, die den Inhalt des Tabs füllt
    }
    

Die Funktion `render` erhält ein DOM-Element, in das Sie den Inhalt Ihres Tabs einfügen.

## Interaktive Elemente

Sie können interaktive Elemente wie Schaltflächen hinzufügen:
    
    
    app.registerExtension({
      name: "InteractiveTabExample",
      bottomPanelTabs: [
        {
          id: "controlsTab",
          title: "Controls",
          type: "custom",
          render: (el) => {
            el.innerHTML = `
              <div style="padding: 10px;">
                <button id="runBtn">Run Workflow</button>
              </div>
            `;
            
            // Event-Listener hinzufügen
            el.querySelector('#runBtn').addEventListener('click', () => {
              app.queuePrompt();
            });
          }
        }
      ]
    });
    

## React-Komponenten verwenden

Sie können React-Komponenten in Tabs des unteren Panels mounten:
    
    
    // React-Abhängigkeiten in Ihrer Erweiterung importieren
    import React from "react";
    import ReactDOM from "react-dom/client";
    
    // Einfache React-Komponente
    function TabContent() {
      const [count, setCount] = React.useState(0);
      
      return (
        <div style={{ padding: "10px" }}>
          <h3>React Component</h3>
          <p>Count: {count}</p>
          <button onClick={() => setCount(count + 1)}>Increment</button>
        </div>
      );
    }
    
    // Erweiterung mit React-Inhalt registrieren
    app.registerExtension({
      name: "ReactTabExample",
      bottomPanelTabs: [
        {
          id: "reactTab",
          title: "React Tab",
          type: "custom",
          render: (el) => {
            const container = document.createElement("div");
            container.id = "react-tab-container";
            el.appendChild(container);
            
            // React-Komponente mounten
            ReactDOM.createRoot(container).render(
              <React.StrictMode>
                <TabContent />
              </React.StrictMode>
            );
          }
        }
      ]
    });
    

## Standalone-Registrierung

Sie können Tabs auch außerhalb von `registerExtension` registrieren:
    
    
    app.extensionManager.registerBottomPanelTab({
      id: "standAloneTab",
      title: "Stand-Alone Tab",
      type: "custom",
      render: (el) => {
        el.innerHTML = '<div>This tab was registered independently</div>';
      }
    });
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/javascript_bottom_panel_tabs.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/javascript_bottom_panel_tabs)

[Badges im About-Panel](https://docs.comfy.org/de/custom-nodes/js/javascript_about_panel_badges)[Sidebar-Tabs](https://docs.comfy.org/de/custom-nodes/js/javascript_sidebar_tabs)
