---
url: https://docs.comfy.org/de/custom-nodes/js/javascript_dialog/
title: ComfyUI Dialog API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:53.556458+00:00
---

# ComfyUI Dialog API - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/javascript_dialog/

## Auf dieser Seite

Nach oben

  * Grundlegende Nutzung
    * Prompt-Dialog
    * Bestätigungsdialog
  * API-Referenz
    * Prompt
    * Bestätigen



JavaScript (UI)

# ComfyUI Dialog API

Seite kopierenSeite kopieren

Nutzen Sie die Dialog API von ComfyUI für standardisierte Prompt- und Bestätigungsdialoge unter Desktop und Web, mit Beispielen und vollständiger API-Referenz.

Seite kopierenSeite kopieren

Die Dialog API stellt standardisierte Dialoge bereit, die unter Desktop- und Webumgebungen konsistent funktionieren. Für Erweiterungsautoren sind die Methoden `prompt` und `confirm` besonders nützlich.

## Grundlegende Nutzung

### Prompt-Dialog
    
    
    // Prompt-Dialog anzeigen
    app.extensionManager.dialog.prompt({
      title: "User Input",
      message: "Please enter your name:",
      defaultValue: "User"
    }).then(result => {
      if (result !== null) {
        console.log(`Input: ${result}`);
      }
    });
    

### Bestätigungsdialog
    
    
    // Bestätigungsdialog anzeigen
    app.extensionManager.dialog.confirm({
      title: "Confirm Action",
      message: "Are you sure you want to continue?",
      type: "default"
    }).then(result => {
      console.log(result ? "User confirmed" : "User cancelled");
    });
    

## API-Referenz

### Prompt
    
    
    app.extensionManager.dialog.prompt({
      title: string,             // Dialogtitel
      message: string,           // Anzuzeigende Nachricht/Frage
      defaultValue?: string      // Anfangswert im Eingabefeld (optional)
    }).then((result: string | null) => {
      // result ist der eingegebene Text oder null, wenn abgebrochen wurde
    });
    

### Bestätigen
    
    
    app.extensionManager.dialog.confirm({
      title: string,             // Dialogtitel
      message: string,           // Anzuzeigende Nachricht
      type?: "default" | "overwrite" | "delete" | "dirtyClose" | "reinstall", // Dialogtyp (optional)
      itemList?: string[],       // Liste der anzuzeigenden Elemente (optional)
      hint?: string              // Anzuzeigender Hinweistext (optional)
    }).then((result: boolean | null) => {
      // result ist true, wenn bestätigt, false, wenn abgelehnt, null, wenn abgebrochen
    });
    

Für weitere spezialisierte Dialoge, die in ComfyUI verfügbar sind, können Erweiterungsautoren die Datei `dialogService.ts` im Quellcode heranziehen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/javascript_dialog.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/javascript_dialog)

[Settings API](https://docs.comfy.org/de/custom-nodes/js/javascript_settings)[Toast API](https://docs.comfy.org/de/custom-nodes/js/javascript_toast)
