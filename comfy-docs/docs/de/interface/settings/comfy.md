---
url: https://docs.comfy.org/de/interface/settings/comfy/
title: Comfy-Einstellungen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:12.790859+00:00
---

# Comfy-Einstellungen - ComfyUI

> Source: https://docs.comfy.org/de/interface/settings/comfy/

## Auf dieser Seite

Nach oben

  * Partner-Nodes
    * Preis-Badge für Partner-Nodes anzeigen
  * Entwicklermodus
    * Optionen für den Entwicklermodus aktivieren (API-Speichern usw.)
  * Token-Gewichtung bearbeiten
    * Präzision mit Strg+Auf/Ab
  * Fehlersystem
    * Tab „Probleme“ in der Seitenleiste anzeigen
    * Fehlende Nodes im Tab „Probleme“ anzeigen
    * Fehlende Modelle im Tab „Probleme“ anzeigen
    * Fehlende Medien im Tab „Probleme“ anzeigen
  * Ausführung
    * Methode für Live-Vorschau
  * Gebietsschema
    * Sprache
  * Menü
    * Neues Menü verwenden
  * Modellbibliothek
    * Anzeigenamen in der Baumansicht der Modellbibliothek festlegen
    * Alle Modellordner automatisch laden
  * Node
    * Veraltete Nodes in der Suche anzeigen
    * Experimentelle Nodes in der Suche anzeigen
  * Node-Bibliothek
    * Neues Design der Node-Bibliothek
  * Node-Suchfeld
    * Anzahl der Node-Vorschläge
    * Node-Häufigkeit in Suchergebnissen anzeigen
    * Node-ID-Namen in Suchergebnissen anzeigen
    * Node-Kategorie in Suchergebnissen anzeigen
    * Node-Vorschau
    * Implementierung des Node-Suchfelds
    * Hinzugefügte Nodes folgen dem Cursor
  * Node-Widget
    * Widget-Steuerungsmodus
    * Rechtschreibprüfung im Textbereich-Widget
  * Benachrichtigungseinstellungen
    * Versionsupdates anzeigen
  * Warteschlange
    * Größe des Queue-Verlaufs
    * Angedocktes Auftragsverlaufs-/Queue-Panel
  * Queue-Schaltfläche
    * Limit für Batch-Anzahl
  * Validierung
    * Workflows validieren
  * Fenster
    * Bestätigung beim Schließen des Fensters anzeigen
  * Workflow
    * Workflow-Zustand beibehalten und beim (erneuten) Laden der Seite wiederherstellen
    * Geladener Graph, wenn kein Workflow geöffnet ist
    * Automatisches Speichern
    * Verzögerung für automatisches Speichern (ms)
    * Bestätigung beim Löschen von Workflows anzeigen
    * Canvas-Position und Zoomstufe in Workflows speichern und wiederherstellen
    * Position geöffneter Workflows
    * Dateinamen beim Speichern von Workflows abfragen
    * Node-IDs beim Speichern von Workflows sortieren
    * Bestätigung beim Leeren des Workflows anfordern
    * Vorschläge zum Ersetzen von Nodes aktivieren
    * Bestätigung beim Überschreiben eines vorhandenen Subgraph-Blueprints anfordern
    * Widget-Werte anhand des Namens wiederherstellen



ComfyUI-Einstellungen

# Comfy-Einstellungen

Seite kopierenSeite kopieren

Detaillierte Beschreibung der zentralen Einstellungsoptionen von ComfyUI

Seite kopierenSeite kopieren

Die auf dieser Seite beschriebenen Einstellungen befinden sich im **In-App-Einstellungsmenü von ComfyUI**. Sie können es öffnen, indem Sie zu **Einstellungen** (Zahnrad-Symbol) navigieren oder das Tastenkürzel `Ctrl + ,` verwenden und dann die entsprechende Kategorie auswählen, um diese Optionen anzuzeigen und zu konfigurieren.

## Partner-Nodes

### Preis-Badge für Partner-Nodes anzeigen

  * **Standardwert** : Enabled
  * **Funktion** : Steuert, ob auf Partner-Nodes Preis-Badges angezeigt werden, damit Sie die Nutzungskosten von Partner-Nodes erkennen können

![Preis-Badge für Partner-Nodes anzeigen](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/comfy/api_node_pricing_badge.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=d930d2fdabb096a91d6df9bb8c2b26bb)

> Weitere Informationen zu Partner-Nodes finden Sie unter [Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/overview)

## Entwicklermodus

### Optionen für den Entwicklermodus aktivieren (API-Speichern usw.)

  * **Standardwert** : Deaktiviert
  * **Funktion** : Aktiviert Optionen für den Entwicklermodus (z. B. API-Speichern usw.)



## Token-Gewichtung bearbeiten

### Präzision mit Strg+Auf/Ab

  * **Standardwert** : 0.01
  * **Funktion** : Wenn Sie Nodes vom Typ CLIPTextEncode oder Widgets zur Texteingabe in Nodes verwenden, können Sie mit Strg+Auf/Ab die Gewichtungen schnell anpassen. Diese Option legt fest, um wie viel sich der Gewichtungswert bei jeder Anpassung ändert.



## Fehlersystem

### Tab „Probleme“ in der Seitenleiste anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Zeigt in der rechten Seitenleiste einen Tab „Probleme“ an, der blockierende Fehler und fehlende Ressourcen auflistet, die eingerichtet werden müssen, etwa fehlende Node-Packs, Modelldateien und Eingabemedien. Wenn Sie diese Option deaktivieren, werden der Tab und das Fehler-Overlay ausgeblendet; Fehler zur Laufzeit und bei der Prompt-Ausführung erscheinen weiterhin in Dialogen.



### Fehlende Nodes im Tab „Probleme“ anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Legt fest, ob fehlende Node-Packs im Tab „Probleme“ aufgeführt und auf dem Canvas hervorgehoben werden. Das Ausblenden macht den Workflow nicht lauffähig: Die Nodes müssen weiterhin installiert werden, bevor er ausgeführt werden kann.



### Fehlende Modelle im Tab „Probleme“ anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Legt fest, ob Modelldateien, die nicht gefunden werden, im Tab „Probleme“ aufgeführt und auf dem Canvas hervorgehoben werden.



### Fehlende Medien im Tab „Probleme“ anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Legt fest, ob Eingabebilder, Videos und Audio, die nicht gefunden werden, im Tab „Probleme“ aufgeführt und auf dem Canvas hervorgehoben werden.



## Ausführung

### Methode für Live-Vorschau

  * **Standardwert** : default
  * **Optionen** : default, none, auto, latent2rgb, taesd
  * **Funktion** : Legt fest, wie ein in Bearbeitung befindliches Bild während der Ausführung eines Prompts in der Vorschau angezeigt wird. `default` verwendet die auf dem ComfyUI-Server konfigurierte Vorschaumethode, und `none` deaktiviert Live-Vorschauen.



## Gebietsschema

### Sprache

  * **Optionen** : English, 中文 (Chinesisch), 日本語 (Japanisch), 한국어 (Koreanisch), Русский (Russisch), Español (Spanisch), Français (Französisch)
  * **Standardwert** : Browsersprache automatisch erkennen
  * **Funktion** : Ändert die Anzeigesprache der ComfyUI-Oberfläche



## Menü

### Neues Menü verwenden

  * **Standardwert** : Oben
  * **Funktion** : Menüoberfläche und Position auswählen; derzeit werden Oben und Unten unterstützt



  * Oben

  * Unten




Die Menüoberfläche wird oben im Workspace angezeigt![Menü oben](https://mintcdn.com/dripart/A0ohfUGOp7aobXHn/images/interface/setting/comfy/UseNewMenu_top.jpg?fit=max&auto=format&n=A0ohfUGOp7aobXHn&q=85&s=6581ad8f565a37b79bb227066c6a9a3e)

Die Menüleiste wird unten im Workspace angezeigt![Menü unten](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/comfy/UseNewMenu_bottom.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=f32277b0016b128cf57783fc09b2ec18)

## Modellbibliothek

Die Modellbibliothek bezeichnet die Modellverwaltungsfunktion im Menü der ComfyUI-Seitenleiste. Mit dieser Funktion können Sie Modelle in Ihrem Verzeichnis `ComfyUI/models` sowie in zusätzlich konfigurierten Modellordnern anzeigen. ![Modellbibliothek](https://mintcdn.com/dripart/EeFKEryMLH5667kk/images/interface/sidepanel/model_library.jpg?fit=max&auto=format&n=EeFKEryMLH5667kk&q=85&s=e0a688e26a545ebf5db465119bc14f06)

### Anzeigenamen in der Baumansicht der Modellbibliothek festlegen

  * **Standardwert** : title
  * **Funktion** : Legt das Namensformat fest, das in der Baumansicht der Modellbibliothek angezeigt wird; derzeit werden nur Dateiname und Titel unterstützt.



### Alle Modellordner automatisch laden

  * **Standardwert** : Deaktiviert
  * **Funktion** : Ob beim Klicken auf die Modellbibliothek automatisch Modelldateien in allen Ordnern erkannt werden. Das Aktivieren kann zu Verzögerungen beim Laden führen (alle Ordner müssen durchlaufen werden). Wenn die Option deaktiviert ist, werden Dateien im entsprechenden Ordner erst geladen, wenn Sie auf den Ordnernamen klicken.



## Node

Im Zuge der Weiterentwicklung von ComfyUI werden einige Nodes angepasst und einige Nodes aktiviert. Diese Nodes können in zukünftigen Versionen größeren Änderungen unterliegen oder entfernt werden. Um die Kompatibilität zu gewährleisten, wurden veraltete Nodes jedoch nicht entfernt. Mit den folgenden Einstellungen können Sie festlegen, ob **experimentelle Nodes** und **veraltete Nodes** angezeigt werden.

### Veraltete Nodes in der Suche anzeigen

  * **Standardwert** : Deaktiviert
  * **Funktion** : Steuert, ob veraltete Nodes in der Suche angezeigt werden. Veraltete Nodes sind in der UI standardmäßig ausgeblendet, bleiben aber in bestehenden Workflows wirksam.

![Veraltete Nodes in der Suche anzeigen](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/comfy/depr_node.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=be33ca36eb10dc84a8f83aa8955738e4)

### Experimentelle Nodes in der Suche anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob experimentelle Nodes in der Suche angezeigt werden. Experimentelle Nodes bieten Unterstützung für neue Funktionen, sind aber noch nicht vollständig stabil und können in zukünftigen Versionen geändert oder entfernt werden.

![Experimentelle Nodes in der Suche anzeigen](https://mintcdn.com/dripart/A0ohfUGOp7aobXHn/images/interface/setting/comfy/beta_node.jpg?fit=max&auto=format&n=A0ohfUGOp7aobXHn&q=85&s=e77212e5d08039e65ace1f6dfcccc34b)

## Node-Bibliothek

### Neues Design der Node-Bibliothek

  * **Standardwert** : Aktiviert
  * **Funktion** : Verwendet die neu gestaltete Seitenleiste der Node-Bibliothek mit den Tabs Grundlagen, Alle und Benutzerdefiniert, einer verbesserten Suche und Vorschauen beim Darüberfahren mit dem Mauszeiger



## Node-Suchfeld

### Anzahl der Node-Vorschläge

  * **Standardwert** : 5
  * **Funktion** : Dient zum Ändern der Anzahl der empfohlenen Nodes im Kontextmenü der zugehörigen Nodes. Je größer der Wert, desto mehr zugehörige empfohlene Nodes werden angezeigt.

![Anzahl der Node-Vorschläge](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/comfy/node_suggestions.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=5dc8c7cc67b5ac49fd5a0d733cb73c04)

### Node-Häufigkeit in Suchergebnissen anzeigen

  * **Standardwert** : Disabled
  * **Funktion** : Steuert, ob die Nutzungshäufigkeit von Nodes in Suchergebnissen angezeigt wird

![Node-Häufigkeit in Suchergebnissen anzeigen](https://mintcdn.com/dripart/A0ohfUGOp7aobXHn/images/interface/setting/comfy/node_frequency.png?fit=max&auto=format&n=A0ohfUGOp7aobXHn&q=85&s=a41b74a30294a7b2d4b82a83c63ae1cc)

### Node-ID-Namen in Suchergebnissen anzeigen

  * **Standardwert** : Disabled
  * **Funktion** : Steuert, ob Node-ID-Namen in Suchergebnissen angezeigt werden

![Node-ID-Namen in Suchergebnissen anzeigen](https://mintcdn.com/dripart/A0ohfUGOp7aobXHn/images/interface/setting/comfy/node_id_name.jpg?fit=max&auto=format&n=A0ohfUGOp7aobXHn&q=85&s=d346ef21812e3bea8f4f81197be66dcc)

### Node-Kategorie in Suchergebnissen anzeigen

  * **Standardwert** : Enabled
  * **Funktion** : Steuert, ob Node-Kategorien in Suchergebnissen angezeigt werden, damit Sie die Klassifizierungsinformationen der Nodes besser verstehen



### Node-Vorschau

  * **Standardwert** : Enabled
  * **Funktion** : Steuert, ob Node-Vorschauen in Suchergebnissen angezeigt werden, sodass Sie Nodes schnell in der Vorschau ansehen können



### Implementierung des Node-Suchfelds

  * **Standardwert** : default
  * **Funktion** : Wählen Sie die Implementierungsmethode des Node-Suchfelds (experimentelle Funktion). Wenn Sie `litegraph (legacy)` auswählen, wird auf das frühere ComfyUI-Suchfeld umgeschaltet



### Hinzugefügte Nodes folgen dem Cursor

  * **Standardwert** : Enabled
  * **Funktion** : Wenn aktiviert, folgt ein aus dem Suchfeld hinzugefügter Node dem Zeiger, bis Sie klicken, um ihn zu platzieren. Gilt nur für die Standardimplementierung des Node-Suchfelds



## Node-Widget

### Widget-Steuerungsmodus

  * **Optionen** : before, after
  * **Standardwert** : after
  * **Funktion** : Steuert, ob die Aktualisierung von Node-Widget-Werten vor oder nach der Workflow-Ausführung erfolgt, etwa bei der Aktualisierung von Seed-Werten.



### Rechtschreibprüfung im Textbereich-Widget

  * **Standardwert** : Disabled
  * **Funktion** : Steuert, ob Textbereich-Widgets die Rechtschreibprüfung aktivieren und damit während der Texteingabe eine Rechtschreibprüfung bieten. Diese Funktion wird über das `spellcheck`-Attribut des Browsers umgesetzt.



## Benachrichtigungseinstellungen

### Versionsupdates anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Zeigt Benachrichtigungen über neue Modelle und wichtige neue Funktionen in der Oberfläche an



## Warteschlange

### Größe des Queue-Verlaufs

  * **Standardwert** : 64
  * **Bereich** : 2 - 256
  * **Funktion** : Steuert die Größe des Queue-Verlaufs, der im Queue-Verlaufs-Panel der Seitenleiste aufgezeichnet wird. Je größer der Wert, desto mehr Verlauf wird aufgezeichnet. Bei einem großen Wert benötigt auch das Laden der Seite mehr Speicher



### Angedocktes Auftragsverlaufs-/Queue-Panel

  * **Standardwert** : In Stable-Releases deaktiviert, in Nightly-Builds aktiviert
  * **Funktion** : Ersetzt das schwebende Auftrags-Queue-Panel durch dieselbe Auftragswarteschlange, die im Seitenpanel für den Auftragsverlauf angedockt ist. Deaktivieren Sie die Option, um zum Layout mit dem schwebenden Panel zurückzukehren



## Queue-Schaltfläche

### Limit für Batch-Anzahl

  * **Standardwert** : 100
  * **Funktion** : Legt die maximale Anzahl an Aufgaben fest, die mit einem einzigen Klick zur Warteschlange hinzugefügt werden, und verhindert, dass versehentlich zu viele Aufgaben zur Warteschlange hinzugefügt werden



## Validierung

### Workflows validieren

  * **Standardwert** : Disabled
  * **Funktion** : Stellt die strukturelle Korrektheit und die korrekte Verbindung von Workflows sicher. Wenn aktiviert, ruft das System `useWorkflowValidation().validateWorkflow()` auf, um die Workflow-Daten zu validieren
  * **Validierungsprozess** : Der Validierungsprozess umfasst zwei Schritte: 
    * Schema-Validierung: Zod-Schemas werden verwendet, um die Struktur des Workflows zu validieren
    * Verbindungsreparatur: Probleme bei den Verbindungen zwischen Nodes werden geprüft und repariert
  * **Fehlerbehandlung** : Wenn die Validierung fehlschlägt, werden Fehlermeldungen angezeigt, das Laden des Workflows wird jedoch nicht blockiert



## Fenster

### Bestätigung beim Schließen des Fensters anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob beim Schließen des Browserfensters oder Tabs eine Bestätigung angezeigt wird, wenn geänderte, aber nicht gespeicherte Workflows vorhanden sind. So verhindern Sie, dass das Fenster versehentlich geschlossen und nicht gespeicherte Workflows verloren gehen.



## Workflow

### Workflow-Zustand beibehalten und beim (erneuten) Laden der Seite wiederherstellen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob der Workflow-Zustand beim (erneuten) Laden der Seite wiederhergestellt wird, sodass der Workflow-Inhalt nach dem Neuladen der Seite erhalten bleibt



### Geladener Graph, wenn kein Workflow geöffnet ist

  * **Optionen** : Default, Empty
  * **Standardwert** : Default
  * **Funktion** : Legt fest, was die Leinwand zeigt, wenn kein Workflow geöffnet ist. Das gilt beim ersten Laden ohne wiederherstellbaren Workflow und nach dem Schließen des letzten Tabs. **Default** lädt den Standard-Workflow von ComfyUI. **Empty** öffnet eine leere Leinwand ohne Nodes



### Automatisches Speichern

  * **Standardwert** : off
  * **Funktion** : Steuert das Verhalten des automatischen Speicherns von Workflows; Änderungen am Workflow werden automatisch gespeichert, um Datenverlust zu vermeiden



### Verzögerung für automatisches Speichern (ms)

  * **Standardwert** : 1000
  * **Funktion** : Legt die Verzögerungszeit für das automatische Speichern fest; wirksam nur, wenn das automatische Speichern auf „nach Verzögerung“ gesetzt ist



### Bestätigung beim Löschen von Workflows anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob beim Löschen von Workflows in der Seitenleiste ein Bestätigungsdialog angezeigt wird, um versehentliches Löschen wichtiger Workflows zu verhindern



### Canvas-Position und Zoomstufe in Workflows speichern und wiederherstellen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob Canvas-Position und Zoomstufe in Workflows gespeichert und wiederhergestellt werden, sodass beim erneuten Öffnen von Workflows der vorherige Ansichtsstatus wiederhergestellt wird



### Position geöffneter Workflows

  * **Optionen** : Seitenleiste, Obere Leiste, Obere Leiste (zweite Reihe)
  * **Standardwert** : Obere Leiste
  * **Funktion** : Steuert die Anzeigeposition geöffneter Workflow-Tabs; derzeit werden nur Seitenleiste, Obere Leiste und Obere Leiste (zweite Reihe) unterstützt



### Dateinamen beim Speichern von Workflows abfragen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob beim Speichern von Workflows eine Eingabe des Dateinamens abgefragt wird, sodass Sie die Dateinamen von Workflows anpassen können



### Node-IDs beim Speichern von Workflows sortieren

  * **Standardwert** : Deaktiviert
  * **Funktion** : Legt fest, ob Node-IDs beim Speichern von Workflows sortiert werden, wodurch das Dateiformat von Workflows einheitlicher und die Versionsverwaltung erleichtert wird



### Bestätigung beim Leeren des Workflows anfordern

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob beim Leeren von Workflows ein Bestätigungsdialog angezeigt wird, um versehentliches Leeren des Workflow-Inhalts zu verhindern



### Vorschläge zum Ersetzen von Nodes aktivieren

  * **Standardwert** : Aktiviert
  * **Funktion** : Fehlende Nodes mit einer bekannten Ersetzung zeigen im Tab „Probleme“ eine Gruppe **Nodes austauschen** , sodass Sie die Ersetzung prüfen und anwenden können, statt das ursprüngliche Node-Paket zu installieren



### Bestätigung beim Überschreiben eines vorhandenen Subgraph-Blueprints anfordern

  * **Standardwert** : Aktiviert
  * **Funktion** : Fragt eine Bestätigung ab, bevor ein vorhandener Subgraph-Blueprint überschrieben wird, wenn Sie einen Subgraph mit demselben Namen speichern



### Widget-Werte anhand des Namens wiederherstellen

  * **Standardwert** : Deaktiviert
  * **Funktion** : Lädt Widget-Werte anhand des Widget-Namens statt anhand ihrer Position in der Widget-Liste. Dies ist eine Übergangseinstellung, die in einer zukünftigen Version zum Standard werden soll



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/settings/comfy.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/settings/comfy)

[Übersicht](https://docs.comfy.org/de/interface/settings/overview)[Lite Graph](https://docs.comfy.org/de/interface/settings/lite-graph)
