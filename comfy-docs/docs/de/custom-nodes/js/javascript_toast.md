---
url: https://docs.comfy.org/de/custom-nodes/js/javascript_toast/
title: ComfyUI Toast API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.420383+00:00
---

# ComfyUI Toast API - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/javascript_toast/

## Auf dieser Seite

Nach oben

  * Grundlegende Nutzung
    * Einfacher Toast
    * Toast-Typen
    * Alert-Helfer
  * API-Referenz
    * Toast-Nachricht
    * Alert-Helfer
    * Weitere Methoden



JavaScript (UI)

# ComfyUI Toast API

Seite kopierenSeite kopieren

Nutzen Sie die Toast API von ComfyUI für nicht blockierende Benachrichtigungen: Toast-Typen, Alert-Helfer und vollständige API-Referenz.

Seite kopierenSeite kopieren

Die Toast API bietet eine Möglichkeit, Benutzern nicht blockierende Benachrichtigungen anzuzeigen. Sie eignet sich, um Feedback zu geben, ohne den Workflow zu unterbrechen.

## Grundlegende Nutzung

### Einfacher Toast
    
    
    // Einen einfachen Info-Toast anzeigen
    app.extensionManager.toast.add({
      severity: "info",
      summary: "Information",
      detail: "Operation completed successfully",
      life: 3000
    });
    

### Toast-Typen
    
    
    // Erfolgs-Toast
    app.extensionManager.toast.add({
      severity: "success",
      summary: "Success",
      detail: "Data saved successfully",
      life: 3000
    });
    
    // Warnungs-Toast
    app.extensionManager.toast.add({
      severity: "warn",
      summary: "Warning",
      detail: "This action may cause problems",
      life: 5000
    });
    
    // Fehler-Toast
    app.extensionManager.toast.add({
      severity: "error",
      summary: "Error",
      detail: "Failed to process request",
      life: 5000
    });
    

### Alert-Helfer
    
    
    // Kurzform zum Erstellen eines Alert-Toasts
    app.extensionManager.toast.addAlert("This is an important message");
    

## API-Referenz

### Toast-Nachricht
    
    
    app.extensionManager.toast.add({
      severity?: "success" | "info" | "warn" | "error" | "secondary" | "contrast", // Schweregrad der Nachricht (Standard: "info")
      summary?: string,         // Kurzer Titel für den Toast
      detail?: any,             // Detaillierter Inhalt der Nachricht
      closable?: boolean,       // Ob der Benutzer den Toast schließen kann (Standard: true)
      life?: number,            // Dauer in Millisekunden vor dem automatischen Schließen
      group?: string,           // Gruppenkennung für die Verwaltung zusammengehöriger Toasts
      styleClass?: any,         // Style-Klasse der Nachricht
      contentStyleClass?: any   // Style-Klasse des Inhalts
    });
    

### Alert-Helfer
    
    
    app.extensionManager.toast.addAlert(message: string);
    

### Weitere Methoden
    
    
    // Einen bestimmten Toast entfernen
    app.extensionManager.toast.remove(toastMessage);
    
    // Alle Toasts entfernen
    app.extensionManager.toast.removeAll();
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/javascript_toast.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/javascript_toast)

[Dialog API](https://docs.comfy.org/de/custom-nodes/js/javascript_dialog)[Badges im About-Panel](https://docs.comfy.org/de/custom-nodes/js/javascript_about_panel_badges)
