---
url: https://docs.comfy.org/de/interface/overview/
title: Benutzeroberfl\u00e4che im \u00dcberblick - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.637022+00:00
---

# Benutzeroberfläche im Überblick - ComfyUI

> Source: https://docs.comfy.org/de/interface/overview/

## Auf dieser Seite

Nach oben

  * Lokalisierung
  * Workspace-Übersicht
    * Linke Seitenleiste
    * Rechtes Seitenpanel
    * Canvas
    * Run-Leiste
    * Unterer Bereich und Hilfe
  * Funktionskomponenten
  * Einstellungen
  * Benutzerkonto und Credits
  * Cloud-exklusiv



Oberfläche

# Benutzeroberfläche im Überblick

Seite kopierenSeite kopieren

Karte des ComfyUI-Workspace: Bereiche, Funktionskomponenten, Einstellungen, Konto und Credits sowie Cloud-Exklusives, mit Links zu jeder Anleitung.

Seite kopierenSeite kopieren

Die visuelle Oberfläche ist die Art und Weise, wie die meisten Anwender den [ComfyUI Server](https://docs.comfy.org/de/development/comfyui-server/comms_overview) bedienen. Nutzen Sie diese Seite als Übersicht der UI und öffnen Sie anschließend die verlinkten Anleitungen für die einzelnen Bereiche und Komponenten. ![ComfyUI Basis-Oberfläche](https://mintcdn.com/dripart/EeFKEryMLH5667kk/images/interface/overview/comfyui_new_interface.jpg?fit=max&auto=format&n=EeFKEryMLH5667kk&q=85&s=4d18b1d3d8044ca37fc71f7e89d143e7) Das [ComfyUI Frontend](https://github.com/Comfy-Org/ComfyUI_frontend) wird als eigenständiges Projekt gepflegt. Beiträge gehen an dieses Repository.

## Lokalisierung

ComfyUI unterstützt Englisch, Chinesisch, Russisch, Französisch, Japanisch und Koreanisch. Öffnen Sie **Einstellungen** und wählen Sie unter `Comfy` → `Locale` Ihre Sprache aus. ![Lokalisierungsunterstützung in ComfyUI](https://mintcdn.com/dripart/eWfBNjjL5jL2h2ib/images/interface/overview/locale.jpg?fit=max&auto=format&n=eWfBNjjL5jL2h2ib&q=85&s=f7bdc0a03f437ea74bd9c69e3b9bc6d7)

## Workspace-Übersicht

![ComfyUI-Workspace mit nummerierten Bereichen 1–6](https://mintcdn.com/dripart/Bf4DeDZgTg4kdJMV/images/interface/overview/comfyui-new-interface-main.png?fit=max&auto=format&n=Bf4DeDZgTg4kdJMV&q=85&s=a9b74b0809cce523bf37bfcefbfd68b5) Die Nummern im Screenshot entsprechen den folgenden Bereichen:

#| Bereich| Beschreibung  
---|---|---  
**1**| **Linke Seitenleiste**|  Assets, Node-Bibliothek, Modellbibliothek, Workflows, Apps und (falls aktiviert) Auftragshistorie  
**2**| **Canvas**|  Der Graph, in dem Sie Nodes platzieren und verbinden, sowie die Canvas-Steuerelemente  
**3**| **Rechtes Seitenpanel**|  Parameter, Node-Info, Einstellungen und Fehler für die aktuelle Auswahl (wird über den Eigenschaften-Umschalter in der oberen Leiste geöffnet)  
**4**| **Obere Leiste**|  Geöffnete Workflows, Steuerelemente für Run und Warteschlange, Anmeldung und der Umschalter für das Eigenschaften-Panel  
**5**| **Unten links**|  Hilfe-Center, unteres Panel (Protokolle / Tastenkürzel) und Einstellungen  
**6**| **Unten rechts**|  Canvas-Steuerelemente: Verschieben, Minikarte, Verbindungssichtbarkeit, Zoom, Einpassen  
  
### Linke Seitenleiste

Die Symbole der linken Leiste, von oben nach unten. **Auftragshistorie** wird nur dann oben angezeigt, wenn `Comfy.Queue.QPOV2` aktiviert ist: ![Reihenfolge der Symbole in der linken Seitenleiste: Auftragshistorie \(falls aktiviert\), Assets, Nodes, Modelle, Workflows, Apps](https://mintcdn.com/dripart/svxMC8DHZXobTT5E/images/interface/overview/sidebar_order.png?fit=max&auto=format&n=svxMC8DHZXobTT5E&q=85&s=660e8ca23ca81dbf9a3daf5c8a518f0d)

## Comfy Menu

Einträge Datei, Bearbeiten, Ansicht und Hilfe sowie die Befehle zur Speicherbereinigung

## Assets

Generierte und importierte Medien: Vorschau, Wiederverwenden, Herunterladen, Löschen

## Node-Bibliothek

Grundlagen-Raster und vollständige Node-Liste, Lesezeichen, Suche

## Modellbibliothek

Erkannte Modelle in Ihrem Modelle-Ordner

## Workflows

Lokal gespeicherte Workflows und zuletzt verwendete Dateien

## Apps

Eintrag Apps in der Seitenleiste; siehe auch App-Modus unter Funktionskomponenten

## Auftragshistorie

Warteschlange / Auftragshistorie, wenn QPOV2 aktiviert ist

### Rechtes Seitenpanel

## Rechtes Seitenpanel

Parameter, Info (Node-Dokumentation), Einstellungen, Fehler

### Canvas

## Canvas-Steuerelemente

Minikarte, Verbindungen, Canvas-Info, Zoom, Einpassen, Fokusmodus

## Nodes 2.0

Node-Rahmen, Kopfzeilen und Auswahlverhalten

### Run-Leiste

Die schwebende Run-Leiste befindet sich am oberen Rand des Canvas und enthält alles, was zum Starten und Überwachen eines Laufs nötig ist: Batch-Anzahl, Run, Warteschlangenmodus, Abbrechen und die Anzahl der aktiven Aufträge. ![Run-Leiste: 1 Ziehpunkt, 2 Batch-Anzahl, 3 Run, 4 Warteschlangenmodus, 5 Abbrechen, 6 aktive Aufträge](https://mintcdn.com/dripart/eWJdujtoaBSEH32O/images/interface/overview/run_bar.png?fit=max&auto=format&n=eWJdujtoaBSEH32O&q=85&s=a667c6a1008fdb6963c8c84fdfe5faa6)

#| Steuerelement| Funktion  
---|---|---  
**1**| **Ziehpunkt**|  Verschiebt die Leiste an eine beliebige Stelle auf dem Canvas. Während Sie ziehen, erscheint ein Bereich **Oben andocken** , mit dem Sie sie wieder an der Oberkante fixieren können.  
**2**| **Batch-Anzahl**|  Wie oft der Workflow pro Lauf in die Warteschlange gestellt wird (Standard: `1`). Geben Sie einen Wert ein oder verwenden Sie die Pfeile nach oben und unten.  
**3**| **Run**|  Stellt den Workflow in die Warteschlange. Halten Sie `Shift` gedrückt, um ihn am Anfang statt am Ende der Warteschlange einzureihen.  
**4**| **Warteschlangenmodus-Menü**|  Legt fest, wann der Workflow sich selbst in die Warteschlange einreiht: **Run** (nur wenn Sie klicken), **Run (On Change)** (reiht ihn erneut ein, sobald sich der Workflow ändert) oder **Run (Instant)** (reiht ihn erneut ein, sobald der aktuelle Lauf abgeschlossen ist).  
**5**| **Abbrechen**|  Beendet den Lauf, der gerade ausgeführt wird. Deaktiviert, solange die Warteschlange im Leerlauf ist.  
**6**| **Aktive Aufträge**|  Anzahl der eingereihten und laufenden Aufträge. Klicken Sie, um die Warteschlange zu öffnen; klicken Sie mit der rechten Maustaste, um sie zu leeren.  
  
In Comfy Cloud enthält die Leiste ein weiteres Steuerelement zwischen dem Ziehpunkt und **Run** : den Deployment-Umschalter, mit dem Sie das Workspace-Deployment auswählen, auf dem der Editor läuft. Siehe [Ein Deployment im Cloud-Editor ausführen](https://docs.comfy.org/de/development/deploy/overview#deployment-aus-dem-cloud-editor-ausf%C3%BChren).

### Unterer Bereich und Hilfe

## Unteres Panel

Tastenkürzel, Protokolle und (Desktop-)Befehlsterminal

## Hilfe-Center

Versionshinweise, Dokumentation, Support, Feedback

## Funktionskomponenten

Wiederverwendbare UI-Funktionen, die nicht an einen einzelnen Bereich der Workspace-Oberfläche gebunden sind.

## Vorlagen

Integrierte Workflow-Vorlagen

## App-Modus

Lineare / app-ähnliche UI zum Ausführen von Workflows

## Subgraph

Graphen zu wiederverwendbaren Subgraph-Nodes reduzieren

## Teilweise Ausführung

Nur einen Teil eines Workflows ausführen

## Node-Dokumentation

Node-Hilfe in der App (auch auf dem RSP Info-Tab)

## Dynamische Eingänge

Dynamische Eingänge, die beim Verbinden mitwachsen

## Maskeneditor

Maskierungen auf dem Canvas malen und bearbeiten

## Einstellungen

## Einstellungen

Vollständiger Einstellungsdialog nach Kategorie

## Benutzerkonto und Credits

## Benutzer

Benutzerkonto- und Profileinstellungen

## Tarif & Credits

Guthaben, Aufladen, Nutzungsaktivität und Cloud-Rechnungen

## Cloud-exklusiv

## Workspaces

Team-Arbeitsbereiche auf Comfy Cloud

## Workflow teilen

Workflows aus Cloud teilen

## Modelle importieren

Eigene Modelle in Cloud hochladen

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/overview)

[Abhängigkeiten](https://docs.comfy.org/de/basic-concepts/dependencies)[Comfy-Menü](https://docs.comfy.org/de/interface/comfy-menu)
